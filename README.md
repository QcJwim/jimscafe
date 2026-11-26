# Jim's café mobile

Refonte du site https://brand.page/jimscafe en page unique statique (HTML / CSS / JS pur), prête pour GitHub Pages.

## Contenu repris de l'ancien site

- Jim's café mobile — café de spécialité mobile, basé en Mauricie, événements intérieur ou extérieur
- Réservation : https://docs.google.com/forms/d/e/1FAIpQLSe7VZEJ2YWwdqDHBOh541PAa9RGe73Hotu9kG0XQna9Oti2Bg/viewform
- Téléphone : 819 531 3843
- Avis Google, Facebook, Instagram, LIVE (Twitch)
- Galerie « NOS ÉVÉNEMENTS 📸🍪☕ » : les 8 photos d'origine

Les visuels (logo, fond, 8 photos) sont à la racine, à côté de `index.html` : le site n'a aucune dépendance vers BrandCrowd. Seules les polices Google Fonts sont chargées en ligne.

## GitHub Pages

1. Créer un dépôt (par exemple `jimscafe`) et y uploader tout le contenu de ce dossier **à la racine** (`index.html`, `styles.css`, `app.js`, `README.md` et les images).
2. Dans **Settings → Pages**, choisir **Deploy from a branch** → `main` → `/ (root)`.
3. Le site sera disponible à `https://<utilisateur>.github.io/<nom-du-depot>/`.

Tous les liens internes et les images sont relatifs : ça fonctionne aussi bien à la racine que dans un sous-dossier.

## Modifier le site

- Textes et liens : `index.html`
- Couleurs, typographie et mise en page : `styles.css` (variables en haut du fichier)
- Animations et galerie : `app.js`
