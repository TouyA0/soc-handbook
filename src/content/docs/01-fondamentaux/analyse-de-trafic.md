---
title: "Analyse de trafic réseau"
description: "Ce que le trafic montre que les journaux ne gardent pas, comment le capturer, la démarche d'analyse, les motifs d'attaque à repérer et les rappels réseau utiles pour lire une capture."
tags: [réseau, pcap, nta, tcpdump, wireshark]
updated: 2026-12-07
draft: false
order: 6
---

L'analyse de trafic réseau (*Network Traffic Analysis*, NTA) consiste à capturer, inspecter et analyser les données qui circulent sur le réseau : quels ports et protocoles sont utilisés, ce qui est normal (la *baseline*), et ce qui s'en écarte. Ce n'est pas un synonyme de Wireshark : elle croise des journaux, l'inspection des paquets et des statistiques de flux. Les commandes sont dans [tcpdump et TShark](../02-outils/tcpdump.md) et [Wireshark](../02-outils/wireshark.md).

Usages courants :

- collecter le trafic en temps réel pour repérer les menaces ;
- établir une baseline des communications de tous les jours ;
- repérer les ports inhabituels, les hôtes suspects et les problèmes de protocole (erreurs HTTP, problèmes TCP, mauvaises configurations) ;
- détecter un malware sur le réseau : rançongiciel, exploit, échanges anormaux ;
- enquêter sur un incident passé, et chasser les menaces.

Pour entrer dans un réseau, un attaquant doit communiquer avec l'infrastructure. Connaître le trafic habituel permet de repérer le sien : beaucoup de paquets SYN vers des ports jamais utilisés, par exemple, signent un [scan de ports](../03-menaces-detection/discovery/scan-de-ports.md).

## Ce que montrent les paquets

Les pare-feux, proxys et serveurs journalisent quelques champs des en-têtes, jamais le paquet entier. Une alerte sur un nombre anormal de requêtes DNS donne l'heure, l'hôte, le domaine et le type de requête, mais pas le contenu : seul le paquet montre qu'une réponse `TXT` transporte des commandes de C2 (le *DNS tunneling*, voir [Tunnel ICMP et DNS](../03-menaces-detection/command-and-control/tunnel-icmp-dns.md)).

| Couche | Ce que les journaux gardent | Ce que seul le paquet montre |
| --- | --- | --- |
| Application | Les en-têtes : `GET /downloads/suspicious_package.zip`, code `200`, taille. | Le contenu, par exemple le fichier ZIP lui-même. |
| Transport | Ports source et destination, flags. | Les numéros de séquence : un saut brutal au milieu d'une session signale une **injection de paquets** (détournement de session). |
| Internet | IP source et destination, TTL. | Le décalage (*offset*) et la longueur des fragments : des fragments qui se chevauchent servent à **échapper à un IDS**. |
| Liaison | Adresses MAC. | Les réponses ARP contradictoires et répétées d'un même hôte : l'**empoisonnement ARP** (voir [ARP Spoofing](../03-menaces-detection/credential-access/arp-spoofing.md)). |

Côté SOC, l'analyse de trafic sert à détecter une activité malveillante, à reconstituer une attaque pendant la réponse à incident, et à vérifier une alerte.

## Trois sources d'information

| Source | Ce qu'elle apporte | Limite |
| --- | --- | --- |
| Journaux | Le premier point d'entrée. Chaque éditeur choisit ce qu'il journalise ; Syslog et SNMP standardisent l'envoi vers un collecteur. | Quelques champs, jamais le paquet complet. |
| Capture complète | Tout le contenu, pour l'inspection des paquets (*Deep Packet Inspection*) et la cause racine. | Demande du temps, du stockage et de la compétence. |
| Statistiques de flux | NetFlow (Cisco) et IPFIX (standard ouvert, son successeur) : des métadonnées sur les flux (qui parle à qui, combien de temps, quel volume), pas les paquets. Utile contre le C2, l'exfiltration, le mouvement latéral. Déjà intégrés à la plupart des équipements. | Pas de contenu : on ne voit pas la cause racine. |

**Journaux de poste ou journaux réseau ?** Les journaux du poste (système, applications, EDR) disent ce qui s'est passé *dans la pièce* ; les journaux réseau (pare-feu, IDS/IPS, flux des routeurs, proxy web, VPN) disent *qui est entré et sorti du bâtiment*. Une timeline fiable croise les deux.

## Capturer le trafic

### D'où vient le trafic

