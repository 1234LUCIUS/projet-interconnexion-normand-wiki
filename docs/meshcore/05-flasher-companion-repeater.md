---
layout: wiki
title: "Flasher et configurer un appareil MeshCore"
description: "Tutoriel pour flasher un appareil MeshCore en Companion, Repeater ou Room Server, puis appliquer les commandes normandes par département."
theme: "Configurer MeshCore"
theme_url: "/explorer-le-wiki.html#meshcore"
---

# Flasher et configurer un appareil MeshCore

![Préparer un nœud LoRa avant de choisir et flasher son firmware](../assets/illustrations/first-node-setup.webp)

Ce guide explique comment installer MeshCore sur un appareil LoRa compatible. Il distingue deux usages :

- **Companion** : votre nœud personnel, relié au téléphone ou à l’ordinateur ;
- **Repeater** : un répéteur permanent, installé pour étendre la couverture.

Pour le Projet d’Interconnexion Normand, un nouveau membre doit commencer par un **Companion**. Le rôle **Repeater** est réservé à un appareil dédié, un emplacement autorisé et une personne chargée de la maintenance.

## Avant de commencer

Préparez un ordinateur équipé d’un navigateur compatible Web Serial, de préférence Chrome ou Chromium, un câble USB de données, l’appareil LoRa, son antenne et une alimentation stable. Un câble USB de recharge uniquement ne fonctionnera pas.

