Afin de pouvoir recharger notre batterie au lithium de 48V avec nos piles à combustible dont la
tension n'est pas régulée, il faut ajouter un DC-DC chargeur entre les deux.

La recharge de batteries Lithium Ion [est assez complexe et nécessite différentes phases à courant,
puis tension continus](https://walkermetalsmith.com/how-to-charge-lithium-ion-batteries/). C'est
possiblement une mauvaise connaissance de tout le processus qui a mené à la perte d'une batterie
lors d'une des premières expériences en compétition d'Exocet. Ainsi, il faut s'assurer que le
convertisseur DC-DC soit en mesure de bien gérer les différentes phases afin que la recharge se
déroule dans des conditions contrôllées.

Ensuite, la sortie de nos piles à combustible n'est pas régulée. Sa sortie sera à 72V en circuit
ouvert (OCV - _Open Circuit Voltage_), mais descendra jusqu'à environ 50V à puissance maximale. Il
faut limiter les variations dans la puissance demandée à cette dernière, d'où la nécessité d'une
batterie auxiliaire et donc du DC-DC.

Un DC-DC est un appareil permettant de convertir une tension DC en entrée en une autre tension DC en
sortie. Il en existe plusieurs types (boost, buck, buck-boost) permettant de faire monter ou baisser
la tension, ou les deux. Certains sont aussi conçus pour recharger des batteries Lithium Ion en
intégrant des circuits permettant de contrôler le courant ou la tension lors des différentes phases
de recharge. Une vielle page du wiki contient une introduction au fonctionnement des convertisseurs
DC-DC, mais demeure très incomplète. La voici pour référence:
https://github.com/Exocet-Polytechnique/exo-electrical/wiki/Fonctionnement-d'un-convertisseur-DC%E2%80%90DC
.

# Cahier des charges (charactéristiques requises pour le DC-DC)

- Tension d'entrée: jusqu'à 72V
- Courant max: environ 55A, voir
  [la datasheet des piles à combustible](https://polymtlca0.sharepoint.com/:b:/r/sites/Exocet/Shared%20Documents/General/2-%20Documents%20Actifs%20(2024-2025)/1-%20Embarqu%C3%A9%20+%20%C3%89lectrique/Datasheets/Electric%20System%20Components/Hydrogen%20Fuel%20Cell%20-%20Protium-2500/Protium%202500%20user%20guide.pdf?csf=1&web=1&e=29BXV2)
  (2.2 V-I curve) à puissance max recommandée (2.5kW)
- Tension de sortie: doit pouvoir charger une batterie de 48V (donc souvent autour de 52V à 58V)
- Doit être conçu pour charger une batterie Lithium Ion (les phases de rechargent devraient être
  mentionnées dans le manuel)
- Voir
  [la datasheet de la batterie](https://polymtlca0.sharepoint.com/:b:/r/sites/Exocet/Shared%20Documents/General/2-%20Documents%20Actifs%20(2024-2025)/1-%20Embarqu%C3%A9%20+%20%C3%89lectrique/Datasheets/Electric%20System%20Components/Batterie%20Ionic%2048V/User%20Manual.pdf?csf=1&web=1&e=22F6F6)
  pour plus d'information sur cette dernière
- Idéalement, permet une connectivité externe non propriétaire (ex. UART) afin qu'on puisse
  communiquer avec depuis nos prorpres PCB (confirmer avec l'équipe d'embarqué au besoin)
- Idéalement, doit supporter d'être mis en parallèle avec d'autres DC-DC chargeurs (afin qu'on
  puisse ajouter une deuxième pile à combustible ou des panneaux solaires)

Nous avons trouvé un modèle qui pourrait convenir à nos besoins: le [SmartSolar MPPT
150/70](https://www.victronenergy.com/solar-charge-controllers/smartsolar-250-85-250-100) de Victron
Energy, une compagnie des Pays-bas. Toutefois, il y a aussi une compagnie qui serait potentiellement
intéressée à nous fournir une pièce similaire gratuitement. Il s'agit donc de voir s'ils ont un
modèle correspondant à nos besoins. Contactez Charles-Éric pour plus d'information sur le sujet.

# Tâches
1. Contacter Victron Energy pour savoir s'ils seraient intéressés à nous commanditer deux DC-DCs
2. Chercher sur le site de l'autre compagnie. Ils nous ont aussi offert de les rencontrer en
   visioconférence au besoin (leur nom est sur Discord et vous pouvez contacter Charles-Éric pour
   plus d'informations)
