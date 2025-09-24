Afin de protéger notre système de puissance de toute énergie générée par le moteur lorsqu'il est
tourné par une force externe, nous devront envoyer cette énergie produite dans une résistance. Cette
résistance, appelée "résistance de freinage" est spéciale, car elle doit pouvoir dissiper beaucoup
plus de puissance qu'une résistance classique. Par exemple, les résistances fréquemment utilisées
pour des prototypes d'électronique sont souvent 1/4 W ou 1/2 W. Ici nous tournerons probablement
autour de 500+ W.

Lorsque le moteur se met à générer de l'énergie électrique, cette dernière s'accumule sous forme de
tension à l'intérieur du moteur si elle n'a nulle part ou s'en aller. Ainsi, la tension au borne de
l'entrée du moteur (qui devient maintenant une sortie) pourrait se trouver à augmenter, ce qui
pourrait endommager les autres composants du système ou le moteur lui-même. Ainsi, il faut s'assurer
de pouvoir dissiper cette énergie à une vitsse suffisante (c'est-à-dire un courant suiffisant) pour
éviter une trop grande augmentation de la tension aux bornes du moteur.

# Cahier des charges
- Nous aurons besoin d'une résistance de freinage pour dissiper toute énergie produite par le
  moteur afin de ne pas abîmer le reste du système
- Préparer pour le pire sénario (ex. si on se fait remorquer sans relever le moteur de l'eau)
- Respecter en tout temps la datasheet du moteur (i.e. tension maximale à l'entrée) et les
  caractéristiques nominales de la résistance
- Estimer la quantité d'énergie (chaleur) produite par la résistance et si un système de
  refroidissement actif est nécessaire. La résistance devrait être située à l'extérieur d'un boîtier
  pour facilier son refroidissement.

# Tâches
1. Déterminer / estimer la puissance maximale que pourra produire le moteur en courant de retour
2. Trouver la tension maximale $V_{max} que peut supporter le moteur à son entrée. ATTENTION: on ne
   pourra jamais dépasser cette tension, même lorsque le moteur renvoit de l'énergie dans le
   système
3. Calculer le courant minimal $I_{min}$ basé sur les deux valeurs précédentes
4. Trouver une résistance de $V_{max} / I_{min}\,[\Omega]$ et pouvant supporter la puissance
   déterminée en 1.
