# Shop Bag, boutique de vêtements en ligne

Projet web réalisé **en binôme par Grapudi Lukawu et Sophia Mounoki**.

Shop Bag est le site d'une boutique de vêtements et d'accessoires : accueil, catalogue par catégorie, fiches produits, panier, création de compte et connexion. Il est entièrement en **HTML, CSS et JavaScript**, sans bibliothèque.

![Page d'accueil](captures/accueil.jpg)

## Fonctionnalités
- **19 pages** : accueil, catalogue, 4 catégories (femmes, hommes, accessoires, baskets), 10 fiches produits, panier, inscription, connexion
- **Panier fonctionnel** : choix de la taille et de la quantité, compteur sur l'icône du panier, modification des quantités, suppression, total. Le panier est gardé dans le navigateur (`localStorage`) d'une page à l'autre.
- **Formulaires vérifiés en JavaScript** : champs obligatoires, format de l'e-mail et du téléphone, mot de passe d'au moins 8 caractères, confirmation identique
- **Lecteurs audio et vidéo** avec boutons personnalisés (lecture, volume, taille de la vidéo)
- **Date et heure** mises à jour chaque seconde
- **Affichage adapté au mobile**

| Fiche produit | Panier |
| --- | --- |
| ![Fiche produit](captures/produit.jpg) | ![Panier](captures/panier.jpg) |

## Lancer le site
Ouvrir `index.html` dans un navigateur, ou le publier avec GitHub Pages.

## Organisation
- `*.html` : les pages
- `CSS/` : les feuilles de style, dont `responsive.css` pour le mobile et le panier
- `JAVASCRIPT/` : `panier.js`, `form.js` (inscription), `connect.js` (connexion), `index.js` (audio, vidéo, date)
- `MEDIA/` : images, musique et vidéo · `FONTS/` : police Poppins

Les améliorations apportées après le rendu sont détaillées dans [AMELIORATIONS.md](AMELIORATIONS.md).

## Remarques
- Boutique fictive réalisée pour un projet étudiant : aucun paiement n'est effectué et les avis clients sont fictifs.
- Les photos de produits servent uniquement à illustrer ce projet pédagogique. Les marques citées appartiennent à leurs propriétaires.

## Droits
© Grapudi Lukawu et Sophia Mounoki. Tous droits réservés.
Ce code est publié pour présenter notre travail. Il ne peut pas être copié ni réutilisé sans notre accord.
