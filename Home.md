# Tâches (septembre 2025)
- [Choix d'un DC-DC chargeur](https://github.com/Exocet-Polytechnique/exo-electrical/wiki/Choix-d'un-DC-DC-chargeur)
- [Circuits de contrôle](https://github.com/Exocet-Polytechnique/exo-electrical/wiki/Circuits-de-contr%C3%B4le)
- [Circuits de sécurité](https://github.com/Exocet-Polytechnique/exo-electrical/wiki/Circuits-de-securit%C3%A9)
- [Dimensionnement d'une résistance de freinage](https://github.com/Exocet-Polytechnique/exo-electrical/wiki/Dimensionnement-d'une-r%C3%A9sistance-de-freinage)

# Pages du schéma générale
Le
[schéma général d'Exocet](https://github.com/Exocet-Polytechnique/exo-electrical/tree/layout-2025)
comporte plusieurs pages décrivant chacune des parties du bateau:

## Overview général (_root_)

Cette page contient des liens vers les sous-pages du schéma, les connexions entres les différentes
parties ainsi qu'une indication que le frame pourrait être connecté au ground (être _earthed_).

## Cockpit

Inclut tout ce qui sera installé dans ou près du cockpit: Raspberry Pi, PCB cockpit, Arduino,
boutons d'urgence.

Les branchements pour l'interface du pilote y sont décrit: le Raspberry Pi sera connecté à un écran
par HDMI. Ce dernier sera connecté au réseau CAN et alimenté par un HAT dédié.

Le Arduino MKR 1500 NB sera utilisé pour envoyer les données de télémétrie à la compétition à toutes
les secondes une fois sur l'eau. Il faut l'éloigner le plus possible des composants de puissance
pour réduire au maximum les interférences.

Le PCB cockpit sera en charge de contrôler tous les autres modules du bateau. Des boutons et des
DELs y seront installés. Les boutons permettront de démarrer ou d'arrêter le bateau de manière
"régulière" et les DELs permettront au pilote de voir l'état du bateau en cas de panne de
l'interface avec le Raspberry Pi.

Finalement, le _dead man's switch_ (DMS) ainsi que le bouton d'arrêt d'urgence (_emergency stop
button_) sont sur cette page, car ils seront installés à proximité du cockpit. Toutefois, les
branchements autours de ces boutons se trouveront dans la page de la boîte de contrôle.

## Boîte de contrôle (_control box_)

Cette page inclurera toutes les connexions de contrôle qui se trouveront dans les boîtiers dédiés
à l'électronique sur le bateau:
- Contrôle de la batterie de télémétrie
- Contrôle de la haute puissance
- Circuits liés au DMS et bouton d'arrêt d'urgence

Le PCB de contrôle de la batterie de télémétrie sera essentiellement entre la batterie 24V utilisée
pour la télémétrie et le reste du système et permettra d'alimenter tous les modules connectés au bus
CAN.

Le PCB de contrôle de la haute puissance sera conçu en parallèle avec le système de contrôle de la
haute puissance décrit dans [la page
dédiée](https://github.com/Exocet-Polytechnique/exo-electrical/wiki/Circuits-de-contr%C3%B4le) de ce
wiki.

Les circuits pour le DMS et le bouton d'arrêt d'urgence sont présentés dans la page [circuits de
sécurité](https://github.com/Exocet-Polytechnique/exo-electrical/wiki/Circuits-de-securit%C3%A9) de
ce wiki.

## Système de puissance (_power system_)

Voir [la page dédiée au système de
puissance](https://github.com/Exocet-Polytechnique/exo-electrical/wiki/Syst%C3%A8me-de-puissance) de
ce wiki.

## Contrôle de la plaque d'hydrogène (_H2 control_)

Cette page indique les connexions entre le PCB de contrôle de l'hydrogène et les composants présents
sur cette dernière (2 manomètres et 2 voir 3 actuateurs de valve).
