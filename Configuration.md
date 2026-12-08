# Configuration

Deux endroits t'appartiennent. Aucune mise à jour n'y touche.

## Tes réglages — `~/.config/aura/settings.json`

Écrit par l'interface quand tu changes quelque chose. Du JSON lisible, que tu
peux éditer à la main si tu veux.

| Clé | Ce que c'est |
|---|---|
| `accent` | Index de la couleur d'accent, 0 à 4 |
| `light` | Thème clair |
| `lite` | Mode léger : `auto`, `on` ou `off` |
| `dockScale` | Taille du dock, 0 à 2 |
| `dockAutoHide` | Masquage automatique du dock |
| `pins` | Applications épinglées, par identifiant `.desktop` |
| `uses` | Compteur d'usage des applications, pour le classement du lanceur |
| `notes` | Le contenu des notes rapides |
| `dnd` | Ne pas déranger |
| `batterySaver` | Bascule en économie sous 10 % |
| `lockAfter` | Verrouillage automatique, en minutes, 0 pour jamais |
| `nightAuto` `nightFrom` `nightTo` | Mode nuit automatique et ses heures |
| `screenDay` `screenMinutes` | Temps d'écran du jour |
| `seenWelcome` | La visite de bienvenue a été vue |

Ce fichier vivait autrefois dans le dossier du shell, celui que l'installation
remplace. Il a déménagé pour cette raison précise.

### Sauvegarder et restaurer

Paramètres → Système propose trois boutons : copier les réglages dans
`~/Documents`, restaurer la dernière sauvegarde, tout remettre à zéro.

L'installeur fait aussi une copie datée à chaque passage, et garde les cinq
dernières dans `~/.config/aura/`.

Pour emporter tes réglages sur une autre machine, copie simplement le fichier.

## Tes raccourcis — `~/.config/hypr/aura-perso.lua`

Créé une fois, jamais remplacé. Chargé en dernier, après les réglages d'Aura,
donc ce qu'il contient l'emporte.

```lua
AuraBind("SUPER + J", hl.dsp.exec_cmd("firefox"))
AuraBind("SUPER + U", hl.dsp.exec_cmd("steam"))
AuraUnbind("SUPER + O")
```

`AuraBind` libère la touche avant de la reprendre. C'est nécessaire :
Hyprland garde le **premier** raccourci déclaré quand deux se disputent la même
touche, et ceux d'Aura sont déclarés avant.

Tu peux aussi y mettre des règles de fenêtres et des réglages du compositeur :

```lua
pcall(function()
    hl.window_rule({ match = "class:discord", workspace = 4 })
end)

pcall(function()
    hl.config({ input = { sensitivity = 0.2 } })
end)
```

Le `pcall` est une précaution : si une fonction n'existe pas dans ta version
d'Hyprland, la ligne est ignorée au lieu de casser toute la configuration.

Après chaque modification : `hyprctl reload`.

---

## Ce qui ne t'appartient pas

| Fichier | Statut |
|---|---|
| `~/.config/quickshell/aura-shell/` | Remplacé à chaque installation |
| `~/.config/hypr/aura.lua` | Remplacé, mais sauvegardé si tu l'avais modifié |
| `~/.config/hypr/aura.conf` | Remplacé |
| `~/.config/hypr/hyprlock.conf` | Conservé si modifié ; la nouvelle version arrive en `.aura-nouveau` |
| `~/.config/mako/config` | Créé une fois, puis laissé tranquille |
| `~/.config/hypr/hypridle.conf` | Créé une fois, puis laissé tranquille |

Si tu veux modifier le shell lui-même, voir [[Personnalisation]] — mais sache
que ces changements partiront à la prochaine mise à jour. Pour qu'ils durent,
travaille sur ton propre fork.