# Améliorations apportées au site Shop Bag

Le design et le contenu d'origine sont conservés. Voici ce qui a été corrigé ou ajouté.

## Corrections
- **Image manquante** : les pages `p9.html` et `p10.html` affichaient `Sweat(10).jpg`, qui n'existe pas. Elles affichent maintenant `sac(3).jpg`, la photo du sac à dos.
- **Liens vides** (`href=""`), qui rechargeaient la page :
  - icône du panier → `paniers.html` ;
  - pagination 1 à 4 → les 4 catégories ;
  - produits sans fiche → leur catégorie.
- **Formulaires** : la page se rechargeait à l'envoi, et seule la dernière erreur s'affichait. Maintenant toutes les erreurs s'affichent sous le formulaire, et l'e-mail, le téléphone, la longueur du mot de passe et la confirmation sont vérifiés.
- **Prix** : certaines pages étaient en `$`, d'autres en `£`. Tout est maintenant en `£`.
- **Langue et titres** : `lang="fr"` sur toutes les pages, et un vrai titre d'onglet (« Shop Bag · … ») au lieu de « Document ».
- **Police Poppins** : elle n'était jamais chargée. Elle est maintenant incluse dans le projet (`FONTS/`).
- **Lien « À propos »** : il ne fonctionnait pas sur la page panier.

## Ajouts
- **Panier fonctionnel** (`JAVASCRIPT/panier.js`) : ajout depuis les fiches produits (taille obligatoire), compteur sur l'icône, quantités modifiables, suppression, total et validation de la commande (démonstration).
- **Affichage mobile** (`CSS/responsive.css`) : les pages débordaient de l'écran sur téléphone.

## Contenus remplacés avant publication
Le site étant public, les contenus qui n'appartiennent pas au projet ont été remplacés :
- **les avis signés Kylie Jenner, Tiakola et Theodora**, avec leurs photos : on ne peut pas faire parler de vraies personnes. Ils sont remplacés par des avis fictifs, signalés comme tels ;
- **les logos de marques** (Lacoste, Jordan, Coca-Cola, Thrasher, Toyota) : ils laissaient croire à des partenariats ;
- **la chanson de Fally Ipupa** : elle est protégée par le droit d'auteur. Elle est remplacée par une mélodie originale (`MEDIA/musique-demo.mp3`) ;
- **la vidéo TikTok d'une autre boutique** : elle est remplacée par un diaporama de nos produits (`MEDIA/video-produits.mp4`).
