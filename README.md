# Projet Smart Home IoT - HomeSmart

## Contexte du projet
Ce projet consiste à concevoir et simuler une maison intelligente avec Cisco Packet Tracer dans le cadre du module Internet of Things (IoT). L’objectif est de créer une maquette de maison connectée capable de superviser et de contrôler automatiquement plusieurs équipements domestiques à partir d’un serveur IoT.

Le fichier principal du projet est :
- HomeSmart.pkt

## Idée générale
La maison intelligente permet d’automatiser les tâches domestiques et d’améliorer la sécurité, le confort et l’efficacité énergétique. Le système intègre des capteurs et des actionneurs qui communiquent entre eux et avec une interface de supervision accessible depuis un PC ou un smartphone.

## Objectifs du projet
1. Concevoir une infrastructure IoT domestique complète.
2. Relier les objets connectés à un serveur central de supervision.
3. Mettre en place des règles d’automatisation réalistes.
4. Tester la réactivité du système en mode simulation.
5. Produire un rapport technique détaillé sur la conception et les résultats.

## Fonctionnalités prévues
### 1. Gestion intelligente de l’éclairage
- La lampe connectée s’allume automatiquement :
  - lorsque la luminosité est faible,
  - ou lorsqu’un mouvement est détecté.
- Elle s’éteint lorsque le mouvement disparaît ou que la luminosité augmente.

### 2. Régulation thermique
- Le ventilateur ou le climatiseur s’active si la température dépasse un seuil défini.
- Il se désactive lorsque la température redevient normale.

### 3. Sécurité et contrôle d’accès
- La porte connectée peut être ouverte ou fermée manuellement.
- Elle peut être verrouillée automatiquement la nuit.
- Un capteur de mouvement à l’entrée déclenche une alarme si une intrusion est détectée en l’absence du propriétaire.

### 4. Détection d’incendie
- Un capteur de fumée surveille la qualité de l’air.
- En cas de fumée détectée :
  - l’alarme se déclenche,
  - les lumières clignotent,
  - une notification s’affiche sur l’interface utilisateur.

### 5. Gestion de l’eau / jardin
- L’arrosage automatique s’active si l’humidité du sol est faible et si la température est élevée.
- Il s’arrête lorsque l’humidité est restaurée.

### 6. Supervision et commande à distance
- Une interface de supervision permet de :
  - visualiser l’état des capteurs et équipements,
  - commander certains appareils à distance,
  - afficher les alertes et notifications.

## Architecture logique proposée
Le système peut être organisé comme suit :
- Capteurs : mouvement, température, luminosité, fumée, humidité.
- Actionneurs : lampe, ventilateur, porte, alarme, arrosage.
- Serveur IoT : centralisation des données et gestion des règles.
- Interface utilisateur : PC ou smartphone pour la supervision et la commande.

## Prérequis
Pour ouvrir et exploiter le projet, il est recommandé d’utiliser :
- Cisco Packet Tracer
- Une machine compatible avec la version utilisée du logiciel
- Une bonne compréhension des notions de base sur les réseaux et l’Internet des Objets

## Utilisation
1. Ouvrir le fichier HomeSmart.pkt avec Cisco Packet Tracer.
2. Lancer la simulation.
3. Vérifier le fonctionnement des capteurs et des actionneurs.
4. Tester les règles d’automatisation et les alertes.
5. Documenter les résultats obtenus pour le rapport final.

## Idées d’extension
Pour enrichir le projet, vous pouvez ajouter :
- un compteur d’énergie,
- un thermostat intelligent,
- un capteur de CO₂,
- un tableau de bord plus complet avec plusieurs pièces,
- plusieurs passerelles domestiques pour simuler une maison à plusieurs étages.

## Résumé
Ce projet permet de mettre en pratique les concepts de l’IoT à travers une simulation réaliste d’une maison connectée. Il combine automatisation, sécurité, supervision et interaction à distance, ce qui en fait un excellent support pour un travail académique et technique.
