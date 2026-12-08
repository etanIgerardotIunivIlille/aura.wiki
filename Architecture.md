# Architecture

Pour qui veut lire ou modifier le code.

## Le principe

Quickshell charge `shell.qml`, qui déclare toutes les fenêtres du bureau. Chaque
fenêtre est un `PanelWindow` posé sur une couche Wayland (`wlr-layer-shell`) :
la barre en haut, le dock en bas, les panneaux par-dessus.

L'état du système est tenu par des singletons que toutes les fenêtres
consultent. Quand une valeur change, les liaisons QML propagent le changement
toutes seules.

## Les singletons

| Fichier | Rôle |
|---|---|
| `Theme.qml` | Couleurs, tailles, durées, mode léger. Source unique de vérité du style |
| `Sys.qml` | État de la machine : son, luminosité, batterie, réseau, processus, météo |
| `Winman.qml` | Les fenêtres : réduire, restaurer, fermer, épingler, opacité |
| `Settings.qml` | Lecture et écriture de `~/.config/aura/settings.json` |
| `Notifs.qml` | Service de notifications et historique |
| `Ui.qml` | Quel panneau est ouvert |
| `GameMode.qml` | Mode Jeu |
| `Legal.qml` | Textes de licence |
| `SysInfo.qml` | Informations figées : distribution, noyau, processeur |

Tout singleton est déclaré dans `qmldir`. Un composant absent de ce fichier est
introuvable, même s'il est dans le dossier.

## Le relevé système

`Sys.qml` interroge la machine en boucle. Une leçon apprise à la dure : six
programmes lancés toutes les deux secondes, chacun passant par un shell et des
tubes, cela fait une vingtaine de processus créés et détruits en permanence. Sur
deux cœurs, ça se voit.

Tout tient maintenant dans un seul appel, dont la sortie est découpée en QML.
Les lectures de `/proc` restent à part : elles ne créent aucun processus.

La cadence s'adapte : 2,5 secondes en temps normal, 4 en mode léger.

## La gestion des fenêtres

`Winman.qml` désigne **toujours** la fenêtre visée par son adresse :

```qml
hl.dsp.window.close({ window = "address:0x55a..." })
```

Jamais « la fenêtre active ». La raison : activer une fenêtre est une requête
Wayland asynchrone, alors qu'une commande `hyprctl` part immédiatement. En
enchaînant les deux, la commande atteignait la fenêtre précédente. Nommer la
cible supprime le problème.

Deux détails qui coûtent cher à découvrir : Quickshell rend l'adresse sans le
préfixe `0x` et Hyprland l'exige ; et Hyprland n'a pas de commande « réduire »,
donc Aura déplace la fenêtre vers un bureau de rangement (90 à 98) et retient
d'où elle vient.

## Le verre

`Glass.qml` est la surface dont tout hérite. Elle empile une teinte, deux lignes
de lumière, un grain, une ombre et un halo au survol.

Sa première version utilisait trois rendus hors écran par surface : une ombre
floutée, un halo flouté suivant le curseur, et un grain peint pixel par pixel en
JavaScript. Multiplié par le nombre de surfaces affichées, cela suffisait à
mettre une machine modeste à genoux.

Les moyens sont devenus modestes, le dessin est le même : l'ombre est empilée en
rectangles, le halo est un dégradé, le grain est une image de 64 pixels chargée
une fois et répétée.

## Les réglages

`Settings.qml` lit un fichier JSON au démarrage et le réécrit à chaque
changement. Les liaisons QML passant par `Settings.get()` se réévaluent
automatiquement, parce que la fonction lit la propriété `data` et enregistre
ainsi sa dépendance.

Un piège à connaître : réassigner le même objet à une propriété `var` n'émet
aucun signal. Il faut créer un nouvel objet — `Object.assign({}, data)` — sinon
l'interface ne voit pas le changement.

## Hyprland

`hypr/aura.lua` configure le compositeur : animations, règles de couches,
raccourcis. Il utilise l'API Lua d'Hyprland 0.55 et plus.

Chaque appel est enveloppé dans un `pcall` : si une fonction n'existe pas dans
la version installée, la ligne est ignorée au lieu de casser toute la
configuration.

`hypr/aura.conf` est l'équivalent pour les installations qui utilisent encore le
format texte.

## L'ordre des fichiers

```
shell.qml          point d'entrée
├─ Bar.qml         la barre, et ses composants Chip, WsPip, BarBtn
├─ Dock.qml        le dock, et DockSlot, DockSep, DockMenu
├─ Launcher.qml    le lanceur
├─ ControlCenter.qml
├─ SettingsApp.qml et SetRow
├─ NotifPopups.qml et NotifCenter
└─ les panneaux    Overview, NetPanel, AudioPanel, ClipPanel, NotesPanel,
                   EmojiPanel, ProcPanel, WeatherPanel, PowerMenu, Welcome,
                   Shortcuts, AboutPanel, CalendarPop, WinMenu, Osd
```