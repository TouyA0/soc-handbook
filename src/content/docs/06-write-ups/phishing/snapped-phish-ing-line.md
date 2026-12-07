---
title: "Snapped Phish-ing Line"
description: "Une campagne de phishing contre plusieurs services d'une même entreprise : des e-mails à la pièce jointe HTML, puis la fausse page de connexion, le kit de phishing laissé sur le serveur et les identifiants volés."
tags: [phishing, email, phishing-kit, credential-harvesting, virustotal]
updated: 2026-12-07
draft: false
type: writeup
platform: tryhackme
difficulty: facile
date: 2026-12-07
skills: [Analyse d'e-mail, Analyse de pièce jointe HTML, Kit de phishing, VirusTotal, CyberChef]
enriched:
  - 01-fondamentaux/email-et-phishing
  - 02-outils/analyse-de-phishing
  - 05-threat-intel/fichiers-et-hashes
---

## Contexte & hypothèse

Au service informatique de SwiftSpend Financial, plusieurs employés de services différents signalent le même e-mail suspect. Certains ont déjà saisi leurs identifiants et n'ont plus accès à leur compte. L'incident est escaladé pour en mesurer l'étendue. Matériel fourni : un dossier `phish-emails` avec les e-mails reçus.

**Hypothèse de départ :** une campagne de collecte d'identifiants. Les e-mails mènent vers une fausse page de connexion. Si l'attaquant a été négligent, son serveur peut en révéler davantage : l'outil utilisé, les comptes touchés, et où partent les identifiants.

## Les e-mails de la campagne

:::question
Qui a reçu l'e-mail « Quote for Services Rendered », et quelle adresse l'attaquant a-t-il utilisée pour envoyer ses e-mails ?
:::

:::demarche
J'ouvre les e-mails du dossier un par un dans Thunderbird et je relève, pour chacun, le destinataire (**To**) et l'expéditeur (**From**).
:::

![Un e-mail de la campagne (adresses masquées)](../../../../assets/write-ups/snapped-phish-ing-line/email.png)

:::constat
La même adresse d'expéditeur, sur un domaine sans rapport avec l'entreprise, écrit à des employés de services différents : c'est une campagne, pas un e-mail isolé. Le message est générique (« Good Day! », « As discussed ») et repose entièrement sur la pièce jointe, présentée comme un devis.
:::

## La pièce jointe HTML

:::question
Vers quel domaine racine redirige la pièce jointe de l'e-mail adressé à Zoe Duncan ?
:::

:::demarche
La pièce jointe est un fichier `.html`. Je l'ouvre : elle redirige aussitôt vers une adresse externe. Le **domaine racine**, c'est le nom de domaine enregistré, sans les sous-domaines ni le chemin de l'URL.
:::

:::constat
Une pièce jointe HTML n'est pas un document : c'est une page web qui s'ouvre dans le navigateur. Elle sert ici de simple redirection vers le site de l'attaquant, ce qui évite de mettre le lien malveillant directement dans le corps de l'e-mail.
:::

:::astuce
Pour lire une redirection sans la suivre, on peut ouvrir le fichier `.html` dans un éditeur de texte et y chercher l'URL.
:::

## La fausse page de connexion

:::question
Quelle entreprise la page de connexion imite-t-elle ?
:::

:::demarche
J'ouvre la pièce jointe dans le navigateur de la machine virtuelle, et je regarde la page d'arrivée : son logo, et son adresse dans la barre du navigateur.
:::

:::constat
La page imite le portail de connexion d'un grand éditeur et affiche déjà l'adresse e-mail de la destinataire : il ne reste qu'à taper le mot de passe. Pourtant, l'adresse dans la barre n'a rien à voir avec l'éditeur, et le navigateur signale une connexion non sécurisée (HTTP).
:::

## Le kit de phishing exposé

:::question
Quel fichier d'archive se trouve dans le dossier `/data` du site ?
:::

:::demarche
Je remonte l'URL de la fausse page jusqu'au dossier `/data`. Le serveur affiche un **Index of /data** : la liste des fichiers du dossier, parce que l'indexation des répertoires n'a pas été désactivée.
:::

![Index du dossier /data (noms et domaine masqués)](../../../../assets/write-ups/snapped-phish-ing-line/index-data.png)

:::constat
Le dossier contient une archive ZIP et un dossier du même nom : le **kit de phishing**, l'ensemble des pages et des scripts que l'attaquant a déployés sur le serveur, laissé en téléchargement.
:::

## Le kit dans VirusTotal

:::question
Quel est le SHA-256 de l'archive, quelle autre catégorie de menace VirusTotal lui attribue-t-il, et combien de fichiers contient-elle ?
:::

:::demarche
Je télécharge l'archive dans la machine virtuelle et je calcule son empreinte, puis je la recherche dans VirusTotal. Les catégories de menace sont sur la page principale (**Threat categories**), le contenu de l'archive dans l'onglet **Details**.
:::

```bash title="hash du kit"
sha256sum <archive>.zip
```

:::constat
VirusTotal connaît déjà ce kit : il est classé phishing, mais aussi dans une autre catégorie. Le nombre de fichiers donne l'ampleur de l'outil : pages, images, scripts de traitement. Voir [Lire un rapport VirusTotal](../../05-threat-intel/fichiers-et-hashes.md#lire-un-rapport-virustotal).
:::

## Les identifiants capturés

:::question
Quel utilisateur a saisi ses identifiants plus d'une fois ?
:::

:::demarche
Dans le dossier du kit sur le serveur, un fichier `log.txt` est lui aussi accessible. Je le lis : chaque saisie y forme un bloc, avec l'adresse e-mail, le mot de passe, l'IP du client, son navigateur, son pays et la date. Je cherche l'adresse qui revient deux fois.
:::

:::constat
Le journal donne la liste exacte des comptes compromis, mots de passe compris, lisible par n'importe qui : ce sont les comptes à bloquer et dont il faut changer le mot de passe en priorité. Il montre aussi que plusieurs employés de l'entreprise ont saisi leurs identifiants à quelques minutes d'intervalle.
:::

## L'adresse de collecte

:::question
Quelle adresse e-mail l'attaquant utilise-t-il pour recevoir les identifiants volés ?
:::

:::demarche
J'extrais l'archive du kit et j'ouvre le script qui reçoit le formulaire de connexion, `submit.php`.
:::

![Le script submit.php du kit (adresse de collecte et chemin masqués)](../../../../assets/write-ups/snapped-phish-ing-line/submit-php.png)

:::constat
Le script construit un message avec exactement les champs du `log.txt` (e-mail, mot de passe, IP, navigateur, pays, date, et la même signature « Created BY Real Carder »), puis l'envoie à l'adresse de la variable `$send`. Le kit écrit donc chaque identifiant dans le journal **et** l'envoie par e-mail à l'attaquant.
:::

## Le fichier caché

:::question
Quelle valeur secrète contient le fichier `flag.txt` du site ?
:::

:::demarche
Le fichier se trouve dans le sous-dossier du kit. Il contient une chaîne terminée par `=` : du Base64. Je la décode dans CyberChef avec **From Base64**. Le résultat se lit à l'envers : j'ajoute la recette **Reverse**.
:::

![Recette CyberChef (entrée et sortie masquées)](../../../../assets/write-ups/snapped-phish-ing-line/cyberchef.png)

:::constat
Deux transformations simples s'enchaînent : un encodage, puis une inversion. Dans CyberChef, on les défait dans l'ordre inverse.
:::

## Timeline reconstituée

D'après les dates du `log.txt` (fuseau du serveur).

:::timeline
| Heure | Événement | Source |
| --- | --- | --- |
| 29/06 10:00 | Première saisie d'identifiants enregistrée, depuis une adresse externe à l'entreprise. | log.txt |
| 29/06 10:01 | Plusieurs comptes de l'entreprise saisissent leurs identifiants, l'un deux fois. | log.txt |

:::

## Ce que j'en retiens

:::points
- **Plusieurs destinataires, un même expéditeur : une campagne.** Relever tous les destinataires donne le périmètre de l'incident.
- **Une pièce jointe HTML est une page web.** Elle peut rediriger vers un site malveillant sans qu'aucun lien n'apparaisse dans l'e-mail.
- **Remonter l'URL du site.** Un dossier listé par le serveur peut exposer le kit, ses scripts et ses journaux.
- **Le journal du kit donne l'impact.** La liste des comptes compromis, c'est la liste des mots de passe à réinitialiser.
- **Lire le script de collecte.** Il dit où partent les identifiants : un indicateur de plus sur l'attaquant.
:::
