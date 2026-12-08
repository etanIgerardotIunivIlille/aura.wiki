# Les panneaux

Tour de l'interface, pièce par pièce.

## La barre

En haut, toujours visible.

**À gauche** — les espaces de travail, avec un point par fenêtre ouverte. Clic
pour changer, molette pour passer au suivant. À côté, le nom et le titre de la
fenêtre active, puis ses boutons réduire / agrandir / fermer.

**Au centre** — l'heure et la date. Clic gauche ouvre le calendrier avec les
horloges de Tokyo, Londres et New York. Clic milieu bascule entre 12 et
24 heures. Clic droit copie la date.

**À droite** — la zone de notification des applications, le lecteur en cours,
puis les puces d'état. Elles apparaissent selon la largeur disponible : sur un
écran étroit, seules les plus importantes restent. Survole-les, chacune explique
ce qu'elle fait et ce que font les clics.

La cloche affiche une pastille rouge avec le nombre de notifications en attente.

## Le dock

En bas, comme une barre des tâches.

Les applications épinglées restent toujours là. Les fenêtres ouvertes
apparaissent à droite du séparateur, avec une barre bleue sous la fenêtre
active et un grisé sur celles qui sont réduites.

Clic sur une fenêtre réduite la rouvre. Clic milieu la ferme. Clic droit ouvre
un menu complet. Clic droit sur une application épinglée propose de la lancer,
de la retirer du dock, et reprend les actions de son fichier `.desktop` —
« Nouvelle fenêtre privée » pour Firefox, par exemple.

Les icônes grossissent au passage de la souris, en cloche : l'icône survolée et
ses voisines, pas seulement celle du dessous. Désactivé en mode léger.

Le dock peut se masquer automatiquement — Paramètres → Apparence.

## Le lanceur — `Super + Espace`

Tape pour chercher parmi les applications installées. Elles sont classées par
fréquence d'usage : celles que tu ouvres souvent remontent.

Quatre modes selon ce que tu tapes :

| Tu tapes | Ce qui se passe |
|---|---|
| `firefox` | Cherche l'application |
| `12 * 7 + 3` | Calcule, Entrée copie le résultat |
| `20 km en miles` | Convertit, hors ligne |
| `? recette crêpes` | Cherche sur le web |
| `> systemctl status` | Lance une commande |

La conversion comprend les distances, les poids, les volumes, les durées, les
tailles de fichier et les températures.

## Le centre de contrôle — `Super + C`

Ce qu'on bascule tous les jours : Wi-Fi, Bluetooth, mode nuit, ne pas déranger,
micro, mode avion, captures, mode Jeu. Les curseurs de volume et de luminosité.
L'état de la machine. Quatre outils à lancer d'un clic.

Tout le reste a déménagé dans les Paramètres, accessibles depuis la ligne du
bas.

## Les Paramètres — `Super + I`

Dix sections, avec une phrase d'explication par réglage.

**Apparence** — thème clair, couleur d'accent, taille du dock, masquage,
horloge, fond d'écran.
**Fenêtres** — animations, assombrissement des inactives, espacement, mode Jeu,
mode présentation.
**Son** — sortie, micro, volume.
**Réseau** — Wi-Fi, Bluetooth, mode avion, débit.
**Énergie** — profil, économie automatique, veille, verrouillage automatique,
état de la batterie.
**Écran et captures** — luminosité, mode nuit et son automatisme, captures,
enregistrement, pipette.
**Notifications** — ne pas déranger, historique.
**Performance** — mode léger, cœurs détectés, charge, processus.
**Système** — temps d'écran, disque, mises à jour, sauvegarde des réglages,
journal.
**À propos** — version, licence, raccourcis, visite guidée.

## Les notifications

Aura reçoit lui-même les notifications du système, via le service D-Bus
standard. Les bulles apparaissent en haut à droite, sous la barre, et
disparaissent seules — sauf les urgentes, qui attendent d'être fermées.

Les boutons d'action des applications fonctionnent : répondre à un message,
ouvrir un fichier téléchargé.

Le centre (`Super + Maj + N`) garde les cinquante derniers messages, y compris
ceux reçus pendant « ne pas déranger ».

Si le service d'Aura ne démarre pas, `mako` reprend la main automatiquement et
le centre te le signale. Tu ne perds jamais tes notifications.

## La vue d'ensemble — `Super + Tab`

Toutes les fenêtres de tous les bureaux, avec leur icône, leur nom et leur
emplacement. Les réduites sont marquées.

## Les autres

**Réseaux** (`Super + W`) — liste des Wi-Fi triés par signal, mot de passe en
ligne, Bluetooth avec appairage.
**Son** (`Super + A`) — choix de la sortie et du micro. Changer d'appareil
déplace aussi les flux déjà ouverts, sinon la musique continuerait de sortir du
mauvais endroit.
**Presse-papier** (`Super + Maj + V`) — les quarante dernières copies.
**Notes** (`Super + N`) — un bloc-notes qui se garde tout seul.
**Emoji** (`Super + Ctrl + E`) — recherche en français, clic pour copier.
**Processus** (`Super + Maj + P`) — ce qui occupe la machine, avec de quoi
l'arrêter.
**Météo** (`Super + Maj + M`) — trois jours, minimales, maximales, lever et
coucher.
**Alimentation** (`Super + Échap`) — verrouiller, veille, redémarrer, éteindre,
déconnexion. Les deux actions destructrices demandent confirmation.