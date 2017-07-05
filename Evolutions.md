# Évolutions

Notes pour les évolutions futures.

## Classes moins verbeuses

Objectif : utiliser des noms de classes plus courts et plus faciles à utiliser, cf. [ticket n°1](https://github.com/LesDeveloppementsDurables/css-wireframes/issues/1)
Est-ce qu'on laisse tomber complètement le BEM, ou alors juste à la marge ?

### Marges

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
Ajouter aussi des classes de visibilité.