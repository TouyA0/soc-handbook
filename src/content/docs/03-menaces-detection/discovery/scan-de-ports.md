---
title: "Scan de ports"
description: "L'attaquant sonde les machines d'un réseau pour découvrir celles qui répondent, leurs ports ouverts et leurs services, le plus souvent avec Nmap."
tags: [réseau, nmap, scan, wireshark]
updated: 2026-12-07
draft: false
type: technique
attack_id: T1046
tactic: discovery
severity: med
data_sources: [Capture réseau, Journaux de pare-feu, Zeek]
---

## Description

Avant d'attaquer, on cartographie : quelles machines sont accessibles (la **surface d'attaque**), quels ports, quel système, quels services et en quelle version, et l'un d'eux a-t-il une vulnérabilité exploitable ? Nmap est l'outil le plus courant ; ses options sont dans la [cheat sheet Nmap](../../02-outils/nmap.md).

Les défenseurs font la même chose, pour inventorier les actifs, vérifier que rien d'inutile n'est exposé et que les vulnérabilités sont corrigées. Des organismes de recherche, des robots d'indexation et des moteurs de recherche scannent aussi Internet en permanence. Tout l'enjeu est de distinguer le bon scan du mauvais.

| Origine | Ce qu'on voit | Ce que ça veut dire |
| --- | --- | --- |
| Externe | IP source externe, destination dans l'organisation (surtout les actifs exposés du périmètre). | L'attaquant est encore en **reconnaissance** (TA0043) : il n'a pas pied dans le réseau. Sévérité faible. |
| Interne | Source et destination en adresses privées, à l'intérieur du réseau. | L'attaquant est déjà dedans et passe à la **découverte** (TA0007), la reconnaissance interne qui prépare le mouvement latéral. Sévérité élevée. |

| Forme | Motif dans les journaux | Pourquoi |
| --- | --- | --- |
| Horizontal | Même IP source, **un seul port**, beaucoup d'IP de destination. | Trouver toutes les machines qui exposent un port précis, pour exploiter ce service. WannaCry cherchait ainsi le port 445 (SMBv1) pour se propager. |
| Vertical | Même IP source, **une seule IP de destination**, beaucoup de ports. | Faire l'empreinte d'une machine jugée intéressante : quels services elle expose. |
| Mixte | Les deux à la fois. | Cumuler les avantages des deux. |

Les techniques de scan :

| Scan | Commande | Principe |
| --- | --- | --- |
| Balayage ping | `nmap -sn` | Trouver les machines en ligne. Sur le réseau local, Nmap envoie des requêtes ARP ; à travers un routeur, des ICMP echo et timestamp, un SYN vers le 443 et un ACK vers le 80. L'ICMP est souvent bloqué. |
| TCP connect | `nmap -sT` | Termine la poignée de main TCP. Le plus visible : il crée des journaux sur la plupart des systèmes. Seule option sans privilèges root. |
| SYN | `nmap -sS` | N'envoie que le SYN : la connexion n'est jamais établie, moins de journaux. Scan par défaut en root. |
| UDP | `nmap -sU` | Un port fermé répond par une erreur ICMP ; sans réponse, le port est marqué `open\|filtered`. Lent et peu fiable. |
| ACK | `nmap -sA` | N'envoie qu'un ACK : souvent laissé passer par les pare-feux, qui bloquent surtout les SYN entrants. Sert à cartographier les règles du pare-feu (`unfiltered` ou `filtered`). |

Pour passer les défenses, l'attaquant peut aussi ralentir son scan (`-T0` attend 5 minutes entre deux ports, `-T1` 15 secondes), le noyer parmi des **leurres** (`-D` : de fausses IP sources envoient le même paquet), usurper une IP source (`-S`), ou partir du port source 53 (`--source-port 53`), que certains pare-feux laissent passer comme du DNS.

## Ce qu'on observe

