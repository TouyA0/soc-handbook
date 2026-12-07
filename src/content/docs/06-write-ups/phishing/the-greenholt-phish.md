---
title: "The Greenholt Phish"
description: "Un faux avis de virement envoyé au nom d'un client connu : lire l'en-tête et la source, vérifier l'IP d'origine, le SPF et le DMARC du domaine, puis analyser la pièce jointe par son hash."
tags: [phishing, email, spf, dmarc, virustotal]
updated: 2026-12-07
draft: false
type: writeup
platform: tryhackme
difficulty: facile
date: 2026-12-07
skills: [Analyse d'e-mail, Lecture des en-têtes, WHOIS, SPF et DMARC, VirusTotal]
enriched:
  - 01-fondamentaux/email-et-phishing
  - 02-outils/analyse-de-phishing
  - 05-threat-intel/ip-et-domaines
  - 05-threat-intel/fichiers-et-hashes
---

## Contexte & hypothèse

Un commercial de Greenholt PLC signale un e-mail suspect reçu d'un client connu. Plusieurs signaux l'ont alerté : une salutation générique, une demande de virement inattendue et une pièce jointe non sollicitée. Le ton ne ressemble pas aux échanges habituels avec ce client. L'e-mail est escaladé au SOC. Matériel fourni : le fichier `challenge.eml`, à ouvrir dans Thunderbird.

**Hypothèse de départ :** quelqu'un se fait passer pour le client. Si c'est le cas, l'en-tête doit le trahir (expéditeur, adresse de réponse, serveur d'origine), et la pièce jointe doit être le vrai danger.

## Ce que montre l'e-mail

:::question
Quel est le numéro de référence du virement dans l'objet, quel est le nom affiché de l'expéditeur, son adresse, et à quelle adresse partent les réponses ?
:::

:::demarche
J'ouvre l'e-mail dans Thunderbird. Tout se lit dans l'en-tête affiché : l'objet, le nom et l'adresse de l'expéditeur, et le champ **Reply to**.
:::

