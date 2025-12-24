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

Les MOSFETs permettent sont utilsés comme interrupteurs à quatre endoits dans le circuit:
- `BOP_CTRL`: pour contrôler le _balance of plant_ des piles à combustibles (voir section sur les piles à combustibles plus bas);
- `FC_CTRL`: pour isoler le _charge controller_ de la pile à combustible. Dans certains cas d'urgence, il faut isoler toutes les sources d'énergie;
- `MOTOR_CTRL`: pour contrôler l'alimentation du moteur. Dans certains scénarios d'urgence (ex. si le pilote tombe à l'eau), il faut isoler le moteur. De plus, si le bateau se fait remorquer, il faut aussi l'isoler du reste du système afin qu'il ne renvoie pas de courant dans des composants qui ne supportent pas de courant de retour. Cet interrupteur comporte deux MOSFETs;
- `BRAKE_CTRL`: lorsque le bateau se fait remorquer (généralement en cas de problème), il faut que l'énergie produite par le moteur puisse être dissipée. Autrement, le moteur pourrait s'endommager par surtension. Cet interrupteur doit être fermé par défaut (quand il n'est pas alimenté). Voir la page [Dimensionnement d'une résistance de freinage](https://github.com/Exocet-Polytechnique/exo-electrical/wiki/Dimensionnement-d'une-r%C3%A9sistance-de-freinage)

Afin de limiter la puissance dissipée dans chacun des MOSFETs, certains seront dupliqués en parallèle afin de répartir le courant.

Pour plus d'informations, consulter la page [Circuits de contrôle](https://github.com/Exocet-Polytechnique/exo-electrical/wiki/Circuits-de-contr%C3%B4le).

## Pile à combustible
> **Note**: au moment d'écrire cette page, on attend encore les résultats des tests pour savoir si une pile à combustible sera suffisante pour notre système. La topologie (2 en série, 2 en parallèle avec 2 DC-DC, etc.) pourrait être portée à changer. Le schéma actuel présente le circuit dans le cas où une seule pile à combustible suffirait.

La pile à combustible est l'élément principal d'un bateau à l'hydrogène, permettant de faire la conversion d'énergie chimique (contenue dans les molécules d'hydrogène) en énergie électrique. Le modèle utilsé par Exocet est conçu pour produire jusqu'à 2.5 kW d'énerige électrique. Sa tension de sortie n'est par contre pas régulée: elle peut varier de 72V (sans charge) à environ 52V (à puissance maximale).

Notre modèle comporte aussi une entrée pour l'alimentation du _balance of plant_ (BOP). Ce système est ce qui permet d'assurer le bon fonctionnement de la pile à combustible. Sans lui, la pile s'éteint tranquillement et le manufacturier nous a donc recommander de contrôller manuellement l'alimentation du BOP afin de pouvoir éteindre la pile à combustible lorsque nécessaire. Pour démarrer la pile à combustible, il faut aussi que le BOP soit alimenté pour une certaine durée.

Finalement, la connexion UART permet de recevoir certaines données de la pile à combustible: tension, courant, pression, température, etc. UART est un protocole de communication qui peut être lu par un microcontrôleur tels que les STM32 qu'on utilise.

## Fusibles

Les fusibles permettent de protéger le circuit en cas de surintensité. Cela peut se produire, par exemple, lors d'un court circuit. Les fusibles sont à usage unique et brûlent (à la place des composants) si le courant qui les traverse est trop élevé. Il faut faire attention lorsqu'on utilise des fusibles, car certains modèles de contrefaçon peuvent prendre trop de temps à brûler et ne protégerons donc pas le circuit.

Il y a deux fusibles dans le schéma actuel:
- `F3`: fusible en sortie de la pile à combustible: on ne devrait jamais dépasser 70A ici
- `F1`: fusible en série avec le moteur: ce dernier venait avec notre moteur et sa valeur a été choisie par le manufacturier (autour de 300A, le courant _peak_ du moteur est autour de 250A).

## Isolation des composants et du châssis

Cette partie du circuit reste à déterminer. Il nous faudra par contre:
- Un moyen de contrôler des MOSFETs (ou gate drivers) à l'aide d'optocoupler ou similaire;
- Un moyen de valider l'isolation entre certains câbles et le châssis

La compétition nous demande à ce que le châssis soit "Earthed" lorsqu'on travaille avec de l'hydrogène. Toutefois, tous les câbles pouvant atteindre 60V doivent être isolés du frame selon les normes (d'après l'IVI). L'IVI expliquait aussi que, généralement, les systèmes de haute puissance sont isolés. Il faudra donc convenir de la solution qui sera employer et en discuter avec les organisateurs (écrit en décembre 2025).

## _Charge Controller_

Le principe et l'utilitée de ce composant ont été discutés dans la section [Concepts utiles](https://github.com/Exocet-Polytechnique/exo-electrical/wiki/Syst%C3%A8me-de-puissance#concepts-utiles) ci-haut.

Le contrôleur de charge n'a pas encore été acheté ni choisi (en décembre 2025), mais comportera 3 entrées/sorties en puissance:
- Vin: cette entrée est connectée aux piles à combustible qui serviront donc à recharger la batterie et/ou alimenter la charge (LOAD)
- _LOAD_: cette sortie est connectée au moteur et à toutes les autres parties du bateau nécessitant une alimentation à 48V: système de refroidissement, BOP et moteur.
- _BAT_: il s'agit d'une entrée/sortie qui sera connectée à la batterie. De cette manière, elle pourra être chargée quand la charge demande moins de puissance et servira à l'alimenter lorsque la charge demande plus de puissance (ex. accélération du moteur, etc.)

De plus, on s'attend à ce que le _charge controller_ possède:
- Une protection contre les courants de retour (diode ou autre) par prévention;
- Des capteurs pour mesurer la batterie: courant, tension, charge;
- Des protections contre les surtensions/surintensités;
- Une connexion pour la télémétrie (UART ou autre) afin de récupérer les mesures de la batterie.

## Batterie auxiliaire

Dans un bateau comme dans une voiture, la courbe d'accélération n'est généralement pas constante (à cause des vagues, des changements direction, de vitesse, etc.). Ainsi, la demande en puissance du moteur peut varier relativement rapidement au fil du temps. Par contre, la pile à combustible ne peut pas aisément suivre ces variations et pourrait même être endommagée si elle doit constamment "rattraper" la demande en puissance du moteur.

Pour résoudre ce problème, les systèmes à pile à combustible possèdent généralement une batterie auxiliaire de plus faible capacité, mais permettant une puissance instantanée plus élevée. Ainsi, lors des phases de décélération, la pile à combustible peut charger la batterie, tandis que lors d'une accélération où la demande du moteur pourrait augmenter, la batterie pourra compenser pour la différence. Cela permet de réduire les variations perçues par la pile à combustible et donc la garder en bon état.

La batterie choisie par Exocet permet de sortir suffisament de courant pour alimenter le moteur, même lors des _peak_ pouvant aller jusqu'à 250A. Il s'agit d'une batterie de 48V, ce qui est la tension d'entrée du moteur. Elle a été testée à la fin de l'été 2025 et a permi de naviguer pendant 45 minutes à 1h sur une seule charge. Cela représente le quart de la course d'endurance de la compétition et la pile à combustible permettra ainsi de produire l'énergie nécessaire afin de naviguer durant les quatres heures.

## Interrupteur manuel `SW1`

Cet interrupteur est venu avec le moteur et permet de manuellement couper l'alimentation du moteur au besoin. Il n'est toutefois pas recommandé de l'utiliser, car il est préférable que l'alimentation soit coupée automatiquement par les systèmes embarqués.

## Résistance de freinage

Cette résistance permet de dissiper tout courant de retour du moteur. Lorsque le bateau se fait remorquer, l'hélice du moteur peut se mettre à tourner si ce dernier est encore dans l'eau. À ce moment, il se transforme alors en génératrice et peut renvoyer de l'énergie dans le reste du système. Par contre, les autres composants ne sont pas conçus pour supporter un tel retour de courant et pourraient même s'endommager si cela se produit.

Pour l'instant, nous avons déterminé qu'il serait plus simple de dissiper toute énergie de retour dans une résistance conçu pour cela. Nous pensons aussi que l'énergie qui pourrait être récupérée par un système plus complexe est très faible et il est donc raisonnable de se limiter à un tel circuit qui dissipe l'énergie sous forme de chaleur.

Pour plus de détails, voir la page du wiki sur le projet de [Dimensionnement d'une résistance de freinage](https://github.com/Exocet-Polytechnique/exo-electrical/wiki/Dimensionnement-d'une-r%C3%A9sistance-de-freinage).

## Moteur

Le moteur utilisé par Exocet est un moteur de 5kW avec une alimentation en courant continu à 48V. Il possède un contrôleur à l'intérieur qui fera ensuite la conversion en triphasé. Le pic de courant que le contrôleur peut atteindre est de 250A lors, par exemple, d'une accélération soudaine.

Ce dernier est venu avec un levier de vitesse qui s'y branche directement et donc nous n'avons **pas** à faire varier la tension d'entrée pour ajuster la vitesse.

# Règles de la compétition
_À venir..._

> **Note**: demander à un chef sur Discord pour avoir accès aux règles de 2026 (en attendant d'avoir un Drive fonctionnel).
