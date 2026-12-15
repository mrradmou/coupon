# Coupons

Page publique de téléchargement de coupons, branchée sur l'API Nomad Manager Core (`/api/v1/public`).

- Liste des campagnes actives (toutes, ou autour de soi par géolocalisation)
- Quiz / sondage éventuel avant le coupon
- Formulaire nom, e-mail, téléphone → `download_voucher`

## Configuration

En haut du script de `index.html`, objet `CFG` : URL de l'API, `x-platform`, langue par défaut, convention des jours.

## Paramètres d'URL

- `?store=<id>` : offres d'une seule boutique
- `?campaign=<id>` : ouvre directement une offre
- `?lang=fr` : force la langue

## Déploiement

Site statique, aucun build : Vercel sert `index.html` tel quel.
L'API doit autoriser l'origine du site en CORS, avec les headers `x-platform`, `lang` et `content-type`.
