# Coupons

Page publique de téléchargement de coupons, branchée sur l'API Nomad Manager Core (`/api/v1/public`).

- Liste des campagnes actives (toutes, ou autour de soi par géolocalisation)
- Quiz / sondage éventuel avant le coupon
- Formulaire nom, e-mail, téléphone → `download_voucher`

## Configuration

En haut du script de `index.html`, objet `CFG` : URL de l'API, `x-platform`, langue par défaut, convention des jours.

## Langues

Les textes de l'interface sont dans `i18n.js`, une entrée par langue (mêmes codes que l'API : en, fr, de, es, it, pt, nl, da, sv, no, ja).
Le contenu des offres (titres, descriptions, questions) vient de l'API, qui reçoit la langue dans le header `lang`.
Langue par défaut : `?lang=` dans l'URL, sinon le dernier choix du visiteur, sinon la langue du navigateur, sinon le français.

## Paramètres d'URL

- `?store=<id>` : offres d'une seule boutique
- `?campaign=<id>` : ouvre directement une offre
- `?lang=fr` : force la langue
- `?debug=1` : affiche les échanges avec l'API dans la fenêtre du coupon

## Déploiement

Site statique, aucun build : Vercel sert `index.html` tel quel.
L'API doit autoriser l'origine du site en CORS, avec les headers `x-platform`, `lang` et `content-type`.
