---
title: "Bases du réseau"
description: "Les modèles OSI et TCP/IP, l'encapsulation, l'adressage MAC et IP, les ports, TCP et UDP en détail, et les protocoles applicatifs courants : de quoi lire une capture ou un scan."
tags: [réseau, tcp, udp, ip, osi]
updated: 2026-12-07
draft: false
order: 6
---

Ce qu'il faut savoir pour lire une capture, un journal de pare-feu ou un résultat de scan. La démarche d'analyse est dans [Analyse de trafic réseau](analyse-de-trafic.md).

## Le modèle OSI

Modèle théorique de l'ISO qui décrit comment se déroule une communication réseau, en sept couches numérotées du bas (1) vers le haut (7). Connaître les numéros est indispensable pour comprendre « switch de niveau 3 » ou « pare-feu de niveau 7 ».

| Couche | Rôle | Exemples |
| --- | --- | --- |
| 7 Application | Fournir les services réseau aux applications. | HTTP, FTP, DNS, POP3, SMTP, IMAP |
| 6 Présentation | Encodage, chiffrement et compression des données. | Unicode, MIME, JPEG, PNG, MPEG |
| 5 Session | Établir, maintenir et synchroniser les échanges entre applications. | NFS, RPC |
| 4 Transport | Communication de bout en bout entre applications, segmentation. | TCP, UDP |
| 3 Réseau | Adressage logique et routage entre réseaux. | IP, ICMP, IPSec |
| 2 Liaison | Transfert entre nœuds d'un même segment réseau. | Ethernet (802.3), Wi-Fi (802.11) |
| 1 Physique | Support de transmission : signal électrique, optique ou radio. | Câble Ethernet, fibre, bandes Wi-Fi 2,4, 5 et 6 GHz |

## Le modèle TCP/IP

Le modèle réellement mis en œuvre, conçu dans les années 1970 pour le département de la Défense américain : un réseau qui continue de fonctionner quand une partie tombe, grâce à des protocoles de routage qui s'adaptent.

| TCP/IP | OSI | Unité (PDU) | Adressage |
| --- | --- | --- | --- |
| Application | 7 Application, 6 Présentation, 5 Session | Données | |
| Transport | 4 Transport | Segment (TCP) ou datagramme (UDP) | Ports |
| Internet | 3 Réseau | Paquet | IP |
| Lien | 2 Liaison | Trame | MAC |

La RFC 1122 ne définit pas de couche physique : la couche lien est le protocole qu'un hôte utilise avec le réseau auquel il est directement relié. Beaucoup de manuels présentent un modèle à cinq couches, en ajoutant la couche physique. L'OSI (sept couches, strict, générique) est la théorie ; TCP/IP (quatre couches, souple, bâti sur les protocoles réels) colle au fonctionnement réel.

## L'encapsulation

Chaque couche ajoute son en-tête (et parfois un pied) à ce qu'elle reçoit, puis le passe à la couche du dessous :

:::etapes
1. **Données applicatives**
   L'application formate les données selon son protocole.
2. **Segment ou datagramme**
   La couche transport ajoute l'en-tête TCP (segment) ou UDP (datagramme).
3. **Paquet**
   La couche Internet ajoute l'en-tête IP : le paquet peut être routé.
4. **Trame**
   La couche lien (Ethernet, Wi-Fi) ajoute son en-tête et son pied.
:::

À la réception, le chemin inverse (désencapsulation) rend les données à l'application. Un **paquet** porte un adressage IP (couche 3) ; une **trame** l'enveloppe en couche 2 avec les adresses MAC. Dans le panneau de détail de Wireshark, l'ordre est inversé : les couches basses en haut, dans l'ordre de la désencapsulation.

Le trajet d'une recherche sur un site web : le navigateur prépare une requête HTTP(S) ; TCP établit la connexion par la poignée de main puis envoie la requête en segments ; IP ajoute les adresses source et destination ; la couche lien ajoute son en-tête et envoie la trame au routeur. Chaque routeur retire l'en-tête de liaison, lit l'adresse IP de destination et renvoie le paquet sur le bon lien, jusqu'au réseau du serveur, où tout est inversé.

## L'adressage

| Adresse | Format | Rôle |
| --- | --- | --- |
| MAC | 48 bits, 6 octets en hexadécimal, séparés par des deux-points. Les 3 octets de gauche identifient le fabricant. | Communication d'hôte à hôte dans un même segment (couche 2) : chaque trame porte une MAC source et une MAC destination. Un routeur remplace l'en-tête de liaison à chaque saut. |
| IPv4 | 32 bits, 4 octets en décimal, de 0 à 255 chacun (`192.168.86.243`). Environ 4 milliards d'adresses. | Identifier un hôte de façon unique et acheminer les paquets entre réseaux. Protocole sans connexion : la fiabilité vient de TCP. |
| IPv6 | 128 bits, 16 octets en hexadécimal. | Successeur d'IPv4 : unicast (une interface), anycast (plusieurs, une seule répond), multicast (plusieurs, toutes reçoivent) ; pas de broadcast. |

