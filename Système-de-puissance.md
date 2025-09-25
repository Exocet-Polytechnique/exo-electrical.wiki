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
