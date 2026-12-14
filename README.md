# Bike Navigation — France

Adaptation française du projet libre [Bike Navigation de Matthew Pidden](https://github.com/mattpidden/bike-navigation). Le projet associe une application Android de navigation à vélo et un petit écran fixé au guidon.

> **Projet en test.** L’application Android a été lancée et des destinations ont été essayées. L’écran Waveshare et son réveil tactile n’ont pas encore été vérifiés sur le matériel.

## Ce que contient cette branche

- L’application Flutter et le firmware ESP32 du projet.
- La carte hors ligne de Grenoble et des environs, utilisée actuellement par l’application et le firmware.
- Un fichier séparé avec les aménagements cyclables cartographiés en France métropolitaine : `maps/france_cycleways_2026-12-01.geojson.gz`.

**La carte nationale est fournie comme donnée complémentaire. Elle n’est pas encore affichée dans l’application et ne remplace pas la carte de Grenoble.** Elle recense des aménagements cyclables issus d’OpenStreetMap; ce n’est pas une carte complète de toutes les routes de France.

## Application Android

L’application est écrite avec Flutter. Elle permet de rechercher une destination et de calculer des itinéraires à vélo avec différents profils. La recherche d’adresse et le calcul d’itinéraire nécessitent une connexion Internet; aucune clé Google payante n’est requise.

Pour lancer l’application :

1. Installer Flutter et Android Studio ou les outils Android.
2. Ouvrir un terminal dans le dossier `app`.
3. Exécuter `flutter pub get`, puis `flutter run`.
4. Autoriser la localisation et le Bluetooth sur le téléphone.

## Écran du vélo

Le matériel visé est le [Waveshare ESP32-S3-Touch-LCD-1.28](https://www.waveshare.com/esp32-s3-touch-lcd-1.28.htm). Le téléphone lui transmet la position et l’orientation par Bluetooth Low Energy; l’écran n’a pas son propre GPS.

Le firmware se trouve dans `firmware/src/src.ino`. Pour le compiler, installer Arduino IDE, le cœur ESP32 d’Espressif et la bibliothèque TFT_eSPI. Configurer la carte en ESP32-S3 avec 16 Mo de flash et sélectionner le fichier `firmware/src/partitions.csv`, qui réserve 6 Mo à l’application. La taille compilée précédemment était de 4 723 984 octets. Vérifier la taille affichée avant tout flashage. Le firmware et la veille tactile restent à confirmer sur la carte réelle.

## Cartes

### Grenoble

`maps/map.bin` est la carte hors ligne locale, couvrant environ 65 × 65 km autour de Grenoble. Les données utilisées par l’application et le firmware sont également dans `app/assets/map.bin` et `firmware/src/map_data.h`.

Le script `maps/build_grenoble_map.mjs` permet de la recréer à partir d’un extrait PBF Rhône-Alpes de [BBBike](https://download.bbbike.org/osm/). L’extrait PBF n’est pas inclus dans le dépôt.

### France métropolitaine

`maps/france_cycleways_2026-12-01.geojson.gz` est l’export national des aménagements cyclables issus d’OpenStreetMap, publié par Geovelo sur [transport.data.gouv.fr](https://transport.data.gouv.fr/datasets/amenagements-cyclables-france-metropolitaine/). Il est compressé pour faciliter son stockage et son envoi sur GitHub. Pour l’ouvrir dans un logiciel cartographique, décompresser le fichier puis importer le GeoJSON. Le fichier fait environ 41 Mo compressé.

Cette base est indépendante du format de carte `map.bin` utilisé par l’écran du vélo.

## Organisation des dossiers

- `app/` — application Flutter pour Android et iOS.
- `firmware/` — logiciel de l’écran ESP32.
- `maps/` — outils et données des cartes de Grenoble et de France.
- `cad/` — modèles 3D du boîtier et du support.
- `docs/images/` — images du projet d’origine.

## Sources et licences

Le code est adapté du projet [mattpidden/bike-navigation](https://github.com/mattpidden/bike-navigation), distribué sous licence MIT; voir `LICENSE` et `NOTICE.md`.

Les données cartographiques proviennent d’OpenStreetMap et sont soumises à l’[ODbL](https://www.openstreetmap.org/copyright). L’export national est publié par Geovelo; conserver l’attribution OpenStreetMap lors de toute réutilisation.

## Sécurité

Ce projet de loisir n’est pas un appareil de navigation certifié. Les cartes et itinéraires peuvent être incomplets ou incorrects. Vérifier le trajet et respecter le code de la route.