![L'e-mail dans Thunderbird (expéditeur, adresse de réponse et référence masqués)](../../../../assets/write-ups/the-greenholt-phish/email.png)

:::constat
Le premier signal fort est le **Reply-To** : les réponses ne partent pas vers l'adresse de l'expéditeur, mais vers une adresse de messagerie gratuite qui reprend le nom de son domaine. Si la victime répond, c'est l'attaquant qui lit. Le message lui-même suit un schéma connu : il salue le destinataire par son adresse e-mail au lieu de son nom, annonce un virement déjà effectué et renvoie vers « le reçu » en pièce jointe.
:::

## L'IP d'origine

:::question
Quelle est l'adresse IP d'origine de l'e-mail ?
:::

:::demarche
J'ouvre la source du message (**View › Message Source**). Le champ `X-Originating-IP` est masqué ici. Je lis donc les champs `Received` : chaque serveur traversé en ajoute un **en haut** de l'en-tête. Le plus récent est en haut, et on remonte le trajet en lisant de bas en haut. Le `Received` le plus bas venu de l'extérieur donne le serveur qui a remis l'e-mail, avec son IP entre crochets.
:::

![Source du message (IP d'origine et adresses masquées)](../../../../assets/write-ups/the-greenholt-phish/source.png)

:::constat
Le serveur d'origine porte le nom d'hôte d'un hébergeur, alors qu'il se présente (`helo=`) avec le nom de domaine du client. Une entreprise qui envoie ses e-mails par une messagerie professionnelle ne les fait pas partir d'un serveur loué chez un hébergeur.
:::

## Le propriétaire de l'IP

:::question
À quelle organisation appartient cette IP ?
:::

:::demarche
Je cherche l'IP dans un service **WHOIS** : la fiche donne la plage d'adresses (`NetRange`, `CIDR`) et le champ `Organization`.
:::

:::constat
L'IP appartient à un hébergeur, pas à l'entreprise du client. Voir [IP et domaines](../../05-threat-intel/ip-et-domaines.md).
:::

## SPF et DMARC du domaine

:::question
Quels sont les enregistrements SPF et DMARC du domaine du Return-Path ?
:::

:::demarche
Le domaine du `Return-Path` (l'adresse d'enveloppe, `envelope-from`) est celui à vérifier. Je le recherche dans **MXToolbox**, avec la recherche SPF puis la recherche DMARC. Le SPF liste les serveurs autorisés à envoyer des e-mails pour ce domaine. Le DMARC dit au destinataire quoi faire d'un e-mail qui échoue aux vérifications (`p=`, la politique).
:::

:::constat
Le SPF du domaine n'autorise que les serveurs de son fournisseur de messagerie, et rejette tous les autres (`-all`). Le serveur d'origine, chez un hébergeur, n'en fait pas partie : l'e-mail ne vient pas du vrai domaine du client, son adresse est usurpée. Le DMARC demande de mettre en quarantaine ce qui échoue.
:::

:::piege
Ces enregistrements sont lus aujourd'hui, pas à la date d'envoi de l'e-mail (2020) : ils ont pu changer depuis. Le résultat qui fait foi est celui calculé à la réception, dans l'en-tête `Authentication-Results` quand il existe.
:::

## La pièce jointe

:::question
Quel est le nom de la pièce jointe, son hash SHA-256, sa taille et son vrai type de fichier ?
:::

:::demarche
Le nom de la pièce jointe se lit en bas de l'e-mail. Je l'enregistre uniquement dans la machine virtuelle, puis je calcule son empreinte :
:::

```bash title="hash de la pièce jointe"
sha256sum <pièce jointe>
```

:::demarche
Je recherche ce hash dans **VirusTotal**. L'onglet **Details** donne la taille (`File size`) et le type réel du fichier, d'après son contenu (`File type`, `Magic`) et non d'après son extension.
:::

:::constat
Le nom reprend la référence du virement et contient « PDF » pour faire croire à un reçu, mais l'extension n'est pas celle d'un PDF. Et le contenu réel ne correspond ni à l'un ni à l'autre : c'est une archive compressée, détectée comme malveillante par une large majorité d'éditeurs. Voir [Lire un rapport VirusTotal](../../05-threat-intel/fichiers-et-hashes.md#lire-un-rapport-virustotal).
:::

## Timeline reconstituée

Heures converties en UTC, d'après les champs de l'en-tête.

:::timeline
| Heure | Événement | Source |
| --- | --- | --- |
| 10/06 05:02:04 | Le serveur du domaine destinataire reçoit l'e-mail du serveur d'origine. | Received |
| 10/06 05:58:27 | Date d'envoi indiquée par l'expéditeur. | Date |
| 10/06 05:58:54 | Le serveur Yahoo qui héberge la boîte le reçoit à son tour. | Received |

:::

Le serveur du domaine destinataire horodate l'e-mail près d'une heure **avant** sa date d'envoi : le champ `Date` est écrit par l'expéditeur, et les horloges des serveurs ne sont pas forcément synchronisées. Les heures des `Received` décrivent le trajet, celle du `Date` n'engage que l'expéditeur.

## Ce que j'en retiens

:::points
- **Comparer From et Reply-To.** Une adresse de réponse différente, sur une messagerie gratuite, suffit à justifier l'escalade.
- **Lire les `Received` de bas en haut.** Le premier serveur extérieur donne l'IP d'origine, même quand `X-Originating-IP` est masqué.
- **Croiser l'IP et le SPF.** Une IP d'hébergeur que le SPF du domaine n'autorise pas : l'expéditeur est usurpé.
- **Ne pas se fier à l'extension.** Le type réel d'une pièce jointe se lit dans son contenu ; le nom est là pour tromper.
- **Le Date ne prouve rien.** Il est écrit par l'expéditeur ; les `Received` racontent le vrai trajet.
:::
