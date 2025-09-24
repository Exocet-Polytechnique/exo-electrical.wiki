# NOTE IMPORTANTE
Cette page est incomplète et n'a pas de lien direct avec les projets de la saison 2025-2026. Elle
sert simplement de référence pour comprendre le fonctionnement de certains types de convertisseurs
DC-DC. Vous pouvez la lire pour vos connaissances personnelles à votre guise.

# Introduction
Comme la tension de sortie de notre pile à combustible n'est pas stable et n'est pas la tension requise par le moteur, il faut mettre un convertisseur DC-DC entre ces deux composants. Ce dernier prend une tension variable en entrée et sort une tension constante (48V dans notre cas) en sortie.

Pour mieux comprendre l'utilité d'un DC-DC, nous commencerons par voir différents types de DC-DC plus simples, ainsi que leurs caractéristiques, avantages et désavantages.

# 1. Diviseur de tension

Ce premier type de convertisseur est assez simple à comprendre et consiste simplement à mettre une résistance en série avec le _load_, comme on peut voir sur le schéma suivant.

![image](https://github.com/user-attachments/assets/6dfe1062-c8d2-44f7-9c68-b44e000048b7)

> Note: le symbole `V1` représente une source de tension quelconque (par exemple, une batterie). J'ai pris ces symboles, car ils viennent avec des modèles de simulation qui nous seront utiles pour comprendre le fonctionnement des convertisseurs suivants.

Si on mesure la tension au point $V_{load}$, on obtiendrait un 48V constant (relatif au 0V en bas du circuit). La tension au point milieu d'un diviseur de tension se calcule simplement avec la loi d'Ohm.

Bien qu'il soit très simple, ce circuit possède plusieurs désavantages, notamment:
- Le _load_ doit être résistif et constant (ce qui n'est pas le cas d'un moteur)
- La source de tension doit être constante
- Beaucoup d'énergie est perdue sous forme de chaleur dans R1

# 2. Convertisseur _boost_
Un convertisseur boost permet d'augmenter la tension d'une source.

![image](https://github.com/user-attachments/assets/d5da61b7-14e9-497f-8a5e-fed04df9d997)

L'idée principale d'un convertisseur _boost_ est d'emmagasiner de l'énergie dans une bobine, puis de l'utiliser comme un source en série avec la source principale à intervalles réguliers. La composant `Q1` dans le circuit ci-dessus est une _switch_ contrôlée par un signal [PWM](https://fr.wikipedia.org/wiki/Modulation_de_largeur_d'impulsion). Lorsque ce signal est actif, on crée un court circuit, faisant passer plus de courant dans la bobine. À ce moment, cette dernière emmagasine de l'énergie. Lorsque le signal PWM est à 0V, alors la bobine va relâcher de son énergie dans le reste du circuit, soit le condensateur `C1` et le _load_. En jouant avec le ratio du signal de contrôle, on peut faire varier la tension en sortie.

Le condensteur sert de filtre et permet de réduire l'impact des oscillations rapides du signal PWM.

# Sources d'information
- https://www.circuitbasics.com/what-are-dc-dc-converters/