| Catégorie | Ce que c'est | Exemples |
| --- | --- | --- |
| Sources | **Intermédiaires** : le trafic les traverse (pare-feu, switchs, proxys, IDS/IPS, routeurs, points d'accès). **Terminaux** : le trafic y naît et y finit, et ils en génèrent l'essentiel (serveurs, postes, IoT, imprimantes, cloud, mobiles). | Routage (OSPF, BGP), gestion (SNMP), journalisation (Syslog), ARP, DHCP pour les intermédiaires. |
| Flux nord-sud | Le trafic qui entre ou sort du réseau local en passant le pare-feu. Souvent bien surveillé. | HTTPS, DNS, SSH, VPN, SMTP, RDP. |
| Flux est-ouest | Le trafic qui reste dans le réseau local (cloud compris). Moins surveillé, c'est là que l'attaquant se déplace latéralement. | Kerberos, LDAP, SMB, impression, DHCP, ARP, DNS interne, bases de données, sauvegardes, SNMP, Syslog, NetFlow. |

Trois flux types : un **HTTPS avec inspection TLS** forme deux sessions, client-proxy et proxy-serveur, alors que le client croit parler au serveur ; un **DNS externe** passe par le serveur DNS interne, qui répond depuis son cache ou interroge les serveurs externes ; un **accès SMB** s'authentifie d'abord par Kerberos (ticket de service demandé au contrôleur de domaine avec le TGT) avant d'ouvrir le partage.

### Tap ou port miroir

Pour écouter passivement, il faut être sur le bon segment : un VLAN ou un port de switch ne transmet pas le trafic hors de son domaine de diffusion. Pour voir plus large :

| Méthode | Principe | Point d'attention |
| --- | --- | --- |
| Tap réseau | Boîtier physique placé en ligne (Gigamon…) : il copie les signaux électriques ou lumineux vers un port de surveillance, sans adresse MAC ni IP. | Changement de topologie, mais quasiment aucun impact sur les performances. Le mieux : sur un lien de niveau 3 entre segments. |
| Port miroir | Configuration d'un switch ou d'un routeur, physique ou virtuel, qui copie le trafic d'un port vers un autre (SPAN chez Cisco, VPC Traffic Mirroring chez AWS). | Peut dégrader les performances quand le volume est important. |

```text title="port miroir (SPAN) sur un switch Cisco"
Switch(config)# monitor session 1 source interface fastEthernet0/1
Switch(config)# monitor session 1 destination interface fastEthernet0/2
```

### Avant de capturer

- **Autorisation écrite** de quelqu'un qui a l'autorité pour la donner : capturer peut être contraire à la politique, voire à la loi (santé, banque).
- **Carte réseau en mode promiscuité** pour une capture passive sur un port miroir. En Wi-Fi, il faut être connecté au SSID visé.
- **Emplacement** : au plus près de la source du problème. Trafic venu d'Internet : sur les liens entrants ; problème limité à un hôte : dans son segment.
- **Durée et stockage** : une journée de capture sur un lien à 1 Gbit/s représente environ 10,8 To. Un lien routé transporte bien plus de trafic qu'un réseau local.
- **Puissance** : chaque filtre fait relire tout le fichier à Wireshark. Découper les grosses captures.

## La démarche

L'analyse n'est pas une boucle stricte : elle dépend de ce qu'on cherche (erreur réseau ou attaque) et de ce qu'on voit du réseau.

:::etapes
1. **Capturer**
   Choisir l'emplacement, lancer la capture. Un filtre de capture seulement si on sait déjà ce qu'on cherche.
2. **Réduire le bruit**
   Filtrer ce qui n'est pas utile : trafic de la baseline, broadcast, multicast.
3. **Analyser et explorer**
   Hôtes, protocoles, jusqu'aux flags TCP. Le trafic est-il chiffré ou en clair, et devrait-il l'être ? Des utilisateurs accèdent-ils à des ressources interdites ? Des hôtes qui ne se parlent jamais se parlent-ils ?
4. **Détecter et alerter**
   Des erreurs ? Un équipement qui ne répond plus ? Bénin ou malveillant ? Un IDS/IPS peut appliquer ses signatures.
5. **Corriger et surveiller**
   Hors de la boucle, mais indispensable : après une correction, continuer à surveiller pour vérifier que le problème a disparu.
:::

### Modèle d'enquête

Un gabarit réutilisable pour chaque analyse, avec le type d'analyse auquel correspond chaque étape :

| Étape | Contenu |
| --- | --- |
| Quel est le problème ? | Intrusion supposée, incident réseau ? Un résumé. *(descriptive)* |
| Périmètre et but | Ce qu'on cherche, la période, les informations d'appui : « des hôtes téléchargent peut-être un fichier malveillant depuis tel domaine, ces 48 dernières heures, noms de fichiers connus ». *(descriptive)* |
| Cibles | Réseau, hôtes, protocoles : « le réseau 192.168.100.0/24, en HTTP et FTP ». *(descriptive)* |
| Capturer | Se brancher sur un lien qui voit ce réseau ; demander à un administrateur le pcap ou les flux historiques du SIEM. *(diagnostique)* |
| Filtrer | Retirer ce qui correspond à la baseline, garder ce qui touche au périmètre. *(diagnostique)* |
| Comprendre | Partir large et resserrer : `ftp-data` pour reconstituer les fichiers transférés, `http.request.method == "GET"` pour les téléchargements. *(diagnostique)* |
| Noter | Périodes de capture, hôtes et ports suspects, conversations avec horodatages et numéros de paquets, fichiers. *(prédictive : comparaison à la baseline et aux signatures connues)* |
| Résumer | Ce qui a été trouvé, clairement et brièvement : la décision (isoler des hôtes, lancer une réponse à incident) en dépend. *(prescriptive, puis retour d'expérience)* |

C'est souvent cyclique : si l'incident s'élargit, on reprend la capture pour regarder les conversations des hôtes touchés autour de l'heure du transfert.

### Ce qui fait une bonne analyse

- **Connaître son environnement** : inventaire des actifs et schémas réseau. Sans eux, impossible de dire si un hôte est légitime.
- **Avoir une baseline.** Sans elle, chaque conversation est à vérifier une à une. Avec elle, on écarte le trafic connu et l'anomalie ressort : deux postes utilisateurs qui se parlent en 8080 et en 445, alors que le web et le SMB vont normalement d'un poste vers un serveur.
- **Bien placer la capture**, au plus près de la source.
- **Persévérer** : un C2 peut ne rappeler son serveur qu'une fois par jour. Manqué une fois, il ne réapparaîtra pas tout de suite.

## Où chercher

- **Les protocoles standards d'abord** : HTTP/S, FTP, e-mail, TCP et UDP de base, par où arrivent la plupart des attaques. Écarter ce qui n'est pas utile.
- **Puis les accès entre réseaux** : SSH, RDP, Telnet, à comparer avec la politique de sécurité (un RDP ouvert depuis l'extérieur est-il autorisé ?).
- **Les motifs** : un hôte qui contacte la même adresse sur Internet à la même heure chaque jour, c'est le profil d'un C2.
- **Le trafic de poste à poste** : les postes utilisateurs se parlent rarement. Ils parlent à l'infrastructure (DHCP, DNS, contrôleur de domaine, serveurs web internes, partages).
- **Les événements uniques** : un hôte qui change ses habitudes, un User-Agent inconnu, un port ouvert une seule fois.
- **Demander un second regard** : après des heures sur une capture, tout se ressemble.

Les outils automatiques aident, mais ne suffisent pas : ils se contournent. Questions à se poser sur une capture :

- Quels types de trafic (protocoles, ports) ?
- Combien de conversations, combien d'hôtes uniques ?
- Quel est l'horodatage de la première conversation TCP ?
- Quel trafic retirer pour y voir clair ?
- Qui sont les serveurs (ceux qui répondent sur des ports connus : 53, 80…) ?
- Quels enregistrements DNS ou quelles méthodes HTTP sont demandés ?

## Les motifs d'attaque dans les journaux du périmètre

Le périmètre sépare le réseau interne d'Internet : pare-feu, routeurs, **DMZ** (le segment des serveurs exposés : web, messagerie, VPN), passerelles VPN. Les attaquants le sondent en permanence. Les serveurs exposés, les comptes de l'annuaire, les serveurs de fichiers et les postes sont leurs cibles habituelles.

| Attaque | Motif | Ce qu'on voit |
| --- | --- | --- |
| Scan de ports | Une source, beaucoup de ports ou de destinations. | Une même IP externe tente coup sur coup 21, 22, 23, 25, 53 sur la même machine, bloquée par le pare-feu. |
| Force brute | Une source, une destination, en boucle. | Des centaines d'échecs d'authentification VPN depuis une IP, sur des comptes courants (`admin`, `guest`…), noyés parmi des connexions réussies légitimes : grouper par IP source pour la faire ressortir. Voir [Force brute](../03-menaces-detection/credential-access/force-brute.md). |
| Beaconing | Des connexions à intervalles parfaitement réguliers. | Une connexion sortante toutes les six heures vers le même port : un malware qui rappelle son C2. |
| Attaque web | Des requêtes bloquées par le WAF, avec la règle déclenchée. | Injection SQL, XSS (`<script>`), traversée de répertoire (`../../etc/passwd`) : attaque active sur le site, alerte de forte confiance. |

Une alerte d'IDS qui dit **pourquoi** elle se déclenche vaut plus qu'un simple blocage du pare-feu.

Une intrusion complète, vue uniquement depuis le pare-feu, l'IDS et le VPN :

:::etapes
1. **Reconnaissance**
   Une IP externe cumule les blocages du pare-feu sur des ports d'administration ; quelques connexions passent quand même.
2. **Accès initial**
   Force brute sur le VPN contre un compte de service, puis succès : l'attaquant reçoit une IP interne.
3. **Mouvement latéral**
   Depuis cette IP, connexions vers des serveurs internes en SSH, SMB et RDP ; l'IDS lève des alertes de scan SSH, d'exploitation SMB et de force brute RDP.
4. **C2**
   Un hôte interne déclenche des alertes de *beaconing* vers une IP externe, à intervalles réguliers.
5. **Exfiltration**
   Un autre hôte envoie de gros `POST` HTTP vers l'extérieur, en 80 et 8080.
:::

Pour compter les blocages par IP source dans un journal texte :

```bash title="IP sources les plus bloquées par le pare-feu"
cat firewall.log | grep "BLOCK" | cut -d' ' -f5 | cut -d: -f1 | sort | uniq -c | sort -nr
```

Même principe pour le VPN (`grep FAIL`) ou l'IDS (`grep C2`), puis pivoter : rechercher l'IP trouvée dans les autres journaux, ou l'IP interne attribuée par le VPN dans le pare-feu.

## Rappels réseau

### Modèles OSI et TCP/IP

| TCP/IP | OSI | Unité (PDU) | Adressage |
| --- | --- | --- | --- |
| Application | 7 Application, 6 Présentation, 5 Session | Données | |
| Transport | 4 Transport | Segment (TCP) ou datagramme (UDP) | Ports |
| Internet | 3 Réseau | Paquet | IP |
| Lien | 2 Liaison, 1 Physique | Trame, bits | MAC |

L'OSI (sept couches, strict, générique) est la théorie ; TCP/IP (quatre couches, souple, bâti sur les protocoles réels) colle au fonctionnement réel. Chaque couche **encapsule** la précédente en ajoutant son en-tête. Dans le panneau de détail de Wireshark, l'ordre est inversé : les couches basses en haut, dans l'ordre de la désencapsulation. Un routeur travaille en couche 3, pas en couche 2.

### Adressage

| Adresse | Format | Rôle |
| --- | --- | --- |
| MAC | 48 bits, 6 octets en hexadécimal. | Communication d'hôte à hôte dans un domaine de diffusion (couche 2). Un routeur remplace l'en-tête de liaison à chaque saut. |
| IPv4 | 32 bits, 4 octets en décimal (`192.168.86.243`). | Acheminer les paquets entre réseaux. Protocole sans connexion : la fiabilité vient de TCP. |
| IPv6 | 128 bits, 16 octets en hexadécimal. | Successeur d'IPv4 : unicast (une interface), anycast (plusieurs, une seule répond), multicast (plusieurs, toutes reçoivent) ; pas de broadcast. |

### TCP et UDP

| Aspect | TCP | UDP |
| --- | --- | --- |
| Connexion | Orienté connexion : poignée de main en trois temps. | Sans connexion : on envoie sans vérifier. |
| Livraison | Flux, numéros de séquence et d'acquittement. | Paquet par paquet, sans acquittement. |
| Usage | Quand l'intégrité prime : SSH. Une conversation se suit et se reconstitue facilement. | Quand la vitesse prime : vidéo, DNS. Difficile de reconstituer quelque chose. |

Ouverture d'une session TCP : `SYN` du client (numéro de séquence et options : fenêtre, MSS, SACK), `SYN, ACK` du serveur, `ACK` du client. Le client utilise un port haut aléatoire, le serveur son port connu (80 pour HTTP). Fermeture propre : `FIN, ACK`, `FIN, ACK`, `ACK`.

### Protocoles applicatifs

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
