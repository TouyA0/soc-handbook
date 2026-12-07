---
title: "Nmap — découverte et scan"
description: "Découvrir les hôtes, scanner les ports, identifier services et système, scripts NSE, performances, sorties et contournement des pare-feux : les options de Nmap et ce que montre chaque scan."
tags: [réseau, nmap, scan, énumération]
updated: 2026-12-07
draft: false
type: cheatsheet
tool: Nmap
---

Nmap cartographie un réseau : hôtes actifs, ports ouverts, services et versions, système d'exploitation, et tests de pare-feu et d'IDS. Syntaxe : `nmap <types de scan> <options> <cible>`. Le lancer avec `sudo` : en root, Nmap peut fabriquer des paquets bruts et utilise le scan SYN par défaut ; en simple utilisateur, il se rabat sur le scan connect et beaucoup de fonctions manquent. Ce qu'un scan laisse dans les journaux, et comment le détecter : [Scan de ports](../03-menaces-detection/discovery/scan-de-ports.md).

Un outil ne remplace pas la compréhension du service : Nmap attend une réponse pendant un délai, et un service qui répond trop tard peut être marqué fermé ou filtré à tort. Interagir à la main avec le service reste indispensable.

## Cibles

| Cible | Effet |
| --- | --- |
| `192.168.0.1-10` | Une plage d'adresses. `10.129.2.18-20` : une plage dans un octet. |
| `192.168.0.1/24` | Un sous-réseau, équivalent à `192.168.0.0-255`. |
| `example.thm` | Un nom d'hôte. |
| `10.129.2.18 10.129.2.19` | Plusieurs adresses. |
| `-iL hosts.lst` | Les cibles d'un fichier. |
| `-sL` | Liste les cibles sans les scanner : pour vérifier avant de lancer. |

## Découverte d'hôtes

| Option | Effet |
| --- | --- |
| `-sn` | Découverte seulement, sans scan de ports. |
| `-PE` | Découverte par ICMP echo. |
| `-PS`, `-PA`, `-PU` + ports | Découverte par TCP SYN, TCP ACK ou UDP sur les ports donnés. |
| `--disable-arp-ping` | Pas de requête ARP. |
| `-Pn` | Considère tous les hôtes comme actifs et les scanne même s'ils ne répondent pas (ICMP bloqué). |
| `-n` | Pas de résolution DNS inverse. |
| `--packet-trace` | Affiche chaque paquet envoyé (`SENT`) et reçu (`RCVD`). |
| `--reason` | Affiche la raison d'un résultat (`arp-response`, `syn-ack`, `no-response`…). |

Sur un réseau directement connecté, Nmap envoie d'abord des requêtes ARP : une réponse suffit à marquer l'hôte actif, et l'adresse MAC donne le fabricant de la carte. À travers un routeur, il envoie des ICMP echo et timestamp, un SYN vers le 443 et un ACK vers le 80. Le **TTL** de la réponse ICMP donne un indice sur le système : 128 sur la cible Windows de la room, 64 sur les cibles Linux.

```bash title="hôtes actifs d'un réseau, résultats enregistrés"
sudo nmap 10.129.2.0/24 -sn -oA tnet | grep for | cut -d" " -f5
```

## États d'un port

| État | Signification |
| --- | --- |
| `open` | Connexion établie (TCP), datagramme UDP ou association SCTP. |
| `closed` | Réponse TCP avec le flag RST. Prouve aussi que l'hôte est actif. |
| `filtered` | Pas de réponse, ou une erreur ICMP : impossible de savoir si le port est ouvert ou fermé. |
| `unfiltered` | Seulement avec le scan ACK : le port est accessible, ouvert ou fermé. |
| `open\|filtered` | Aucune réponse : un pare-feu protège peut-être le port. |
| `closed\|filtered` | Seulement avec le scan idle : fermé ou filtré, impossible à dire. |

## Ports et techniques

| Option | Effet |
| --- | --- |
| *(rien)* | Les 1 000 ports TCP les plus courants. |
| `-p 22,25,80` | Des ports précis. `-p 22-445` : une plage. |
| `-p-` | Tous les ports (1 à 65535). |
| `--top-ports=10` | Les ports les plus fréquents. |
| `-F` | Mode rapide : les 100 ports les plus courants. |
| `-p1-1023` | Les ports connus, où tournent les services les plus courants. |
| `-sS` | Scan SYN : n'envoie que le SYN (scan par défaut en root). |
| `-sT` | Scan connect : termine la poignée de main (par défaut sans root). Précis, mais le moins discret. |
| `-sU` | Scan UDP : beaucoup plus lent, faute de réponse à attendre. |
| `-sA` | Scan ACK : difficile à filtrer, sert à cartographier les règles du pare-feu. |
| `-sN`, `-sF`, `-sX` | Scans Null, FIN, Xmas. |
| `-sW`, `-sM` | Scans Window, Maimon. |
| `--scanflags` | Flags TCP choisis. |
| `-sI` | Scan idle, via une machine « zombie ». |
| `-sO` | Scan des protocoles IP. |
| `-b` | Scan par rebond FTP. |

Lire `--packet-trace` : `S` = SYN envoyé, `SA` = SYN-ACK reçu (ouvert), `RA` = RST-ACK reçu (fermé), `R` = RST. Un port filtré qui abandonne les paquets se voit à un second SYN envoyé une seconde plus tard et à une durée de scan plus longue ; un port rejeté renvoie un ICMP type 3, code 3.

