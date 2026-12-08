# Dépannage

## L'interface a disparu

C'est presque toujours un fichier QML qui ne compile pas. Un seul suffit à
empêcher tout le shell de démarrer.

Hyprland tourne toujours : `Super + Entrée` ouvre un terminal.

```sh
tail -40 ~/.cache/aura-shell.log
```

Cherche une ligne contenant `[syntax]` ou un nom de fichier suivi d'un numéro de
ligne. Ou directement :

```sh
~/.config/quickshell/aura-shell/lint.sh
```

Pour relancer :

```sh
~/.config/quickshell/aura-shell/start.sh --restart
```

Si `Super + Entrée` ne répond pas non plus, va sur une console texte avec
`Ctrl + Alt + F2` — sur un portable HP, il faut souvent ajouter la touche `Fn`.

## L'interface ne revient pas au démarrage

```sh
systemctl --user status aura-shell
grep -n "require(\"aura\")" ~/.config/hypr/hyprland.lua
```

La ligne `require("aura")` doit être **en tête** du fichier. Hyprland garde le
premier raccourci déclaré pour une touche donnée : placée à la fin, elle perd
contre ceux de ta distribution.

## Ça rame

Ouvre Paramètres → Performance et regarde « Rendu actuel ».

S'il indique « Complet » sur une machine modeste, force le mode léger :
`Super + Ctrl + L`, ou le réglage dans cette même page. Il éteint le grain, les
ombres, le halo et la magnification du dock — les quatre choses qui coûtent le
plus cher à dessiner.

Regarde aussi le moniteur de processus (`Super + Maj + P`) : souvent le coupable
n'est pas Aura.

## Les notifications n'arrivent plus

Paramètres → Notifications affiche le service utilisé. S'il indique « mako
(repli) », le service d'Aura n'a pas démarré.

```sh
grep -i notif ~/.cache/aura-shell.log
pgrep -x mako
```

Les notifications continuent d'arriver via mako. Pour forcer Aura à reprendre la
main :

```sh
pkill -x mako
~/.config/quickshell/aura-shell/start.sh --restart
```

## Une application n'apparaît pas dans le lanceur

Le lanceur lit les fichiers `.desktop`. Les applications Flatpak posent les
leurs dans un dossier qu'Hyprland n'ajoute pas à `XDG_DATA_DIRS` au démarrage —
c'est `start.sh` qui corrige ça.

Si tu as lancé `quickshell` directement, passe par `start.sh` :

```sh
~/.config/quickshell/aura-shell/start.sh --restart
```

Vérifie que le fichier existe :

```sh
ls ~/.local/share/flatpak/exports/share/applications/
ls /usr/share/applications/ | grep -i <nom>
```

## Un raccourci ne marche pas

```sh
hyprctl binds | grep -A2 -i <touche>
```

Si deux raccourcis se disputent la touche, Hyprland garde le premier déclaré.
Reprends-la dans `~/.config/hypr/aura-perso.lua` avec `AuraBind`, qui libère
avant de réassigner. Puis `hyprctl reload`.

## La batterie affiche n'importe quoi

```sh
for b in /sys/class/power_supply/*/; do
    echo "$b $(cat $b/type 2>/dev/null) $(cat $b/capacity 2>/dev/null)"
done
```

Aura parcourt toutes les alimentations et calcule le pourcentage à partir de
l'énergie restante quand le noyau ne le donne pas. Si rien ne sort de cette
commande, ta machine n'expose pas sa batterie et la puce reste masquée.

## La météo reste vide

Elle vient de `wttr.in` et a besoin d'un accès réseau.

```sh
curl -s 'https://wttr.in/?format=%t+%C&lang=fr'
```

Sans réponse, la puce disparaît simplement.

## Le presse-papier est vide

Il dépend du surveillant `cliphist`, lancé par `start.sh`.

```sh
pgrep -f "wl-paste --type text --watch cliphist"
cliphist list | head
```

## Revenir en arrière

Les sauvegardes de tes réglages sont dans `~/.config/aura/` :

```sh
ls -lt ~/.config/aura/settings.json.bak-*
cp ~/.config/aura/settings.json.bak-XXXXXX ~/.config/aura/settings.json
```

Les sauvegardes de la configuration Hyprland :

```sh
ls -lt ~/.config/hypr/*.bak-*
```

## Rien de tout ça

Ouvre une issue sur le dépôt avec :

- ta distribution, `hyprctl version`, `quickshell --version`
- ce que tu faisais
- les dernières lignes de `~/.cache/aura-shell.log`