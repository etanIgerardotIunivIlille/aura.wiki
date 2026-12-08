# Installation

Aura est testé sur **CachyOS** avec **Hyprland 0.57** et **Quickshell 0.3**. Il
devrait fonctionner sur toute distribution Arch, et avec des ajustements sur
Fedora.

## Avant de commencer

Il te faut une session **Hyprland** qui démarre déjà. Aura ne remplace pas le
compositeur : il se pose dessus.

Vérifie :

```sh
hyprctl version
```

## Installer

```sh
git clone https://github.com/etanIgerardotIunivIlille/aura.git
cd aura
chmod +x install.sh
./install.sh
```

Puis, dans la session Hyprland :

```sh
~/.config/quickshell/aura-shell/start.sh --restart
```

L'interface doit apparaître en moins de deux secondes.

## Ce que fait l'installeur

1. **Il vérifie la syntaxe** de tous les fichiers QML avant de toucher à quoi que
   ce soit. Si un seul ne compile pas, il s'arrête et laisse ton installation
   précédente intacte. C'est volontaire : un fichier cassé suffit à empêcher
   tout le shell de démarrer.
2. Il installe les paquets manquants.
3. Il copie le shell dans `~/.config/quickshell/aura-shell/`.
4. Il copie `aura.lua` dans `~/.config/hypr/` et l'ajoute à ta configuration
   Hyprland, **en tête** du fichier — Hyprland garde le premier raccourci
   déclaré quand deux se disputent la même touche.
5. Il crée `aura-perso.lua` s'il n'existe pas, et n'y touche plus jamais.
6. Il sauvegarde tes réglages avant chaque mise à jour.
7. Il installe un service systemd utilisateur comme voie de secours au
   démarrage.

Rien n'est compilé. Les fichiers QML sont du texte, lus tels quels.

## Dépendances

Installées automatiquement sur Arch et dérivés.

| Rôle | Paquets |
|---|---|
| Base | `hyprland` `quickshell` `qt6-declarative` |
| Son | `pipewire` `wireplumber` `pavucontrol` |
| Écran | `brightnessctl` `hyprsunset` `hypridle` `hyprlock` |
| Réseau | `networkmanager` `bluez` `bluez-utils` `blueman` |
| Captures | `grim` `slurp` `wf-recorder` `hyprpicker` |
| Divers | `wl-clipboard` `cliphist` `libnotify` `playerctl` `curl` `jq` |
| Optionnel | `power-profiles-daemon` `swww` `pacman-contrib` |

Les optionnels ne bloquent rien : sans `power-profiles-daemon` la tuile des
profils reste grise, sans `swww` le sélecteur de fond d'écran te le dit, sans
`pacman-contrib` la puce des mises à jour ne s'affiche pas.

## Démarrage automatique

Deux chemins, volontairement redondants.

`aura.lua` lance la barre au chargement de la configuration Hyprland. Si pour
une raison quelconque ce chemin échoue, le service systemd utilisateur prend le
relais. Un garde empêche les deux de lancer deux instances.

Pour vérifier :

```sh
systemctl --user status aura-shell
```

## Mettre à jour

```sh
cd aura
git pull
./install.sh
~/.config/quickshell/aura-shell/start.sh --restart
```

Tes réglages et tes raccourcis personnels survivent — voir [[Configuration]].

## Désinstaller

```sh
pkill -f 'quickshell .*aura-shell'
systemctl --user disable --now aura-shell
rm -rf ~/.config/quickshell/aura-shell
rm -f ~/.config/hypr/aura.lua ~/.config/hypr/aura.conf
```

Puis retire la ligne `require("aura")` de `~/.config/hypr/hyprland.lua`, ou
`source = ~/.config/hypr/aura.conf` de `hyprland.conf`.

Tes réglages restent dans `~/.config/aura/` : efface ce dossier si tu veux tout
enlever.