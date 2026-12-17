---
layout: wiki
title: "Retour sur la Visio d'information sur l'Utilisation du MQTT"
description: "Bonjour tout le monde , Le 3 décembre 2026 s'est tenue la réunion d'information sur le MQTT. Je tiens tout d'abord à remercier toutes les personnes…"
date: 2026-12-17
category: "Nouvelle du projet"
author_github: "1234LUCIUS"
author_name: "Thomas VAN NIEUWENBERG"
image: "/assets/social-card-normandie-optimized.jpg"
image_alt: "Illustration du réseau radio maillé du Projet d’Interconnexion Normand"
card_image: ""
card_image_alt: ""
seo:
  type: "NewsArticle"
author:
  name: "Thomas VAN NIEUWENBERG"
  url: "https://github.com/1234LUCIUS"
---

# Retour sur la Visio d'information sur l'Utilisation du MQTT

Bonjour tout le monde ,

Le **3 décembre 2026** s'est tenue la réunion d'information sur le MQTT. Je tiens tout d'abord à remercier toutes les personnes présentes, qui ont pu exprimer leur point de vue sur l'utilisation du MQTT.

Lors de cette visio, j'ai tout d'abord expliqué dans les grandes lignes ce qu'est le MQTT et ses diverses utilisations (domotique, collecte de données, accès à la télémétrie d'un nœud distant, etc.).

Nous avons par la suite abordé le sujet de l'utilisation actuelle du MQTT depuis Le Havre, qui consiste à faire passer les messages via Internet.

Il en est ressorti que cette utilisation est contre-productive dans le sens où nous souhaitons développer un réseau résilient, qui doit pouvoir fonctionner en toutes circonstances (catastrophes naturelles, coupures réseau, coupures électriques).

Je pense que l'idée du radio club du Havre d'utiliser le MQTT part d'un bon sentiment : vouloir relier les personnes isolées au réseau.

Et le risque, en utilisant le MQTT, c'est la simplicité.

La simplicité ? Oui ! Une personne isolée qui débute et qui découvre le MQTT, et qui arrive en deux clics à communiquer avec le réseau, risque de s'arrêter là, car elle ne verrait plus l'utilité d'installer des répéteurs pour sortir de l'isolement radio. Après tout, grâce à la passerelle MQTT, elle communique désormais avec tout le monde.

C'est humain de chercher la simplicité, mais dans notre cas, le MQTT n'est pas une solution. Car si demain le réseau tombe, le MQTT ne sera plus là pour permettre à M. Dupont de communiquer avec le réseau : **il sera seul**.

Donc, pour l'instant, il ne faut pas se précipiter et faire grandir le réseau trop vite si c'est dans ces conditions. Il faut que l'on vise le 100 % radio et la résilience (regardez où en sont les **Bretons** aujourd'hui, **sans avoir jamais utilisé le MQTT**).

Autre sujet traité : le MQTT est-il compatible avec MeshCore ?

La réponse est majoritairement non, et à raison.

Si le MQTT était, par défaut, une option à cocher dans l'application, alors oui, peut-être que son utilisation aurait été envisageable (et encore, mais chacun fait ce qu'il veut). Seulement, ce n'est pas le cas : il n'existe aucune option permettant de le faire, contrairement à Meshtastic, qui offrait cette possibilité à la fois pour le report de position sur la carte, mais aussi pour les messages (au choix).

Autre point soulevé : les traces sur les cartes Live sont faussées lorsque le MQTT est utilisé. Cela peut donc donner de faux espoirs aux nouveaux arrivants.

Par conséquent, **désormais, l'utilisation du MQTT doit être inscrite dans le nom des répéteurs**.

Nous pouvons donc en conclure que l'usage du MQTT sur MeshCore n'est pas natif et ne doit pas être utilisé pour les communications.

Tous les prochains tests MQTT devront être signalés sur les groupes officiels (Discord officiel MeshCore.io, dans les sections France et Région Normandie, ainsi que sur notre serveur), avec une date de début et une date de fin d'expérimentation.

Voilà pour ce petit (long !) débrief de cette visio du **3 décembre 2026**.

Encore une fois, merci à tous ceux qui étaient présents lors de cette réunion ! 😉

Au plaisir sur le Mesh,

Thomas

## Photos

<img width="1536" height="1024" alt="illustration actu" src="https://github.com/user-attachments/assets/e29daa07-5c0e-484e-86d1-ddf243f666d9" />

## Sources

_No response_

---

*Proposition validée depuis l’issue #6.*
