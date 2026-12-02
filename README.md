# CIM Days 2027 — TP7

Site Jekyll avec la page Participants ajoutée.

## Démarrer en local

```bash
bundle install
bundle exec jekyll serve
```

Ouvrir ensuite `http://127.0.0.1:4000/`.

## Modifier les participants

Ajouter un bloc dans `_data/participants.yml` avec `name`, `role` et `affiliation`. La page `participants.html` affiche automatiquement les fiches à partir de ces données.