Un **sous-réseau** est un réseau plus petit dans un plus grand. Le **masque** dit quelle partie de l'adresse désigne le réseau et laquelle désigne l'hôte : `255.255.255.0`, noté `/24`, signifie que les 24 bits de gauche (les trois premiers octets) sont les mêmes pour tout le sous-réseau. Dans `192.168.66.0/24`, les hôtes vont de `.1` à `.254` ; `.0` est l'adresse du réseau, `.255` l'adresse de diffusion (vers tous les hôtes). Deux machines du même sous-réseau se parlent directement ; vers un autre réseau, le trafic passe par un **routeur** (couche 3), qui transmet chaque paquet vers le réseau le plus proche de sa destination.

Les **adresses privées** (RFC 1918) ne sont pas joignables depuis Internet ; pour y accéder, le routeur doit avoir une adresse publique et faire de la **NAT** :

| Plage | Notation |
| --- | --- |
| `10.0.0.0` à `10.255.255.255` | `10/8` |
| `172.16.0.0` à `172.31.255.255` | `172.16/12` |
| `192.168.0.0` à `192.168.255.255` | `192.168/16` |

| Commande | Système | Ce qu'elle donne |
| --- | --- | --- |
| `ipconfig` | Windows | Configuration réseau. |
| `ifconfig` | Linux, Unix | Adresse IP (`inet`), masque (`netmask`), diffusion (`broadcast`), MAC (`ether`). |
| `ip a s` | Linux | Même chose, adresse en notation `/24`. |

Champs notables de l'en-tête IP :

| Champ | Rôle |
| --- | --- |
| TTL (*Time to Live*) | Durée de vie du paquet, pour qu'il n'encombre pas le réseau s'il n'atteint jamais sa cible. |
| Checksum | Contrôle d'intégrité : si les données changent, la valeur ne correspond plus. |
| Adresse source | L'émetteur, pour savoir où répondre. |
| Adresse destination | Le destinataire, pour savoir où acheminer. |

## Les ports

Une adresse IP désigne un hôte ; un **port** désigne le processus qui émet ou écoute sur cet hôte. Un port tient sur deux octets : de 1 à 65535 (2¹⁶ − 1), le port 0 étant réservé ; TCP et UDP ont chacun leurs 65535 ports. Le port **source** est choisi au hasard parmi les ports libres ; le port **destination** est celui du service visé. Les ports **1 à 1023** sont les ports connus, ceux des services les plus courants.

| Protocole | Port | Usage |
| --- | --- | --- |
| Echo | TCP 7 | Renvoie tout ce qu'on lui envoie. Risque de sécurité : ne pas laisser tourner. |
| Daytime | TCP 13 | Renvoie la date et l'heure. Même risque. |
| FTP | TCP 21 | Transfert de fichiers, client-serveur. |
| SSH | TCP 22 | Administration à distance en ligne de commande, chiffrée. |
| DNS | UDP 53 (et TCP 53) | Résolution de noms. TCP sert aux transferts de zone et aux réponses de plus de 512 octets, et de plus en plus avec IPv6 et DNSSEC. |
| HTTP | TCP 80 | Le Web. |
| HTTPS | TCP 443 | Le Web, chiffré. |
| SMB | TCP 445 | Partage de fichiers et d'imprimantes. |
| RDP | TCP 3389 | Bureau à distance graphique. |

Ce ne sont que des conventions : un serveur web peut écouter sur 8080. Il faut alors préciser le port (`http://site:8080`).

## TCP

Protocole de transport (couche 4) **orienté connexion** : une connexion doit être établie avant tout envoi. Chaque octet de données a un numéro de séquence ; le destinataire acquitte avec un numéro d'acquittement, ce qui permet de repérer les pertes et les doublons.

| Champ | Rôle |
| --- | --- |
| Port source | Choisi au hasard par l'émetteur. |
| Port destination | Celui du service sur l'hôte distant (80 pour un serveur web). |
| IP source, IP destination | L'émetteur et le destinataire. |
| Numéro de séquence | Aléatoire pour le premier envoi, puis incrémenté. |
| Numéro d'acquittement | La séquence attendue ensuite. |
| Checksum | L'intégrité des données. |
| Flags | Comment traiter le paquet. |
| Données | Le contenu transporté. |

| Message | Rôle |
| --- | --- |
| `SYN` | Premier paquet du client : ouvre la connexion avec son numéro de séquence initial (ISN). |
| `SYN/ACK` | Le serveur acquitte le SYN et envoie son propre ISN. |
| `ACK` | Acquitte la réception : clôt la poignée de main, puis acquitte les données. |
| `DATA` | Les données, une fois la connexion établie. |
| `FIN` | Ferme proprement la connexion, une fois les données reçues. |
| `RST` | Coupe brutalement la communication : un problème (service défaillant, ressources insuffisantes, port fermé). |

