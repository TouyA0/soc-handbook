---
title: "Outils"
description: "Cheat sheets des outils du quotidien : filtres, commandes et requêtes copiables d'un clic."
tags: []
updated: 2026-11-23
draft: false
---

Une cheat sheet par outil, pour retrouver en quelques secondes le filtre ou la commande dont on a besoin en pleine investigation. Pas de cours : chaque ligne est un filtre, une commande ou une action, avec ce qu'elle fait.

Sur le réseau, les outils se complètent : **Wireshark** pour ouvrir une capture et l'analyser paquet par paquet, **tcpdump et TShark** pour capturer et filtrer en ligne de commande, **Nmap** pour découvrir les hôtes et scanner les ports (et reconnaître ce que laisse un scan), **Snort** pour appliquer des règles et faire ressortir d'un coup les motifs déjà connus. Sur les postes Windows, **LOLBins** recense les outils intégrés que les attaquants détournent, avec les requêtes Splunk pour les repérer. Pour enquêter dans le SIEM, **Splunk** rassemble des requêtes prêtes par source (Windows, Linux, web), et **Elastic** fait de même dans Kibana. Hors SIEM, **jq** lit des journaux exportés en JSON directement en ligne de commande. Face à un e-mail suspect, **Phishing** rassemble les artefacts à relever et un outil par étape, des en-têtes à la sandbox.

Pour s'en servir vite :

- le champ **Filtrer cette page** en haut de chaque cheat sheet ne garde que les lignes qui contiennent les mots tapés ;
- le bouton **Copier** d'une ligne copie le filtre ou la commande ;
- depuis n'importe quelle page, **Ctrl K** puis le préfixe `f:` cherche un filtre dans toute la base, cheat sheets et fiches techniques comprises.

Les fiches techniques de [Menaces & détection](../03-menaces-detection/index.md) reprennent ces outils sur un cas précis : quel filtre, sur quelle trace, pour quelle attaque.
