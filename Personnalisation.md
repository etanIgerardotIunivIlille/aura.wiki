# Personnalisation

Tout le shell est du texte, dans un seul dossier :

```
~/.config/quickshell/aura-shell/
```

Aucune compilation. Tu enregistres un fichier, l'interface se recharge en moins
d'une seconde.

Garde un terminal ouvert pendant que tu bidouilles :

```sh
qs -p ~/.config/quickshell/aura-shell
```

Les erreurs s'y affichent avec le fichier et la ligne.

> **Attention** — ces fichiers sont remplacés à chaque mise à jour. Pour que tes
> changements durent, fais un fork du dépôt et installe depuis le tien. Les
> raccourcis et les réglages, eux, survivent sans rien faire : voir
> [[Configuration]].

## Les couleurs

Tout est dans `Theme.qml`. C'est la seule source de vérité : change ici, tout le
shell suit.

```qml
property color a1: "#5e9eff"      // accent principal
property color txt: "#e8ecf4"     // texte
property color dim: "#9aa3b2"     // texte secondaire
```

Les cinq palettes proposées dans les Paramètres sont dans le tableau `accents`.
Ajoutes-en une :

```qml
readonly property var accents: [
    { a: "#5e9eff", b: "#8b7cff" },
    { a: "#ff7eb6", b: "#ff9a6c" },
    { a: "#2ee6a8", b: "#4fd1ff" },
]
```

## Les tailles

Toujours dans `Theme.qml` :

```qml
property int radius:    20    // arrondi des panneaux
property int barHeight: 38    // hauteur de la barre
property int margin:     9    // marge entre les éléments
```

## Le verre

`Glass.qml` dessine la surface dont tout hérite. Cinq réglages dans `Theme.qml`
en contrôlent l'apparence :

```qml
property real glassOpacity: 0.13   // force de la teinte
property real rimTop:       0.55   // ligne de lumière du haut
property real rimBottom:    0.10   // reflet du bas
property real specular:     0.16   // halo au survol
property real grain:        0.035  // texture
property real shade:        0.42   // ombre portée
```

Mets `grain` et `specular` à zéro et le verre devient un aplat. Monte
`glassOpacity` à 0.3 et les panneaux deviennent laiteux.

Ces trois-là sont aussi ceux qui coûtent le plus cher à dessiner. Le mode léger
les éteint ensemble.

## Les animations

```qml
property real springPop: 3.4    // raideur du ressort
property real dampPop:   0.26   // amortissement
property int  durFade:   170    // fondu, en millisecondes
```

Un ressort plus raide et moins amorti donne un rebond plus vif. Monte
`springPop` à 6 pour voir.

## Le dock

`Theme.qml` définit trois tailles. La magnification est dans `DockSlot.qml` :

```qml
readonly property real amp:   0.36   // hauteur du grossissement
readonly property real sigma: 42     // largeur de la zone affectée
```

`sigma` est l'écart-type de la courbe en cloche : plus il est grand, plus
d'icônes bougent autour du curseur.

## Les applications épinglées

Par le clic droit sur le dock, ou dans `Dock.qml` pour les valeurs par défaut :

```qml
readonly property var pinned: [
    ["firefox", "org.mozilla.firefox"],
    ["foot", "kitty", "alacritty"],
]
```

Chaque ligne est un groupe de solutions de repli : le premier identifiant
`.desktop` trouvé gagne. Utile parce que le même logiciel n'a pas le même nom
partout.

## Après avoir modifié

```sh
~/.config/quickshell/aura-shell/lint.sh
```

Un seul fichier QML invalide empêche tout le shell de démarrer. Cette
vérification prend deux secondes et t'évite un écran vide.