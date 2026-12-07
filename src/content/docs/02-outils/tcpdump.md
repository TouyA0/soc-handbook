---
title: "tcpdump et TShark — capture en ligne de commande"
description: "Capturer et lire du trafic sans interface graphique : options de tcpdump, filtres BPF, lecture de la sortie, astuces (grep, flags TCP), puis TShark et Termshark."
tags: [réseau, tcpdump, tshark, bpf, pcap]
updated: 2026-12-07
draft: false
type: cheatsheet
tool: tcpdump
---

tcpdump capture et interprète le trafic d'une interface ou d'un fichier, grâce à la bibliothèque libpcap et à une interface en mode promiscuité. Il fonctionne dans n'importe quel terminal, même par SSH, et demande les droits root (`sudo`). Sous Windows, utiliser une distribution Linux dans WSL. Ses filtres utilisent la syntaxe **BPF**, commune à tcpdump, TShark et aux filtres de capture de Wireshark. La démarche d'analyse est dans [Analyse de trafic réseau](../01-fondamentaux/analyse-de-trafic.md).

## Installer et vérifier

| Commande | Ce qu'elle fait |
| --- | --- |
| `which tcpdump` | Indique si tcpdump est installé, et où (souvent `/usr/sbin/tcpdump`). |
| `sudo apt install tcpdump` | L'installe. |
| `sudo tcpdump --version` | Version de tcpdump, de libpcap et d'OpenSSL. |
| `man tcpdump` | Toutes les options. |

## Options

| Option | Effet |
| --- | --- |
| `-D` | Liste les interfaces disponibles. |
| `-i eth0` | Capture sur une interface. |
| `-n` | Ne résout pas les adresses en noms ; `-nn` ne résout ni les adresses ni les ports. |
| `-e` | Ajoute l'en-tête Ethernet (adresses MAC). |
| `-X` | Contenu en hexadécimal et en ASCII ; `-XX` y ajoute l'en-tête Ethernet. |
| `-A` | Contenu en ASCII seulement : pour repérer vite du texte lisible. |
| `-v`, `-vv`, `-vvv` | Plus de détails. |
| `-c 100` | S'arrête après 100 paquets. |
| `-s` | Quelle part de chaque paquet capturer. |
| `-S` | Numéros de séquence absolus au lieu de relatifs (utile pour retrouver un paquet dans un autre outil). |
| `-q` | Moins d'informations sur les protocoles. |
| `-l` | Sortie ligne par ligne, pour l'envoyer à un autre outil (`grep`). |
| `-w fichier.pcap` | Écrit la capture dans un fichier (rien ne s'affiche). |
| `-r fichier.pcap` | Lit un fichier de capture. |

`-v`, `-X` et `-e` ajoutent de l'information ; `-c`, `-n`, `-s`, `-S` et `-q` en retirent ou la modifient. Bonne pratique : enchaîner les options (`-nnvXX`).

```bash title="capturer sans résolution, avec détails et contenu, les 100 premiers paquets"
sudo tcpdump -i eth0 -nvXc 100
```

```bash title="enregistrer une capture, puis la relire en détail"
sudo tcpdump -i eth0 -nvw capture.pcap
tcpdump -nnSXr capture.pcap
```

Relue depuis un fichier, la sortie revient à l'affichage de base : il faut remettre les options.

## Lire la sortie

| Champ | Contenu |
| --- | --- |
| Horodatage | En premier, format configurable. |
| Protocole | L'en-tête de couche supérieure, par exemple `IP`. |
| Source et destination | `IP.port` : `172.16.146.2.21`. |
| Flags | Les flags TCP : `[S]` SYN, `[S.]` SYN-ACK, `[.]` ACK, `[P.]` PSH-ACK, `[F.]` FIN-ACK. |
| Séquence et acquittement | Relatifs par défaut (petits nombres), absolus avec `-S`. |
| Options | Valeurs négociées : fenêtre, SACK, facteur d'échelle… |
| Notes | Ce que le dissecteur a reconnu dans le contenu (FTP, HTTP…). |

## Filtres

| Filtre | Effet |
| --- | --- |
| `host 172.16.146.2` | Le trafic d'un hôte, dans les deux sens. |
| `src host 172.16.146.2` | Seulement ce qu'il envoie. `src` et `dst` s'appliquent aussi à `net` et `port`. |
| `dst net 172.16.146.0/24` | Le trafic à destination d'un réseau. |
| `tcp`, `udp`, `icmp` | Un protocole. Équivalent par numéro : `proto 6`, `proto 17`, `proto 1`. |
| `port 53` | Un port, en source ou en destination, quel que soit le transport. `tcp port 80` ne garde que TCP. |
| `tcp src port 80` | Un seul côté de la conversation. |
| `portrange 0-1024` | Une plage de ports. |
| `less 64` | Les paquets de moins de 64 octets (SYN, FIN, keepalive…). |
| `greater 500` | Les paquets de plus de 500 octets : transferts de fichiers, contenu. |
| `host 192.168.0.1 and port 23` | Les deux conditions (`and` ou `&&`). |
| `icmp or host 172.16.146.1` | L'une ou l'autre (`or` ou `\|\|`). |
| `not icmp` | Tout sauf (`not` ou `!`). |
| `'tcp[13] & 2 != 0'` | Les paquets avec le flag SYN : 13e octet de l'en-tête TCP, 2e bit. |

:::astuce
Un filtre **à la capture** jette définitivement ce qui ne correspond pas : à réserver aux recherches précises (un problème de connexion entre deux hôtes). Un filtre **à la lecture** d'un fichier (`-r`) ne modifie pas le fichier : on garde tout et on change de filtre à volonté.
:::

Un port ne garantit pas un protocole : `port 80` montre tout ce qui passe par le port 80, pas seulement du HTTP.

## Astuces

```bash title="chercher un motif dans le contenu d'une capture"
sudo tcpdump -Ar http.cap -l | grep 'mailto:*'
```

`-A` affiche le texte, `-l` envoie la sortie ligne par ligne à `grep` : utile pour extraire des adresses e-mail, des conventions de nommage, des identifiants en clair.

```bash title="les paquets SYN : début des connexions"
sudo tcpdump -i eth0 'tcp[13] &2 != 0'
```

## TShark

La version en ligne de commande de Wireshark : mêmes dissecteurs, même syntaxe de filtres, utile sur une machine sans interface graphique ou pour envoyer le résultat à un autre outil.

| Option | Effet |
| --- | --- |
| `-D` | Liste les interfaces, puis quitte. |
| `-L` | Liste les types de liaison disponibles (Ethernet…), puis quitte. |
| `-i eth0` | Capture sur une interface. |
| `-f "host 172.16.146.2"` | Filtre de capture, en syntaxe BPF. |
| `-c 100` | S'arrête après 100 paquets. |
| `-a` | Condition d'arrêt automatique : durée, taille de fichier ou nombre de paquets. |
| `-r fichier.pcap` | Lit un fichier. |
| `-w fichier.pcap` | Écrit dans un fichier (format pcapng). |
| `-P` | Affiche le résumé des paquets pendant l'écriture dans un fichier. |
| `-x` | Ajoute le contenu en hexadécimal et en ASCII. |
| `-h` | Aide. |

```bash title="capturer le trafic d'un hôte avec TShark"
sudo tshark -i eth0 -f "host 172.16.146.2"
```

**Termshark** offre une interface proche de Wireshark dans le terminal. Il se lance avec les mêmes options (interface, filtre) et n'ouvre sa fenêtre qu'une fois du trafic reçu.
