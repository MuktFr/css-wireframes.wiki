# Évolutions

Notes pour les évolutions futures.

## Réflexions pour le ticket #1 : [classes moins verbeuses](https://github.com/LesDeveloppementsDurables/css-wireframes/issues/1)

Objectif : utiliser des noms de classes plus courts et plus faciles à utiliser.

| Avant | Après | Commentaire |
|-------|-------|-------------|
| wf-margin--all | margin | marge partout |
| wf-margin--top | margin-top | |
| wf-margin--bottom | margin-bottom | |
| wf-margin--top | margin-left | |
| wf-margin--right | margin-right | |
| wf-margin--left--large | margin-left-xl | Taille des marges. Réfléchir aux modificateurs possibles : xs, sm, md, lg, xl |

## Responsive

Réfléchir à la prise en charge du responsive (pour les helpers notamment, par exemple : marge en haut uniquement sur bureau, etc.).
Combien de breakpoint ? Quel syntaxe pour les noms de classes ?