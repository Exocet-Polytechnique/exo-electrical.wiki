# Concepts utiles

Ci-dessous une liste de concepts pertinents pour la compréhension du système de puissance.

## Précharge

Certains _loads_ tels que le moteur ou le DC-DC peuvent comporter une impédance d'entrée capacitive. Cela a pour effet d'avoir un grand _inrush_ de courant, car le condensateur n'est pas initialement chargé.

Un système de précharge typique ressemble à ceci, où les boutons poussoirs sont en réalité des interrupteurs électroniques (MOSFETs, relais, contacteurs ou autres):

<img alt="precharge circuit" src="https://github.com/user-attachments/assets/0810086f-d722-454f-aeee-6c88f525f988" />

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

Un convertisseur DC-DC est un composant qui, comme son nom l'indique permet de faire la conversion d'un tension continue à une autre. Il en existe plusieurs types avec différentes fonctionalités et usages, par exemple:
- Régulateur 5V à 3.3V: pour alimenter des microcontrôleurs avec la tension la plus stable possible
- Convertisseur Buck 24V à 12V: permet de faire passer plus de puissance et ne peux que faire baisser la tension; utile pour alimenter certains capteurs ou de plus petits moteurs
- _Charge controller_: ces derniers sont pratiquement obligatoires pour charger des batteries auxiliaires à partir de panneaux solaire ou, dans notre cas, de piles à combustible. Pour le système de puissance, c'est ce genre de convertisseur qui nous intéresse.

Afin d'optimiser la charge de batteries Lithium-ions (ou autres chimies) et de s'assurer de ne pas les endommager, on doit suivre des courbes de recharges contrôllées avec une étape à courant constant et une autre à tension constante. Il existe plusieurs blogs sur internet décrivant en plus de détails le procédé. L'important est qu'on ne peut pas simplement brancher la batterie à n'importe quelle source d'énergie électrique.

Les _charges controllers_ permettent donc d'utiliser un générateur dont la sortie n'est pas régulées (i.e. la tension n'est pas forcément constante en fonction du courant ou de la puissance) afin de charger des batteries au Lithium. Ils possèdes les capteurs nécessaires pour déterminer quand enclencher les différentes étapes de recharge et pour s'assurer de respecter les limites de la batterie. L'un des principaux sous-composants de ces dernier et leur DC-DC interne permettant de faire la conversion de la tension (variable) du générateur vers la tension de charge de la batterie.

## Diamètre de câble (_wire gauge_)

Pour de très gros courant, la résistance des câbles utilisés peut devenir non-négligeable. Ainsi, il faut s'assurer que leur diamètre soit suffisamment large pour éviter des pertes (sous formes de chaleur) dans ces derniers. Sinon, on risque de brûler leur gaine, ce qui peut être très dangereux si le câble devient ensuite exposé. Afin de déterminer le bon diamètre de câble à utiliser, on se réfère habituellement à un tableau tel que [celui-ci](https://blazeoffroad.com/cdn/shop/articles/DC_wire_selection_chartlg.jpg).

Les considérations importantes sont:
- Le courant nominal qui traversera le câble: il s'agit du principal facteur. Plus il sera élevé, plus il faut augmenter le diamètre du câble;
- La longueur prévue du câble: plus le câble est long, plus sa résistance sera élevée. Il faut alors augmenter le diamètre pour compenser ces effets;
- Le métal utilisé pour le câble: certains matériaux on une conductivité plus ou moins bonne. Il faut faire attention, car ce ne sont pas tous les tableau qui mentionnent pour quel type de métal ils sont calibrés;
- La chute de tension maximale que peut produire le câble: comme le câlbe se comporte comme une résistance, il y aura une certaine baisse de tension donnée par la loi d'Ohm (V = RI). Plus le diamètre est petit, plus cette chute de tension sera élevée.

En Amérique du Nord, le diamètre du câble est caractérisé par l'échelle AWG. En Europe et ailleurs dans le monde, le diamètre est plutôt mesuré en mm2. Il existe des calculatrices en ligne pour faire la conversion lors de l'achat de câbles au besoin.

# Description du système

Voici le schéma de puissance en date du 24 septembre 2025. Chaque composant est décrit plus bas.
<img alt="power system (electrical layout)" src="https://github.com/user-attachments/assets/aceafee4-e665-4eb1-a794-eddae3e017eb" />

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
