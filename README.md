# Horama Studio — site vitrine

Site d'une page pour un studio web parisien (sites vitrines, boutiques Shopify, landing pages, refontes). HTML et CSS statiques, sans dépendance.

## Voir le site

Ouvrir `index.html` dans un navigateur, ou servir le dossier :

```bash
python3 -m http.server 8000
```

## Modifier le site

`index.html` est généré. Les modifications se font dans `src/` :

- `src/template.html` : la page (structure, styles, script)
- `src/figs.html` : les cartes de la section Projets
- `src/build.py` : assemble les deux et réécrit `index.html`

```bash
python3 src/build.py
```

## Contexte de design

- `PRODUCT.md` : à qui s'adresse le site, offres, contraintes
- `DESIGN.md` : le système visuel (version complète dans `.impeccable/design-full.md`)

## À compléter avant la mise en ligne

- Email de contact (bonjour@lestudio.fr est provisoire)
- Mentions légales (raison sociale, adresse, SIRET) : retirées du site pour le moment, obligatoires avant la mise en ligne
- Envoi du formulaire de contact (il n'envoie rien pour l'instant)
