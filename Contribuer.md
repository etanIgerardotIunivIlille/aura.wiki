# Contribuer

Aura est un logiciel libre sous GPL-3.0-or-later. Les contributions sont les
bienvenues.

## Signaler un problème

Ouvre une issue avec :

- ta distribution, `hyprctl version`, `quickshell --version` ;
- ce que tu faisais et ce qui s'est passé ;
- les dernières lignes de `~/.cache/aura-shell.log`.

Une photo de l'écran aide souvent plus qu'une description.

## Travailler sur le code

```sh
git clone https://github.com/etanIgerardotIunivIlille/aura.git
cd aura
./install.sh
```

Puis, pour voir les erreurs en direct :

```sh
qs -p ~/.config/quickshell/aura-shell
```

Le shell se recharge tout seul quand tu enregistres un fichier.

## Avant d'envoyer

```sh
./lint.sh
```

Non négociable : un seul fichier QML invalide empêche tout le shell de démarrer,
et l'intégration continue refusera la pull request de toute façon.

## Conventions

- Tout nouveau fichier porte l'en-tête SPDX :

  ```
  // SPDX-FileCopyrightText: © 2026 <ton nom>
  // SPDX-License-Identifier: GPL-3.0-or-later
  ```

- Tout composant est déclaré dans `qmldir`, sinon il reste introuvable.
- Les chaînes visibles par l'utilisateur sont en français.
- Les couleurs et les tailles viennent de `Theme.qml`, jamais en dur.
- Les valeurs système viennent de `Sys.qml`, jamais d'un `Process` isolé : la
  boucle de relevé est groupée pour une raison.

## Licence des contributions

En ouvrant une pull request, tu acceptes que ta contribution soit publiée sous
GPL-3.0-or-later, comme le reste du projet. Tu gardes le droit d'auteur sur ce
que tu écris.

## Forker

Rien à demander, la licence t'y autorise. Garde les mentions de copyright,
signale tes modifications, et publie ta version sous la même licence.