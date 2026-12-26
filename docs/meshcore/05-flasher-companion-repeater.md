
# Partie 3 — Configurer l’administration distante sans CLI

Cette méthode utilise le **panneau officiel de configuration USB MeshCore** :

**[Ouvrir MeshCore Repeater / Room server USB setup](https://config.meshcore.io/)**

Il n’est pas nécessaire d’utiliser la CLI pour préparer l’administration distante. Le panneau USB permet de renseigner le nom du Repeater, sa position, la fréquence, les paramètres radio, le mot de passe administrateur et, si nécessaire, le mot de passe invité.

La [FAQ officielle MeshCore](https://docs.meshcore.io/faq/) indique que ce panneau sert à configurer un Repeater ou un Room Server après le flash, notamment le nom, la fréquence, les paramètres associés, la position et les mots de passe. La configuration se fait avec le Repeater relié par USB à un ordinateur utilisant Chrome ou un navigateur compatible Web Serial.

> **Attention :** effectuez toute la configuration sur table, avec l’antenne branchée et une alimentation stable, avant d’installer le Repeater en hauteur. Ne publiez jamais le mot de passe administrateur ni la clé privée.

## 1. Ouvrir le panneau USB officiel

1. Flashez d’abord le firmware **Repeater** avec le [Web Flasher officiel MeshCore](https://flasher.meshcore.io/).
2. Branchez le Repeater au PC avec un câble USB de données.
3. Laissez l’antenne connectée avant d’alimenter l’appareil.
4. Ouvrez [config.meshcore.io](https://config.meshcore.io/) dans Chrome ou Chromium.
5. Cliquez sur **Connect**.
6. Sélectionnez le port série correspondant au Repeater.
7. Attendez que le panneau affiche les informations du firmware et du rôle **repeater**.

![Panneau officiel MeshCore de configuration USB d’un Repeater ou Room Server](../assets/meshcore-remote-admin/usb-setup-panel.png)

*Écran réel du panneau officiel [config.meshcore.io](https://config.meshcore.io/) avant la connexion USB. Le contenu détaillé apparaît après avoir cliqué sur **Connect** et sélectionné le port du Repeater.*

Si le port n’apparaît pas, essayez un autre câble USB de données, fermez le Web Flasher ou tout logiciel utilisant le port série, puis rechargez la page.

## 2. Renseigner le nom et la position

Dans la section **Name & Location** du panneau :

- **Name** : indiquez un nom court et public, par exemple `PINCON-REPEATER` ;
- **Latitude** et **Longitude** : renseignez la position du site uniquement si elle peut être publiée ; utilisez une position générale pour un site privé ou sensible.

Le nom est visible dans les annonces et peut apparaître dans les cartes MeshCore. N’utilisez pas le nom complet d’une personne, une adresse privée ou une information qui faciliterait l’accès à un site protégé.

![Panneau USB MeshCore avec les sections Name & Location et Access](../assets/meshcore-remote-admin/config-name-access.jpg)

*Capture du panneau de configuration USB MeshCore montrant les champs **Name & Location**, **New Admin password** et **Guest password**. Source : [J-Rat Techworks — MeshCore Web Flasher: How to Flash and Set Up a Repeater](https://j-rat.com/meshcore-web-flasher-how-to-flash-and-set-up-a-repeater/). Les valeurs de la capture ne sont pas celles du projet.*

## 3. Configurer l’accès administrateur

Dans la section **Access** :

1. Repérez le champ **New Admin password**.
2. Saisissez un mot de passe long, unique à ce Repeater.
3. Conservez-le dans un gestionnaire de mots de passe ou dans le dossier privé de maintenance.
4. Ne le publiez pas dans le wiki, GitHub, Discord, une issue ou une capture d’écran.
5. Laissez **Guest password** vide si vous n’avez pas besoin de l’accès invité, ou configurez-le uniquement selon la politique du projet.

Le mot de passe administrateur sert ensuite à ouvrir la gestion distante depuis l’application MeshCore. La FAQ officielle rappelle que le mot de passe administrateur par défaut est `password` : il doit être remplacé avant la pose du Repeater.

La capture ci-dessous montre l’emplacement des champs d’accès. Elle ne doit pas être copiée avec un vrai mot de passe :

![Champs d’accès du panneau officiel de configuration MeshCore](../assets/meshcore-remote-admin/config-access-radio.jpg)

*Le panneau permet aussi de régler les paramètres radio et les annonces. Source : [J-Rat Techworks — MeshCore Web Flasher: How to Flash and Set Up a Repeater](https://j-rat.com/meshcore-web-flasher-how-to-flash-and-set-up-a-repeater/). La capture utilise un autre pays et ne constitue pas le profil radio normand.*

## 4. Choisir le preset radio dans le panneau

Dans **Radio settings**, choisissez le **Preset** correspondant à votre pays ou à votre réseau. Le panneau affiche les champs liés au preset, notamment :

- **Frequency (MHz)** ;
- **Bandwidth (kHz)** ;
- **Spreading factor** ;
- **Coding rate** ;
- **TX Power (dBm)** ;
- **Duty cycle (%)** lorsque le champ est disponible.

Pour la France, utilisez le preset MeshCore adapté à la région et à la réglementation. Pour le réseau du Projet d’Interconnexion Normand, le profil documenté dans ce wiki est :

```text
869.618 MHz
62.5 kHz
SF8
CR8
```

Ne sélectionnez pas le preset australien visible sur certaines captures d’écran et ne recopiez pas ses valeurs. La capture sert uniquement à montrer où se trouvent les champs dans le panneau. Les paramètres doivent être identiques sur les appareils qui doivent communiquer ensemble.

La FAQ officielle indique également d’utiliser le preset radio du Web Flasher ou du client MeshCore pour la région concernée. En cas de doute sur la légalité d’une puissance ou d’une fréquence, arrêtez la configuration et demandez conseil.

## 5. Régler les annonces et enregistrer

Dans la section **Advertising**, vérifiez les paramètres proposés par le panneau :

- **Advert interval (minutes)** ;
- **Flood advert interval (hours)** ;
- **Flood max**.

Pour un Repeater normand, utilisez les valeurs validées par le projet et ne changez pas un intervalle uniquement pour faire apparaître plus souvent le nœud sur une carte. Les annonces consomment du temps d’antenne et de l’énergie.

Relisez toutes les sections avant d’enregistrer :

- rôle : **repeater** ;
- nom public ;
- position ou absence de position ;
- mot de passe administrateur ;
- preset radio et puissance ;
- annonces ;
- régions ou autres réglages proposés par la version du panneau.

Utilisez ensuite le bouton d’enregistrement ou d’application affiché par le panneau. Attendez la confirmation avant de débrancher le câble USB. Si le panneau demande un redémarrage, laissez le Repeater terminer son redémarrage, puis reconnectez-le et vérifiez que les valeurs sont toujours présentes.

## 6. Tester l’administration distante par RF

Après l’enregistrement :

1. Laissez le Repeater connecté quelques instants pour vérifier qu’il redémarre correctement.
2. Débranchez puis réalimentez-le avec l’antenne connectée.
3. Utilisez un **Companion BLE** relié à l’application MeshCore, ou un **T-Deck** MeshCore compatible avec l’administration distante.
4. Attendez que l’annonce du Repeater apparaisse dans la liste des contacts ou des nœuds.
5. Ouvrez la fiche du Repeater.
6. Choisissez la fonction de gestion du Repeater.
7. Saisissez le mot de passe défini dans **New Admin password**.
8. Consultez **Status** ou **Telemetry** pour vérifier que le Repeater répond.

L’administration distante passe alors par le réseau radio MeshCore. Elle ne nécessite pas de CLI pour la configuration initiale. La disponibilité du délai d’attente et certaines fonctions avancées peuvent dépendre du client utilisé et de son déverrouillage, comme l’explique la FAQ officielle MeshCore.

## 7. Ce qu’il ne faut pas faire

- Ne débranchez pas le Repeater pendant l’écriture des réglages.
- Ne laissez pas le mot de passe `password` sur un appareil installé.
- Ne saisissez pas un mot de passe réel dans une capture ou un tutoriel public.
- Ne recopiez pas la fréquence d’une capture provenant d’un autre pays.
- Ne modifiez pas la fréquence à distance pour corriger une erreur : conservez un accès USB.
- N’utilisez pas **Factory reset** sauf si vous acceptez l’effacement et disposez d’un plan de récupération.
- Ne partagez jamais la clé privée affichée ou copiée par un outil de configuration.

La CLI MeshCore reste une méthode avancée documentée séparément, mais elle n’est pas nécessaire pour suivre cette procédure avec le panneau USB officiel.

## Sources officielles MeshCore

- [Panneau officiel Repeater / Room Server USB setup](https://config.meshcore.io/) — configuration par USB ;
- [FAQ officielle MeshCore — administration des serveurs](https://docs.meshcore.io/faq/) — panneau USB, administration distante RF et mots de passe ;
- [Web Flasher officiel MeshCore](https://flasher.meshcore.io/) — flash du firmware ;
- [Référence officielle CLI MeshCore](https://docs.meshcore.io/cli_commands) — référence complémentaire pour les utilisateurs avancés.

Pour toute question sur le profil normand, contactez le [serveur Discord du Projet d’Interconnexion Normand](https://discord.gg/HnAfYUSU82) ou [projet.interconnection.normand@gmail.com](mailto:projet.interconnection.normand@gmail.com). Ne partagez jamais de clé privée, mot de passe, QR code, adresse exacte du site ou export complet de configuration.