La **poignée de main en trois temps** : `SYN` (« voici mon ISN, 0 ») ; `SYN/ACK` (« voici le mien, 5000, et j'acquitte le tien ») ; `ACK` (« j'acquitte 5000 »), puis les données partent à ISN + 1. La **fermeture** : un côté envoie `FIN`, l'autre l'acquitte et envoie son propre `FIN`, que le premier acquitte. Fermer vite libère les ressources réservées par la connexion.

| Point | Atout | Limite |
| --- | --- | --- |
| Intégrité | Garantit l'intégrité des données. | Exige une connexion fiable : un morceau perdu, et tout le bloc doit être renvoyé. |
| Ordre | Synchronise les deux machines pour que les données arrivent dans l'ordre. | Une connexion lente bloque l'autre machine, qui lui réserve des ressources tout le temps. |
| Coût | Beaucoup de mécanismes de fiabilité. | Nettement plus lent qu'UDP. |

## UDP

Protocole de transport (couche 4) **sans état** : pas de poignée de main, pas de synchronisation, aucun moyen de savoir si le paquet est arrivé. En-tête plus simple : TTL, adresses source et destination, ports source et destination, données.

| Point | Atout | Limite |
| --- | --- | --- |
| Vitesse | Beaucoup plus rapide que TCP. | Ne se soucie pas de la réception. |
| Contrôle | L'application décide elle-même du rythme d'envoi. | Aucune garantie d'intégrité. |
| Connexion | Ne réserve pas de connexion sur la machine. | Une connexion instable dégrade fortement l'expérience. |

| Aspect | TCP | UDP |
| --- | --- | --- |
| Connexion | Orienté connexion : poignée de main en trois temps. | Sans connexion : on envoie sans vérifier. |
| Livraison | Flux, numéros de séquence et d'acquittement. | Paquet par paquet, sans acquittement. |
| Usage | Quand l'intégrité prime : transfert de fichiers, SSH. Une conversation se suit et se reconstitue facilement. | Quand la vitesse prime : appel vidéo, streaming, DNS, DHCP, NTP, SNMP, VoIP. Difficile de reconstituer quelque chose. |

## Tester un port à la main

`telnet` (ou `nc`) ouvre une simple connexion TCP vers le port choisi : on tape une requête et on lit la réponse du service. Utile pour vérifier qu'un port est ouvert et ce que le service dit de lui. Telnet envoie tout en clair, mots de passe compris : il a été remplacé par SSH pour l'administration.

```bash title="demander une page web à la main"
telnet <cible> 80
GET / HTTP/1.1
Host: telnet.thm

```

Taper les lignes une par une, puis une ligne vide pour terminer la requête. L'en-tête `Host:` est obligatoire en HTTP/1.1 : un même serveur peut héberger plusieurs sites sur une IP. Sans le port, `telnet` vise le 23. Pour quitter : `Ctrl` + `]`, puis `quit`.

```bash title="lire la bannière d'un service"
nc -nv <cible> 25
```

Après la poignée de main, beaucoup de services envoient une **bannière** (paquet PSH-ACK) qui annonce le logiciel et parfois le système : `220 inlane ESMTP Postfix (Ubuntu)`.

## Protocoles applicatifs

| Protocole | Ports | À savoir |
| --- | --- | --- |
| HTTP | TCP 80 ou 8000 | En clair, sans état. |
| HTTPS | TCP 443 ou 8443 | HTTP dans TLS. Après la poignée de main TLS (Client Hello, Server Hello, certificats, secret partagé), tout passe en *Application Data*. |
| FTP | TCP 21 (commandes), 20 (données) | En clair. Mode actif par défaut (`PORT` : le client indique son port de données) ; mode passif (`PASV`) pour traverser un pare-feu ou du NAT. |
| SMB | TCP 445, NetBIOS en TCP 139 (anciennement UDP 137 et 138) | Partage de ressources Windows, avec authentification. Une série d'échecs de connexion signale un vol d'identifiants ; un poste qui accède aux partages d'autres postes n'est pas normal. |

| Méthode HTTP | Rôle |
| --- | --- |
| `GET` | Demande une ressource. Obligatoire. |
| `HEAD` | Comme `GET`, sans le corps de la réponse : informations sur le serveur. Obligatoire. |
| `POST` | Envoie des données au serveur (crée une entité sous l'URI). |
| `PUT` | Crée ou remplace l'objet à l'URI donnée. |
| `DELETE` | Supprime l'objet à l'URI donnée. |
| `TRACE` | Le serveur renvoie la requête reçue, pour le diagnostic. |
| `OPTIONS` | Les méthodes acceptées par le serveur. |
| `CONNECT` | Tunnel via un proxy (tunnels SSL). |

| Commande FTP | Rôle |
| --- | --- |
| `USER`, `PASS` | Identifiant, puis mot de passe, en clair. |
| `PORT`, `PASV` | Port de données en mode actif ; passage en mode passif. |
| `LIST`, `CWD`, `PWD` | Lister, changer de dossier, afficher le dossier courant. |
| `SIZE`, `RETR` | Taille d'un fichier ; télécharger un fichier. |
| `QUIT` | Fin de session. |
