# Raccourcis clavier

`Super + K` ouvre cette liste directement dans l'interface, avec un filtre.

## Fenêtres

| Touches | Action |
|---|---|
| `Super + Q` | Fermer la fenêtre |
| `Super + H` | Réduire dans le dock |
| `Super + D` | Afficher le bureau |
| `Super + F` | Plein écran |
| `Super + V` | Fenêtre flottante |
| `Super + Maj + C` | Centrer |
| `Super + P` | Épingler sur tous les bureaux |
| `Super + Ctrl + T` | Toujours au-dessus |
| `Super + O` | Rendre plus opaque |
| `Super + Maj + O` | Rendre plus transparente |
| `Alt + Tab` | Fenêtre suivante |
| `Super + Tab` | Vue d'ensemble |
| `Super + flèches` | Changer de fenêtre |
| `Super + Maj + flèches` | Déplacer la fenêtre |
| `Super + Ctrl + flèches` | Redimensionner |
| `Super + Alt + flèches` | Accrocher à un bord |

## Bureaux

| Touches | Action |
|---|---|
| `Super + 1` … `5` | Aller au bureau |
| `Super + Maj + 1` … `5` | Y envoyer la fenêtre |
| Molette sur la barre | Bureau suivant ou précédent |
| Molette sur le dock | Idem |

## Panneaux d'Aura

| Touches | Action |
|---|---|
| `Super + Espace` | Lanceur |
| `Super + I` | Paramètres |
| `Super + C` | Centre de contrôle |
| `Super + K` | Aide-mémoire des raccourcis |
| `Super + Échap` | Menu d'alimentation |
| `Super + N` | Notes rapides |
| `Super + Maj + V` | Presse-papier |
| `Super + Maj + N` | Centre de notifications |
| `Super + Ctrl + D` | Ne pas déranger |
| `Super + W` | Wi-Fi et Bluetooth |
| `Super + A` | Son et appareils |
| `Super + Maj + P` | Moniteur de processus |
| `Super + Ctrl + E` | Emoji |
| `Super + Maj + M` | Prévision météo |

## Système

| Touches | Action |
|---|---|
| `Super + L` | Verrouiller la session |
| `Super + B` | Mode nuit |
| `Super + M` | Couper le micro |
| `Super + Maj + G` | Mode Jeu |
| `Super + Ctrl + P` | Mode présentation |
| `Super + Ctrl + L` | Mode léger |
| `Super + R` | Relancer la barre |
| `Super + Ctrl + R` | Recharger la configuration Hyprland |

## Applications

| Touches | Action |
|---|---|
| `Super + Entrée` | Terminal |
| `Super + E` | Gestionnaire de fichiers |
| `Super + Maj + B` | Navigateur |
| `Super + Maj + T` | Moniteur système en console |
| `Super + Maj + A` | Mixeur audio |
| `Super + Maj + I` | Réglages réseau avancés |

## Captures et média

| Touches | Action |
|---|---|
| `Super + Maj + S` | Capture d'une zone à la souris |
| `Super + Maj + W` | Capture de la fenêtre active |
| `Impr. écran` | Tout l'écran |
| `Super + Maj + D` | Capture dans trois secondes |
| `Super + Maj + R` | Démarrer ou arrêter l'enregistrement |
| `Super + Maj + K` | Pipette de couleur |
| `Super + ,` / `Super + .` | Volume fin, par 2 % |

Les captures vont dans `~/Images/Captures` **et** dans le presse-papier. Les
enregistrements vont dans `~/Vidéos`.

---

## Changer un raccourci

N'édite pas `aura.lua` : il est remplacé à chaque mise à jour. Utilise
`~/.config/hypr/aura-perso.lua`, qui n'est jamais écrasé et qui est chargé en
dernier, donc ce qu'il contient l'emporte :

```lua
AuraBind("SUPER + J", hl.dsp.exec_cmd("firefox"))
AuraUnbind("SUPER + O")
```

Puis `hyprctl reload`.

`AuraBind` libère la touche avant de la reprendre — nécessaire, parce
qu'Hyprland garde le premier raccourci déclaré pour une touche donnée.