# Aura

**Un environnement de bureau pour Linux, écrit en QML.**

Aura n'est pas un thème posé sur un bureau existant. C'est le bureau : la barre,
le dock, le lanceur, les notifications et les panneaux de réglages sont écrits à
la main et parlent directement au système.

Il s'appuie sur [Hyprland](https://hyprland.org) pour la gestion des fenêtres et
sur [Quickshell](https://quickshell.org) pour l'interface.

---

## Par où commencer

| | |
|---|---|
| [[Installation]] | Mettre Aura sur ta machine |
| [[Raccourcis clavier]] | Tout piloter sans la souris |
| [[Les panneaux]] | Ce que fait chaque partie de l'interface |
| [[Configuration]] | Régler Aura, et garder tes réglages |
| [[Personnalisation]] | Changer les couleurs, les tailles, le verre |
| [[Dépannage]] | Quand quelque chose ne va pas |
| [[Architecture]] | Comment le code est organisé |
| [[Contribuer]] | Proposer du code ou signaler un bogue |

---

## Ce qu'il y a dedans

**Une barre** qui lit les vrais espaces de travail d'Hyprland, affiche la fenêtre
active, l'heure, la zone de notification, le lecteur en cours, et une série de
puces d'état : Wi-Fi, son, batterie, processeur, mémoire, température, débit
réseau, espace disque, météo, mises à jour en attente.

**Un dock** qui se comporte comme une barre des tâches : les fenêtres réduites s'y
rangent et reviennent au clic, les applications épinglées restent visibles, les
icônes grossissent au survol.

**Un lanceur** qui cherche parmi les applications installées en les classant par
usage, et qui sait aussi calculer, convertir des unités hors ligne, chercher sur
le web et lancer des commandes.

**Des notifications** reçues par Aura lui-même via le service D-Bus standard :
bulles assorties au reste du bureau, boutons d'action, historique consultable,
mode « ne pas déranger » qui garde tout sans rien afficher.

**Une application Paramètres** en dix sections, où vit tout ce qui se règle une
fois et s'oublie.

Et aussi : vue d'ensemble des fenêtres, panneaux Wi-Fi et Bluetooth, sélecteur de
périphérique audio, presse-papier, notes, emoji, moniteur de processus, météo sur
trois jours, captures et enregistrement d'écran, pipette de couleur, écran de
verrouillage, menu d'alimentation.

---

## État du projet

Aura tourne au quotidien sur un portable à deux cœurs en 1366 × 768. Il est
pensé pour rester fluide sur une machine modeste : un **mode léger** s'active
automatiquement sous quatre cœurs et éteint ce qui coûte cher à dessiner.

## Licence

Aura est un logiciel libre sous
[GNU GPL-3.0 ou ultérieure](https://www.gnu.org/licenses/gpl-3.0.html).

Tu peux l'utiliser, le lire, le modifier et le redistribuer. Les versions
modifiées doivent rester libres, avec leur code source disponible.