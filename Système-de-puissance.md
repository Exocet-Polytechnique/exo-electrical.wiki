# Concepts utiles

Ci-dessous une liste de concepts pertinents pour la compréhension du système de puissance.

## Précharge

Certains _loads_ tels que le moteur ou le DC-DC peuvent comporter une impédance d'entrée capacitive. Cela a pour effet d'avoir un grand _inrush_ de courant, car le condensateur n'est pas initialement chargé.

Un système de précharge typique ressemble à ceci, où les boutons poussoirs sont en réalité des interrupteurs électroniques (MOSFETs, relais, contacteurs ou autres):

<img width="1037" height="571" alt="image" src="https://github.com/user-attachments/assets/0810086f-d722-454f-aeee-6c88f525f988" />

Le processus de précharge est le suivant:
1. Fermer l'interrupteur SW3 et vérifier qu'il n'y a pas de courant. Cela permet de valider que les interrupteurs SW1 et SW2 sont bien ouverts. Cette étape n'est pas forcément nécessaire si on utilise des transistors, car il n'y a pas de risque de soudure des contacts dans ce cas, contrairement aux contacteurs ou relais.
2. Fermer l'interrupteur SW1 pour permettre aux condensateurs du load de se charger à travers la résistance R. Cela forme un circuit RC dont on peut calculer la constante de temps pour avoir une idée de la durée nécessaire pour charger le _load_ à un certain pourcentage.
3. Fermer l'interrupteur SW2 pour permettre à la charge de recevoir une plus grande puissance une fois ses condensateurs chargés.

Ainsi, lors de la conception d'un tel système, il faut prendre en compte:
- La capacité équivalente de la charge (parfois dans la datasheet, sinon elle doit être mesurée)
- La durée de la précharge et le courant maximal qu'on peut atteindre. On pourra alors choisir la valeur de la résistance afin de minimiser la durée, tout en s'assurant de limiter suffisamment le courant
- Le type d'interrupteur utilisé: transistors, relais, etc.

Idéalement, il faut aussi avoir des capteurs de courant afin de détecter des problèmes (ex. soudure d'un condacteur) et de déterminer quand l'interrupteur SW2 peut être fermé (plus précis que si on se base uniquement sur la durée). À noter que rien n'empêche une charge d'être résistive et capacitive, ce qui implique que le courant n'atteindra pas forcément 0 à la fin de la charge.

## Convertisseur DC-DC / charge controller

## Diamètre de câble (_wire gauge_)

# Description du système

Voici le schéma de puissance en date du 24 septembre 2025. Chaque composant est décrit plus bas.
<img alt="image" src="https://github.com/user-attachments/assets/be7010ea-4e7a-4cd5-a187-1ff134247089" />

### Pile à combustible (_fuel cell_)
### Batterie auxiliaire (48V)
### DC-DC chargeur
### Moteur
### Résistance de freinage
### _Switches_
### Fusibles
### Résistances de type _shunt_

# Règles de la compétition
_À venir..._

> **Note**: voir section 5.7 pour les boutons d'arrêt d'urgence, tel que décrit dans le requis pour
> ce projet.

# Questions à répondre par la compétition (sept. 2025)
- À quel ground est-ce que le frame doit être connecté? Le shield des câbles de puissance, le
  ground du moteur (non recommandé par le manufacturier) ou le ground de la télémétrie?
- Est-ce que le bouton d'arrêt d'urgence doit couper la batterie de télémétrie, même si cela
  empêche la lecture de données des manomètres et capteurs de température?
- Qu'est ce que le _ESC_ et que représentent les connexions du requis `ENERGY_REQ_181`?