Vérifiez le modèle exact de la carte dans le [Web Flasher officiel MeshCore](https://flasher.meshcore.io/). Une carte qui ressemble à votre modèle peut utiliser une autre puce ou une autre mémoire. Ne sélectionnez pas un modèle “proche”.

<img src="../assets/meshcore-flasher/01-choisir-le-materiel.webp" alt="Écran de sélection du matériel dans le Web Flasher MeshCore" loading="lazy" decoding="async">

*Exemple visuel avec une carte Heltec v4. Votre liste peut être différente : sélectionnez toujours le modèle imprimé sur votre appareil.*

Branchez l’antenne avant d’alimenter la radio. Retirez les autres appareils USB qui pourraient utiliser le même port série. Fermez les applications de terminal, PlatformIO, Arduino IDE ou tout autre programme qui pourrait bloquer le port.

## Sauvegarder avant de flasher

Si l’appareil fonctionne déjà, notez son rôle, son nom, sa version, sa fréquence, son profil radio, son scope, ses canaux et son emplacement. Exportez la configuration lorsque l’application le permet, mais ne publiez jamais cet export : il peut contenir des clés, des mots de passe ou des identifiants.

Un flash peut effacer la configuration précédente. Considérez toujours l’opération comme une remise à zéro potentielle.

# Partie 1 — Flasher un Companion

## Quand choisir Companion ?

Choisissez **Companion** pour votre premier appareil, pour un nœud porté avec vous ou pour un appareil relié à l’application MeshCore. Le Companion permet d’envoyer et de recevoir des messages, de découvrir des répéteurs et de tester la couverture. Il n’est pas un répéteur permanent.

## Étape 1 — Ouvrir le flasher

1. Ouvrez le [Web Flasher MeshCore](https://flasher.meshcore.io/).
2. Branchez l’appareil avec le câble USB de données.
3. Autorisez le navigateur à accéder au port série.
4. Sélectionnez le modèle exact de l’appareil.
5. Choisissez le firmware **Companion**.
6. Choisissez BLE si le téléphone doit se connecter en Bluetooth, ou USB Serial si l’appareil sera relié par câble à un ordinateur ou à un client compatible.

<img src="../assets/meshcore-flasher/02-choisir-le-role.webp" alt="Écran de choix du rôle dans le Web Flasher MeshCore" loading="lazy" decoding="async">

*Pour un nœud personnel, choisissez « Companion Bluetooth » ou « Companion USB ». Le bouton « Repeater » est réservé au relais permanent.*

Ne débranchez pas l’appareil pendant l’effacement ou l’écriture du firmware. Si le navigateur affiche un journal, conservez-le uniquement après avoir retiré les clés, adresses privées et informations sensibles.

## Étape 2 — Premier démarrage

Après le flash, redémarrez l’appareil si le flasher le demande. Ouvrez l’application MeshCore ou le client Web officiel [app.meshcore.nz](https://app.meshcore.nz/), puis connectez le Companion par BLE ou USB selon le firmware choisi.

<img src="../assets/meshcore-flasher/03-companion-version-flash.webp" alt="Écran de flash du Companion Bluetooth MeshCore" loading="lazy" decoding="async">

*Vérifiez la version affichée, laissez « Erase device » activé uniquement si vous acceptez l’effacement, puis cliquez sur « Flash! ».*

Donnez au nœud un nom court qui ne révèle pas votre nom complet, votre adresse ou votre position. Vérifiez que l’antenne est bien connectée et que l’appareil ne chauffe pas anormalement.

## Étape 3 — Réglage radio normand

Pour rejoindre le réseau MeshCore du Projet d’Interconnexion Normand, utilisez le profil annoncé par les mainteneurs :

```text
Fréquence : 869.618 MHz
Bande passante : 62.5 kHz
Spreading Factor : 8
Coding Rate : 8
```

Dans les interfaces qui utilisent une commande radio :

```text
set radio 869.618,62.5,8,8
```

La fréquence et les paramètres radio doivent correspondre au réseau que vous voulez rejoindre. Ne mélangez pas ce profil MeshCore avec l’ancienne configuration Meshtastic `869.525 MHz / LongFast`.

## Étape 4 — Réglage du scope

Pour un Companion normand, le scope par défaut du projet est `fr`. Activez les chemins sur deux octets dans les réglages de l’application lorsque votre version et le réseau sont compatibles avec ce choix.

Choisissez ensuite le scope du canal selon l’usage : `fr` pour `#fr`,`fr-nor`pour le canal régional `#fr-nor`, à l'échelle d'un département `fr-14`,`fr-50 `, `fr-61`, `fr-27`, `fr-76` pour les canaux departementaux `#fr-14`... 

## Étape 5 — Test du Companion

Faites un premier test à quelques mètres d’un autre appareil MeshCore connu. Envoyez un message court et non sensible. Vérifiez que le nœud est visible, que le message est reçu et que le chemin est cohérent.

Puis testez dans un second emplacement. Notez le modèle, le firmware, le profil radio, le scope, l’antenne et le résultat. Pour contribuer à la couverture, consultez le [guide de test radio](../terrain/01-test-radio.html) et les [cartes officielles des nœuds et de la couverture](../04-carte-interactive.html).

# Partie 2 — Flasher un Repeater

## Quand choisir Repeater ?

Choisissez **Repeater** uniquement si vous voulez installer un relais permanent. Il faut un emplacement autorisé, une antenne adaptée, une alimentation fiable, un boîtier approprié et une personne qui pourra intervenir physiquement.

Un Repeater n’est pas un Companion plus puissant. Il a un rôle différent et doit être configuré, testé et maintenu comme une petite infrastructure.

## Étape 1 — Préparer le site et le matériel

Avant le flash, vérifiez l’autorisation du propriétaire du site, la hauteur, la sécurité électrique, la protection contre l’eau, le vent, la foudre, la chaleur et le vol. Préparez une solution de récupération USB ou un accès physique.

Utilisez un appareil dédié. Ne transformez pas votre seul Companion en Repeater sans prévoir un autre appareil pour communiquer avec le réseau pendant la maintenance.

## Étape 2 — Flasher le firmware Repeater

1. Ouvrez le [Web Flasher officiel MeshCore](https://flasher.meshcore.io/).
2. Branchez le Repeater par USB avec un câble de données.
3. Sélectionnez le modèle exact.
4. Choisissez le firmware **Repeater**.
5. Lancez l’effacement et l’installation.
6. Attendez la fin complète du flash et ne débranchez pas l’appareil pendant l’opération.
7. Redémarrez lorsque le flasher le demande.

<img src="../assets/meshcore-flasher/04-repeater-version-flash.webp" alt="Écran de flash du Repeater MeshCore" loading="lazy" decoding="async">

*L’écran Repeater affiche le rôle, la version et le bouton « Flash! ». La configuration du relais se fait ensuite via la console ou le configurateur.*

Pour la configuration par console USB, le [configurateur MeshCore](https://config.meshcore.io/) et la fonction console du flasher peuvent être utilisés selon le matériel et la version installée.

<img src="../assets/meshcore-flasher/05-configurateur-usb.webp" alt="Écran de connexion du configurateur USB MeshCore" loading="lazy" decoding="async">

*Cliquez sur « Connect », sélectionnez le port série du répéteur, puis utilisez la console pour appliquer les commandes de configuration. Ne débranchez pas le répéteur pendant l’écriture.*

Pour le matériel solaire Seeed, consultez aussi la page dédiée au [SenseCAP Solar Node P1-Pro](./06-sensecap-p1-pro.html). Dans ce wiki, nous partons du principe que le P1-Pro n’est pas pré-flashé ou que son firmware doit être vérifié : suivez donc la procédure complète de flash Repeater avant la configuration.

## Étape 3 — Appliquer la configuration normande {#configuration-normande}

Les cinq profils reprennent exactement les commandes et leur ordre fournis. Sélectionnez le département du Repeater pour afficher le bloc à saisir dans la console CLI du flasher.

{% include repeater-map.html %}

Un répéteur ne doit déclarer des départements voisins que s’il reçoit réellement des nœuds ou des répéteurs de ces zones. Ajouter un scope ne crée pas une couverture radio.

La version détaillée et les explications de chaque commande sont dans [Profils MeshCore France / Normandie](./03-profils-france-normandie.html) et [Régions et scopes](./04-regions-et-scopes.html).

## Étape 4 — Nom, position et accès

Définissez un nom de répéteur qui indique sa zone générale sans publier une adresse privée. Si la position est nécessaire à la cartographie, utilisez une position publique approximative et vérifiez qu’elle ne met pas le site en danger.

Changez les mots de passe par défaut lorsque la version et le rôle les utilisent. Ne partagez jamais un mot de passe d’administration dans une issue GitHub, un canal public ou une capture d’écran.

## Étape 5 — Test avant installation

Testez le Repeater sur table avec un Companion. Vérifiez la radio, les annonces, les paquets reçus, les statistiques, la température et l’alimentation. Testez ensuite depuis plusieurs directions autour du futur site.

Après installation, comparez la couverture réelle avec la simulation. Un répéteur doit être placé haut, dégagé, accessible et suffisamment éloigné des sources de bruit radio. La hauteur et l’antenne comptent souvent davantage qu’une puissance supplémentaire.

## Étape 6 — Maintenance

Notez le modèle, la version, le rôle, le profil radio, les scopes, l’antenne, l’alimentation, le propriétaire du site et le responsable de maintenance. Gardez une sauvegarde hors ligne et un plan de récupération.

Surveillez périodiquement les statistiques radio, les paquets, l’autonomie et les redémarrages. Annoncez les changements de fréquence, de scope ou de firmware avant de les appliquer.

## Dépannage du flash

- **Le port n’apparaît pas :** essayez un autre câble USB de données, un autre port et fermez les logiciels qui utilisent le port série.
- **Le flash échoue immédiatement :** vérifiez le modèle exact, le navigateur et le mode USB de la carte.
- **L’appareil ne répond plus :** débranchez, attendez quelques secondes, rebranchez avec l’antenne installée et relancez le flasher officiel.
- **Le nœud est visible mais aucun message ne passe :** vérifiez région, fréquence, bande passante, SF, CR, scope et canal.
- **Le Repeater est visible mais ne relaie pas :** vérifiez son rôle, son alimentation, ses annonces, ses statistiques et la configuration des régions.

Si vous êtes bloqué, demandez de l’aide sur le [serveur Discord du Projet d’Interconnexion Normand](https://discord.gg/HnAfYUSU82) ou par e-mail à [projet.interconnection.normand@gmail.com](mailto:projet.interconnection.normand@gmail.com). Ne publiez pas de clé privée, mot de passe, QR code, adresse exacte ou export complet de configuration.


# Partie 3 — Administrer le Repeater à distance par LoRa

Une fois le Repeater installé en hauteur, il n’est généralement plus possible de lui brancher un câble USB. MeshCore permet alors de se connecter au Repeater depuis l’application MeshCore, par le réseau radio LoRa. La commande envoyée peut traverser d’autres Repeaters lorsqu’un chemin est connu ou être diffusée par inondation lorsque le chemin direct n’est pas encore connu.

> **Important — accès à préparer avant la pose :** l’administration distante ne remplace pas un accès physique de secours. Conservez un câble USB, un ordinateur compatible et une personne capable d’intervenir sur le site. Une mauvaise modification radio peut rendre le Repeater invisible et imposer un retour sur place.

## Ce qu’il faut préparer en USB avant de monter le Repeater

Effectuez cette étape lorsque le Repeater est encore sur la table, avec l’antenne branchée et votre Companion à proximité.

### 1. Vérifier la version et le profil radio

Dans la console USB du flasher ou du configurateur, vérifiez d’abord le firmware et les paramètres radio :

```text
ver
get radio
get name
```

Pour le profil communautaire normand utilisé dans ce wiki, la réponse radio attendue est :

```text
869.618,62.5,8,8
```

Si vous devez encore l’appliquer, faites-le par USB avant l’installation :

```text
set radio 869.618,62.5,8,8
```

Puis redémarrez et vérifiez à nouveau :

```text
reboot
get radio
```

> Après `reboot`, il est normal de ne recevoir aucune réponse à la commande elle-même. Attendez la fin du redémarrage, puis reconnectez-vous au Repeater.

### 2. Remplacer le mot de passe administrateur d’usine

Le mot de passe d’usine ne doit jamais rester actif sur un Repeater installé. Depuis la console USB, utilisez un mot de passe long, unique à ce Repeater et conservé dans un gestionnaire de mots de passe :

```text
password MOT_DE_PASSE_LONG_ET_UNIQUE
```

N’utilisez pas cet exemple tel quel. Ne mettez jamais le vrai mot de passe dans le wiki, une capture d’écran, une issue GitHub ou Discord. Toute personne qui connaît le mot de passe administrateur peut tenter de se connecter au Repeater.

### 3. Vérifier les annonces

Depuis le Companion placé à proximité, vérifiez que le Repeater est visible après son annonce :

```text
advert
```

Attendez quelques secondes, puis actualisez la liste des nœuds dans l’application MeshCore. Le Repeater doit apparaître avec son nom, sa version et une qualité de liaison suffisante.

## Étape 1 — Sélectionner le Repeater dans l’application

1. Ouvrez l’application MeshCore sur votre téléphone ou votre Companion.
2. Vérifiez que le Companion est connecté en BLE ou en USB.
3. Ouvrez la liste des **Nœuds et contacts**.
4. Attendez l’annonce du Repeater ou actualisez la liste.
5. Sélectionnez le Repeater concerné, par exemple `PINCON-REPEATER`.

![Illustration de la sélection d’un Repeater MeshCore dans l’application](../assets/meshcore-remote-admin/01-selection-repeater.png)

*Capture illustrative : les noms et les données affichés sont fictifs. L’interface peut varier selon la version de l’application MeshCore.*

Si le Repeater n’apparaît pas : rapprochez temporairement le Companion, vérifiez que l’antenne est branchée, confirmez le profil radio et contrôlez que le Repeater émet bien ses annonces. Ne modifiez pas encore la fréquence à distance.

## Étape 2 — Ouvrir la connexion administrateur

Dans la fiche du Repeater, ouvrez l’onglet ou l’action **Administration**, **Admin login** ou **Se connecter comme administrateur** selon la version de l’application.

Saisissez le mot de passe défini pendant la préparation USB. La connexion est envoyée par LoRa ; elle peut donc prendre plusieurs secondes ou davantage si plusieurs Repeaters sont nécessaires pour atteindre la cible.

![Illustration de la connexion administrateur distante à un Repeater MeshCore](../assets/meshcore-remote-admin/02-connexion-administrateur.png)

*Capture illustrative : le mot de passe est volontairement masqué et fictif. Ne capturez jamais votre véritable mot de passe.*

Une fois connecté, vérifiez le nom du Repeater et sa version avant d’envoyer une commande. Si la liaison est instable, ne multipliez pas les tentatives : rapprochez-vous ou utilisez un autre chemin radio.

## Étape 3 — Vérifier l’état sans modifier la configuration

Commencez toujours par des commandes de lecture. Elles permettent de confirmer que vous administrez le bon appareil :

```text
ver
get name
get radio
clock
neighbors
```

Selon le firmware et le rôle, certaines informations détaillées sont réservées à la console USB. Un résultat vide ou une absence de réponse ne signifie pas nécessairement que le Repeater est arrêté : une commande peut être en cours, le paquet peut avoir expiré ou le nœud peut redémarrer.

![Illustration de la console de commandes MeshCore à distance](../assets/meshcore-remote-admin/03-console-commandes.png)

*Capture illustrative : les réponses sont représentatives et la présentation exacte dépend de la version de l’application.*

## Étape 4 — Commandes adaptées à l’administration distante

Les commandes suivantes sont généralement adaptées à une maintenance à distance, à condition de connaître leur effet et de garder une solution de récupération :

| Objectif | Commande | Remarque |
| --- | --- | --- |
| Vérifier le firmware | `ver` | Lecture seule. |
| Vérifier le profil radio | `get radio` | Lecture seule ; confirmez les quatre paramètres. |
| Vérifier le nom | `get name` | Lecture seule. |
| Changer le nom public | `set name NOM_DU_REPEATER` | Évitez une adresse privée ou un nom trop long. |
| Envoyer une annonce immédiate | `advert` | Utile après une maintenance. |
| Lire l’heure | `clock` | Contrôle simple de l’état du nœud. |
| Synchroniser puis redémarrer | `clkreboot` | À utiliser seulement si le redémarrage est acceptable. |
| Redémarrer | `reboot` | Aucune réponse finale n’est normale. Attendez ensuite une nouvelle annonce. |
| Lire les voisins | `neighbors` | Liste des Repeaters récemment entendus. |
| Lire le nom avant modification | `get name` | À faire avant `set name`. |
| Lire la puissance configurée | `get tx` | La valeur autorisée dépend du matériel et de la réglementation. |
| Régler la puissance | `set tx VALEUR_DBM` | Vérifiez la conformité française et le matériel avant application. |

Pour les paramètres du projet normand, une maintenance peut par exemple vérifier les valeurs suivantes sans les modifier :

```text
get radio
get name
neighbors
```

Les commandes de région et de configuration peuvent également être envoyées à distance lorsqu’elles sont prises en charge par votre version, mais faites une seule modification à la fois et vérifiez ensuite avec une commande de lecture. Ne changez pas simultanément la radio, les régions, les annonces et le mot de passe.

## Étape 5 — Modifier une valeur de manière contrôlée

Pour toute modification à distance :

1. Notez la valeur actuelle avec une commande `get`.
2. Vérifiez que vous êtes connecté au bon Repeater.
3. Envoyez une seule commande.
4. Attendez la réponse ou la nouvelle annonce.
5. Relisez la valeur avec `get`.
6. Notez la date, la commande, l’auteur de la maintenance et le résultat dans le journal du projet.

Exemple sans changement de fréquence :

```text
get name
set name PINCON-REPEATER
get name
advert
```

Si la commande est suivie d’un redémarrage, attendez que le Repeater annonce de nouveau sa présence avant d’enchaîner. Ne débranchez jamais l’alimentation à distance pendant une écriture ou une mise à jour.

## Commandes à ne pas envoyer à distance sans plan de récupération

Certaines commandes peuvent supprimer l’accès radio ou nécessitent explicitement une liaison série USB :

- `set freq ...` : changement de fréquence réservé à l’USB dans la documentation MeshCore ;
- `erase` : effacement complet et destructif du stockage ;
- `get prv.key` : lecture de la clé privée, à ne jamais demander ni publier ;
- `set radio ...` : une valeur incorrecte peut rendre le Repeater inaudible ;
- `tempradio ...` : même temporaire, une mauvaise valeur peut interrompre la liaison ;
- `start ota` : mise à jour firmware à distance, à réserver à une procédure testée avec le bon fichier et un plan de retour ;
- `reboot`, `clkreboot` ou `poweroff` : à ne lancer que si quelqu’un peut confirmer le retour du nœud.

La référence officielle des commandes est disponible dans la [documentation CLI MeshCore](https://docs.meshcore.io/cli_commands). Les commandes et les restrictions peuvent évoluer avec le firmware : vérifiez toujours la version installée avant une opération de maintenance.

## Dépannage de l’administration distante

- **Le Repeater n’apparaît pas :** vérifiez l’antenne, l’alimentation, l’annonce, le profil `869.618,62.5,8,8` et la proximité du Companion.
- **Le mot de passe est refusé :** ne multipliez pas les essais ; confirmez le mot de passe dans la fiche de maintenance ou revenez sur site avec l’USB.
- **La connexion expire :** rapprochez-vous, essayez un autre chemin radio et attendez la prochaine annonce.
- **Le Repeater redémarre mais ne revient pas :** attendez une annonce complète, puis vérifiez le profil radio avec une liaison USB si nécessaire.
- **Une commande ne répond pas :** elle peut être réservée à l’USB, non supportée par cette version ou avoir été interrompue par un redémarrage.
- **Le Repeater est devenu invisible après une modification radio :** n’envoyez pas d’autres commandes au hasard ; utilisez le plan de récupération USB.

Avant toute intervention sensible, demandez un avis sur le [serveur Discord du Projet d’Interconnexion Normand](https://discord.gg/HnAfYUSU82) ou par e-mail à [projet.interconnection.normand@gmail.com](mailto:projet.interconnection.normand@gmail.com). Ne partagez jamais de clé privée, mot de passe, QR code, adresse exacte du site ou export complet de configuration.