| Scan | Port ouvert | Port fermé |
| --- | --- | --- |
| TCP connect | SYN → SYN/ACK → ACK, puis RST/ACK | SYN → RST/ACK |
| SYN | SYN → SYN/ACK → RST | SYN → RST/ACK |
| UDP | Pas de réponse (parfois une réponse UDP) | ICMP type 3, code 3 (port injoignable) |
| ACK | RST (`unfiltered`) | RST (`unfiltered`) |

Un port **filtré** ne répond pas (paquet abandonné par le pare-feu, Nmap renvoie alors son SYN) ou renvoie une erreur ICMP (paquet rejeté).

Taille de fenêtre du SYN : en général **supérieure à 1024** pour un scan connect, qui attend des données ; **1024 ou moins** pour un scan SYN, qui n'ira pas au bout.

Pour un scan UDP, le message ICMP d'erreur contient la requête d'origine : déplier la partie ICMP dans le détail du paquet pour voir quel port a été sondé.

Dans les journaux de connexion de **Zeek** (`zeek.conn`), un scan SYN laisse des connexions à l'état `conn_state` **`S0`** : un SYN envoyé (`history` : `S`), aucune réponse (`orig_pkts` 1, `resp_pkts` 0). Un balayage ping, lui, montre une même source qui envoie de l'ICMP à tout un sous-réseau.

## Détection

### Wireshark

Sur une grosse capture, partir de ces filtres pour voir l'anomalie, puis zoomer sur un point du trafic. Valeurs de `tcp.flags` : voir la [cheat sheet Wireshark](../../02-outils/wireshark.md#tcp-et-udp).

```wireshark title="scan TCP connect"
tcp.flags.syn == 1 && tcp.flags.ack == 0 && tcp.window_size > 1024
```

```wireshark title="scan SYN"
tcp.flags.syn == 1 && tcp.flags.ack == 0 && tcp.window_size <= 1024
```

```wireshark title="scan UDP : ports fermés"
icmp.type == 3 && icmp.code == 3
```

### Journaux de pare-feu et Zeek

Dans Kibana (Discover, vue de toutes les données, toute la période), ajouter en colonnes `source.ip`, `destination.ip`, `destination.port` et `zeek.conn.conn_state`, puis filtrer par source. Le motif dit la forme du scan : un port et beaucoup d'IP, scan horizontal ; une IP et beaucoup de ports, scan vertical. Sur un export CSV, `head` pour repérer les colonnes, puis `cut -d','` pour les isoler (attention : une date qui contient une virgule décale les colonnes).

## Faux positifs

:::faux-positifs
- **Scanners internes** : scans de vulnérabilités, recherche d'actifs non déclarés, réduction de la surface d'attaque. Le SOC doit connaître leur IP, leur type de scan et leur planning, et les exclure de la détection.
- **Scanners externes bénins** : organismes de recherche, robots d'indexation, moteurs de recherche.
:::

Pour réduire le bruit sans tout ignorer : mettre en liste blanche les scanners internes et externes connus ; croiser avec la threat intelligence pour n'alerter que sur les sources connues comme malveillantes ou suspectes ; ou, pour ne rien rater, utiliser la threat intelligence pour **relever la sévérité** de l'alerte plutôt que pour la déclencher, en gardant des règles génériques sur le comportement de scan.

## Réponse

:::etapes
1. **Scan externe**
   Bloquer l'IP source sur le pare-feu du périmètre. L'attaquant peut revenir en changeant d'IP.
2. **Scan interne : vérifier**
   S'assurer que ce n'est pas un scan autorisé (scanner de vulnérabilités, équipe informatique).
3. **Scan interne : escalader**
   Sinon, l'attaquant est déjà dans le réseau : escalader et lancer la [réponse à incident](../../00-methodologie/reponse-a-incident.md). Bloquer l'IP ne suffit pas : il faut investiguer la machine source et trouver la cause racine.
:::
