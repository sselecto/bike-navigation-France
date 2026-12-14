# Vélo Grenoble — navigation à vélo

**Un remix du projet open source [Bike Navigation de Matthew Pidden](https://github.com/mattpidden/bike-navigation), adapté à Grenoble et à la France.** L’application Android calcule un itinéraire cyclable et transmet la position au petit écran fixé au vélo.

> Ce dépôt est une adaptation indépendante du projet d’origine. Il n’est pas publié ni maintenu par l’auteur d’origine.
>
> **Statut : version de test.** L’application a été essayée sur téléphone, mais l’écran Waveshare et le réveil tactile n’ont pas encore été validés sur le matériel.

## État du projet

- **Application Android :** application compilée et essayée avec des recherches de destination. Les itinéraires et temps restent à valider lors de trajets réels.
- **Carte :** couverture d’environ 65 × 65 km autour de Grenoble, intégrée à l’application et au firmware.
- **Écran ESP32 :** firmware compilé pour la carte Waveshare; l’écran n’a pas encore été testé sur le matériel.
- **Veille :** mise en veille profonde après deux minutes sans navigation; réveil tactile et autonomie à confirmer sur la carte réelle.

Les visuels conservés dans docs/images proviennent du projet d’origine et montrent sa démonstration à Londres. Ils ne représentent pas la carte de Grenoble de cette adaptation.

## Ce que cette adaptation apporte

- Textes de l’application traduits en français.
- Carte hors ligne centrée sur Grenoble et ses environs : Voiron, Crolles, Vif, Vercors et Chartreuse.
- Grands itinéraires cyclables cartographiés dans OpenStreetMap affichés en cyan.
- Cinq profils d’itinéraire : rapide, faible trafic, voies cyclables cartographiées, sans escaliers et balade.
- Recherche et calcul d’itinéraire sans clé API payante, avec les services publics OpenStreetMap Nominatim et BRouter.
- Veille profonde de l’ESP32 prévue en dehors des trajets; l’écran doit rester actif pendant la navigation.

Les profils cyclables dépendent des données OpenStreetMap et de BRouter : ils ne garantissent pas qu’un itinéraire évite toujours les grands axes. Le calcul d’itinéraire et la recherche d’adresses nécessitent une connexion Internet; la carte dessinée par l’écran est stockée localement.

## Matériel

- Écran [Waveshare ESP32-S3-Touch-LCD-1.28](https://www.waveshare.com/esp32-s3-touch-lcd-1.28.htm), avec écran rond GC9A01, flash de 16 Mo, PSRAM de 2 Mo et capteur IMU.
- Batterie LiPo compatible avec le connecteur de la carte.
- Boîtier et support de guidon imprimés en 3D, modèles dans [cad/](cad/).

L’application fournit la position GPS et l’orientation au boîtier par Bluetooth Low Energy. L’écran n’a pas son propre GPS.

## Démarrer l’application Android

1. Installer Flutter et les outils Android (Android Studio ou Android SDK).
2. Dans un terminal, ouvrir le dossier app :

   ~~~sh
   cd app
   flutter pub get
   flutter run
   ~~~

3. Autoriser l’accès à la localisation et au Bluetooth lorsqu’Android le demande.

Aucune clé Google ni fichier .env n’est nécessaire. La recherche d’adresses utilise Nominatim; les itinéraires cyclables sont fournis par BRouter. Ces services publics peuvent parfois être indisponibles.

## Compiler le firmware de l’écran

1. Installer Arduino IDE, le cœur de cartes **esp32** par Espressif et la bibliothèque **TFT_eSPI**.
2. Dans TFT_eSPI, sélectionner la configuration [Setup207_GC9A01.h](firmware/libaries/TFT_eSPI_Setups/Setup207_GC9A01.h) fournie par ce projet.
3. Sélectionner **ESP32S3 Dev Module**, activer la PSRAM et choisir **16 MB** de flash.
4. Utiliser la table de partitions [firmware/src/partitions.csv](firmware/src/partitions.csv). Elle réserve **6 Mo** à l’application et ne permet pas la mise à jour OTA.
5. Compiler [firmware/src/src.ino](firmware/src/src.ino). Vérifier que la taille affichée est inférieure à 6 Mo avant tout flashage.

La compilation actuelle occupe 4 723 984 octets dans l’application. La veille profonde commence après deux minutes sans trajet. Le réveil par toucher n’a pas encore pu être vérifié sur l’écran réel.

## Carte de Grenoble

La carte incluse couvre environ 65 × 65 km autour de Grenoble. Elle est construite à partir d’un extrait BBBike Rhône-Alpes et comprend les routes cyclables cartographiées dans OpenStreetMap. Les fichiers générés sont déjà inclus : maps/map.bin, app/assets/map.bin et firmware/src/map_data.h.

Pour recréer la carte avec un extrait plus récent :

1. Télécharger l’extrait PBF Rhône-Alpes depuis [BBBike](https://download.bbbike.org/osm/).
2. Le placer dans maps/grenoble_region.osm.pbf (ce gros fichier n’est pas inclus dans le dépôt).
3. Installer Node.js 20 ou plus récent.
4. Depuis la racine du dépôt, lancer node maps/build_grenoble_map.mjs.

Le script met à jour les données de carte de l’application et du firmware. Pour voir la carte dans un aperçu, installer pygame avec python -m pip install pygame puis lancer python maps/visualiser.py.

## Organisation

- app/ — application Flutter pour Android et iOS.
- firmware/ — firmware Arduino pour l’ESP32-S3 et moteur d’affichage de la carte.
- maps/ — générateur, format de carte, données déjà générées et aperçu.
- cad/ — fichiers STL du boîtier et du support.
- docs/images/ — visuels hérités du projet d’origine (démonstration à Londres).

## Crédits et licences

Le code de départ vient de [Matthew Pidden — mattpidden/bike-navigation](https://github.com/mattpidden/bike-navigation). Le projet d’origine est distribué sous licence MIT; le fichier [LICENSE](LICENSE) est conservé. La conception du boîtier et du support est créditée à Tom Pidden dans le projet d’origine.

Les données cartographiques dérivées d’OpenStreetMap sont © les contributeurs OpenStreetMap et distribuées selon l’[ODbL](https://www.openstreetmap.org/copyright). L’extrait régional est fourni par [BBBike](https://download.bbbike.org/osm/).

## Contribuer

Les contributions et signalements sont bienvenus. Avant de modifier le rendu de la carte, vérifier si le changement doit aussi être appliqué aux trois vues : firmware, aperçu Python et carte de l’application. Les détails du format binaire sont documentés dans [maps/map_format.py](maps/map_format.py).

## Sécurité et limites

Ce projet de loisir n’est pas un appareil de navigation certifié. Les cartes et itinéraires peuvent être incomplets ou incorrects. Vérifier le trajet et respecter le code de la route; ne pas suivre aveuglément les indications affichées.
