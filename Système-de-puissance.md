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

Voici le schéma de puissance en date du 2 décembre 2025. Chaque composant est décrit plus bas.
<img alt="power system (electrical layout)" src="https://github.com/user-attachments/assets/aceafee4-e665-4eb1-a794-eddae3e017eb" />
> **Note**: les _labels_ suffixées avec `_G`, `_S` et `_UART` sont les connexions vers le PCB de contrôle du système de haute puissance. Ce PCB n'est pas représenté sur l'image.

Le schéma complet est disponible ici:
- [version KiCad](https://github.com/Exocet-Polytechnique/exo-electrical/tree/layout-2025)
- [version pdf](https://discord.com/channels/558422186734387209/560539634153553940/1445569977330434259)

## MOSFETs (_switches_ électroniques)

Les MOSFETs permettent de contrôller certains interrupteurs placés à travers le circuit. Il y en a quatre au total avec des circuits légèrements différents:
- `BOP_CTRL`: pour contrôler le _balance of plant_ des piles à combustibles (voir section sur les piles à combustibles plus bas);
- `FC_CTRL`: pour isoler le _charge controller_ de la pile à combustible. Dans certains cas d'urgence, il faut isoler toutes les sources d'énergie;
- `MOTOR_CTRL`: pour contrôler l'alimentation du moteur. Dans certains scénarios d'urgence (ex. si le pilote tombe à l'eau), il faut isoler le moteur. De plus, si le bateau se fait remorquer, il faut aussi l'isoler du reste du système afin qu'il ne renvoie pas de courant dans des composants qui ne supportent pas de courant de retour. Cet interrupteur comporte deux MOSFETs;
- `BRAKE_CTRL`: lorsque le bateau se fait remorquer (généralement en cas de problème), il faut que l'énergie produite par le moteur puisse être dissipée. Autrement, le moteur pourrait s'endommager par surtension. Cet interrupteur doit être fermé par défaut (quand il n'est pas alimenté). Voir la page [Dimensionnement d'une résistance de freinage](https://github.com/Exocet-Polytechnique/exo-electrical/wiki/Dimensionnement-d'une-r%C3%A9sistance-de-freinage)

Pour plus d'informations, consulter la page [Circuits de contrôle](https://github.com/Exocet-Polytechnique/exo-electrical/wiki/Circuits-de-contr%C3%B4le).

## Pile à combustible
> **Note**: au moment d'écrire cette page, on attend encore les résultats des tests pour savoir si une pile à combustible sera suffisante pour notre système. La topologie (2 en série, 2 en parallèle avec 2 DC-DC, etc.) pourrait être portée à changer. Le schéma actuel présente le circuit dans le cas où une seule pile à combustible suffirait.

La pile à combustible est l'élément principal d'un bateau à l'hydrogène, permettant de faire la conversion d'énergie chimique (contenue dans les molécules d'hydrogène) en énergie électrique. Le modèle utilsé par Exocet est conçu pour produire jusqu'à 2.5 kW d'énerige électrique. Sa tension de sortie n'est par contre pas régulée. En effet, elle peut varier de 72V (sans charge) à environ 52V (à puissance maximale).

# Règles de la compétition
_À venir..._

> **Note**: demander à un chef sur Discord pour avoir accès aux règles de 2026 (en attendant d'avoir un Drive fonctionnel).