## Services et système

| Option | Effet |
| --- | --- |
| `-sV` | Version des services : lit la bannière, sinon compare à des signatures (plus long). |
| `-O` | Détection du système d'exploitation : une estimation, jamais exacte. |
| `-A` | Détection de version, du système, traceroute et scripts par défaut. |
| `-v`, `-vv` | Affiche les ports ouverts au fil de la découverte. |
| `--stats-every=5s` | Affiche l'avancement toutes les 5 secondes. La barre d'espace le montre à la demande. |

Bonne pratique : un scan rapide d'abord, pour une vue d'ensemble et peu de trafic ; puis `-p-` en arrière-plan, et `-sV` sur les ports trouvés.

Nmap peut manquer une information : la bannière d'un service en dit parfois plus que ce qu'il affiche. Après la poignée de main, le serveur envoie souvent sa bannière (paquet PSH-ACK). Pour la lire à la main :

```bash title="lire la bannière d'un service"
nc -nv <cible> 25
```

## Scripts NSE

| Catégorie | Contenu |
| --- | --- |
| `auth` | Identifiants d'authentification. |
| `broadcast` | Découverte d'hôtes par diffusion ; les hôtes trouvés s'ajoutent au scan. |
| `brute` | Force brute sur la connexion au service. |
| `default` | Scripts par défaut, lancés par `-sC`. |
| `discovery` | Évaluation des services accessibles. |
| `dos` | Vulnérabilités de déni de service : peut nuire au service. |
| `exploit` | Tente d'exploiter des vulnérabilités connues. |
| `external` | Fait appel à des services externes. |
| `fuzzer` | Envoie des champs variés pour trouver des comportements anormaux. Long. |
| `intrusive` | Peut perturber la cible. |
| `malware` | Cherche une infection. |
| `safe` | Ni intrusif ni destructeur. |
| `version` | Complète la détection de service. |
| `vuln` | Vulnérabilités connues. |

| Commande | Effet |
| --- | --- |
| `nmap <cible> -sC` | Scripts par défaut. |
| `nmap <cible> --script vuln` | Tous les scripts d'une catégorie. |
| `nmap <cible> -p 25 --script banner,smtp-commands` | Des scripts précis : bannière et commandes SMTP acceptées. |

## Performances

| Option | Effet |
| --- | --- |
| `-T0` à `-T5` | Modèles de timing : `paranoid`, `sneaky`, `polite`, `normal` (par défaut), `aggressive`, `insane`. Par nom : `-T aggressive`. |
| `--initial-rtt-timeout 50ms` | Délai d'attente initial d'une réponse. Trop court, on rate des hôtes. |
| `--max-rtt-timeout 100ms` | Délai d'attente maximal. |
| `--max-retries 0` | Nombre de réessais (10 par défaut). Moins de réessais, des ports manqués. |
| `--min-rate 300` | Au moins 300 paquets par seconde, sur tout le scan. `--max-rate` pour plafonner. |
| `--min-parallelism`, `--max-parallelism` | Nombre de sondes simultanées. |
| `--host-timeout` | Temps maximal passé sur un hôte. |

Sur 100 ports d'une même cible : `-T0` environ 9,8 heures (5 minutes entre deux ports), `-T1` environ 27 minutes (15 secondes), `-T2` environ 40 secondes (0,4 seconde), `-T3` et `-T4` moins d'une seconde. Accélérer fait gagner du temps mais peut faire manquer des hôtes ou des ports, et un scan trop agressif se fait bloquer.

## Sorties

| Option | Effet |
| --- | --- |
| `-oN fichier` | Sortie normale (`.nmap`). |
| `-oG fichier` | Sortie « grepable » (`.gnmap`), pour `grep` et `awk`. |
| `-oX fichier` | Sortie XML (`.xml`). |
| `-oA base` | Les trois formats d'un coup. |
| `-d`, `-d9` | Niveau de débogage. |

Toujours enregistrer ses scans : pour comparer, documenter et rapporter. Un rapport HTML lisible par tous se tire de la sortie XML :

```bash title="rapport HTML à partir du XML"
xsltproc target.xml -o target.html
```

## Pare-feux et IDS/IPS

Un pare-feu **abandonne** un paquet (aucune réponse) ou le **rejette** : RST en TCP, ou erreur ICMP (*Net Unreachable*, *Net Prohibited*, *Host Unreachable*, *Host Prohibited*, *Port Unreachable*, *Proto Unreachable*). Un IDS détecte et prévient ; un IPS bloque de lui-même, souvent en bannissant l'IP source.

| Option | Effet |
| --- | --- |
| `-sA` | Scan ACK : les paquets ACK passent souvent là où les SYN entrants sont bloqués. |
| `-D RND:5` | Cinq IP leurres aléatoires envoient le même paquet ; la vraie IP est placée au hasard parmi elles. Les leurres doivent être actifs. |
| `-S 10.129.2.200 -e tun0` | IP source choisie, envoyée par une interface donnée : tester si une autre source obtient d'autres résultats. |
| `--source-port 53` | Part du port 53 : un pare-feu qui fait confiance au DNS peut laisser passer. |
| `--dns-server` | Utiliser des serveurs DNS choisis, par exemple ceux de l'entreprise depuis une DMZ. |

Pour savoir si un IPS est en place : scanner depuis une seule machine (un VPS) ; si elle est bloquée, des mesures existent, et il faut se faire plus discret.
