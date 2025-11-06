Il y a plusieurs _switches_ sur le schéma dont les circuits sont encore à déterminer. Toutefois,
nous avons opté de les réaliser à l'aide de MOSFETs de puissance.

Les 4 switches (`NO Switch` ou `NC Switch`; symbole avec un point d'interrogation) du circuit
suivant sont à réaliser:
<img alt="image" src="https://github.com/user-attachments/assets/be7010ea-4e7a-4cd5-a187-1ff134247089" />

> **Note**: `NO` = _Normally Open_ (ne laisse pas passer le courant lorsque éteint), `NC` =
> _Normally Closed_ (laisse passer le courant par défaut).

La difficulté d'utiliser des MOSFETs (et des transistors en général) en temps que _switch_ est que
le signal de contrôle (branché sur la grille) est relatif à la source, où passe le courant
contrôllé. De plus, les MOSFETs comportent aussi une diode parasite et donc permettent de couper le
courant uniquement dans une seule direction. Uniquement la _switch_ entre la batterie et le moteur
nécessitera de prévenir le courant dans les deux sens lorsqu'ouverte. Il serait aussi possible de
simplement ajouter une diode pour prévenir le courant de retour, tout dépendant des pertes pour
chacune des solutions.

Toutes les _switches_ à concevoir sont _high-side_, c'est à dire qu'elles contrôlent le courant
sur la branche positive du circuit. Ce type de circuit serait plus facile à réaliser avec des
MOSFETs de type P. Or, ces derniers sont moins performants que le MOSFETs de type N et pourraient
entraîner plus de pertes. Pour résoudre ce problème et utiliser des MOSFETs de type N, nous devrons
utiliser les _gate drive_, des circuits permettant justement de contrôler des MOSFETs de type N en
_high side_.

> **Note**: ce projet nécessite un grand intrérêt pour l'électronique et sera fortement lié à des
> tâches en embarqué pour le PCB de contrôle de la haute puissance. Ainsi, ce projet est davantage
> recommandé et sera donnéen en priorité aux personnes faisant également partie de l'équipe
> embarqué.

# Cahier des charges
Il faut concevoir les 4 circuits de _switch_ encore inconnus sur le schéma de puissance:

## _switch_ BOP (_Balance of plant_)
- 48V (tension de la batterie)
- 300W nominal pour alimenter la fuel cell (me demander pour la datasheet au besoin)

## _switch_ d'isolation de la pile à combustible
- 72V (tension de Thévenin de la pile à combustible)
- 70A (environ 40% au-dessus du maximum)

## _switch_ pour résistance de freinage
Il s'agit de la seule _switch_ NC (_normally closed_)
- Tension et courant à déterminer par les calculs [de dimensionnement de la résistance de
  freinage](https://github.com/Exocet-Polytechnique/exo-electrical/wiki/Dimensionnement-d'une-r%C3%A9sistance-de-freinage)

Le projet de dimensionnement étant en cours, se référer à l'issue en lien avec ce projet pour les dernières mises à jour: https://github.com/Exocet-Polytechnique/exo-electrical/issues/10.

Voici les requis en date du 2025-11-05:
- Source de 3kW (le moteur)
- Résistance de charge de $1.5 \Omega$
- Attention: à cette échelle, la résistivité des câbles ainsi que du MOSFET (donc en série avec la résistance) peuvent avoir un léger impact non-négligeable sur le circuit (voir [ce message](https://discord.com/channels/558422186734387209/1018877993164222476/1418407768011837600) sur Discord; nous avons des câbles en alu). Une fois toutes ces "résistances" considérées, il faut s'assurer que la tension du moteur ne dépasse jamais 58V.

## _switch_ d'alimentation du moteur
- 48V (tension de la batterie)
- (5000W / 48V) * 130% = 135A (nominal)
- 250A (peak momentané)

Pour ce qui est de la tension, prendre un MOSFET 20% plus haut que demandé. Pour tous les circuits,
il faudra mesurer la chaleur produite par chacun des MOSFETs et valider avec l'équipe de structure
que ce n'est pas trop (voir mes conseils plus bas pour mettre des MOSFETs en parallèle).

À noter que le ground de la haute puissance sera probablement isolé de la télémétrie, mais cette
considération est à prendre en compte pour le PCB de contrôle principalement.

# Tâches
1. Regarder la formation sur les transistors. Je vous conseille fortement de faire des simulations
   dans KiCad (ou autre) pour mieux comprendre le fonctionnement. Venez me voir (Eliot) pour plus
   d'informations sur la simulation avec KiCad.
2. Lire la page décrivant [le système de
   puissance](https://github.com/Exocet-Polytechnique/exo-electrical/wiki/Syst%C3%A8me-de-puissance)
3. Trouver un circuit intégré (_IC_) de gate drive qui respecte les critères (voir exemples plus
   bas)
4. Trouver les MOSFETs de bonne dimension respectant les critères du cahier des charges
5. Produire le circuit externe au gate drive (ils sont souvent décrits dans la datasheet des gate
   drive)
6. Établir une liste des requis pour les PCBs, incluant le modèle de gate drive sélectionné

# Pour vous aider
- Il est possible de mettre plusieurs MOSFETs en parallèle pour réduire le courant dans chaque. Ça
  évitera de dégager trop de chaleur en un seul point pour le système de refroidissement.
- Il est possible de concevoir des _switch_ bi-directionnelles en connectant deux MOSFETs dos-à-dos
  (source-source ou drain-drain).
- Les MOSFETs de puissance de la série `IRF` sont un bon point de départ pour entamer les
  recherches.
- J'ai trouvé 3 gate drive (ou équivalent qu'on pourrait utiliser pour contrôler nos transistors):
  - [LM74502 de TI](https://www.ti.com/lit/ds/symlink/lm74502.pdf?ts=1752912255299): +65V source/drain, exemple avec _back-to-back_ n-type;
  - [AUIR3241S de infineon](https://www.infineon.com/assets/row/public/documents/10/49/infineon-auir3241str-ds-en.pdf): charactéristiques similaires au LM74502
  - [LTC7000A de Analog](https://www.analog.com/media/en/technical-documentation/data-sheets/ltc7000a.pdf): jusqu'à +150V source/drain, vient avec un current sense.
