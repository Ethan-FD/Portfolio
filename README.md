# Portfolio en hélice 3D

## Lancer
Ouvre le dossier dans VS Code, puis clic droit sur `index.html` > **Open with Live Server** (extension Live Server).
Double-cliquer sur `index.html` fonctionne aussi. Une connexion internet est nécessaire pour les polices Google Fonts.

## Fichiers
- `index.html` : structure de la page
- `style.css` : couleurs (variables en haut du fichier), mise en page, cartes
- `script.js` : tableau `P` des projets (en haut), hélice 3D, panneaux, intro

## À modifier
- Projets : tableau `P` dans `script.js` (t = titre, k = type, y = année, d = description, s = tags, u = lien)
- Email du formulaire : fonction `sendMail()` dans `script.js` (remplace `ton-email@exemple.fr`)
- Rayon / espacement de l'hélice : variables `STEP`, `DY`, `R` dans `script.js` ; taille des cartes : `W` (largeur max, 360) dans la fonction `size()`
- Couleurs : `--bg`, `--ink`, `--acc` dans `style.css`
- Flottaison des cartes : objet `FLOAT` dans `script.js` (`amp` = amplitude en px, `tilt` = inclinaison en degrés, `speed` = vitesse ; mets `amp:0,tilt:0` pour la couper ; `respectReducedMotion:true` désactive la flottaison si l'appareil demande de réduire les animations)
- Sons : générés par `tone()` / objet `SFX` dans `script.js` (aucun fichier audio). Bouton haut-parleur en bas à droite pour couper ; fréquences et volumes réglables dans `SFX`
- Navbar : Projets / Liste au centre, bouton Menu à droite (menu latéral dans `index.html`, balise `<aside id="menu">`)
- Mentions légales : fonction `showLegal()` dans `script.js`, remplace les `[crochets]` par tes informations réelles
- Profil d'accueil (avant la spirale) : section `#profile` dans `index.html`. Ajoute `photo.jpg` (ta photo) et `cv.pdf` à côté de `index.html`  ; outils du bandeau : tableau `TOOLS` dans `script.js` (vitesse : `MARQUEE_SPEED`) ; taille du nom : `.pf-name` dans `style.css`. Le logo en haut à gauche ramène au profil.
- Thème : variables en haut de `style.css` (`--bg`, `--ink`, `--mut`, `--acc` = bleu, `--glow` = lueur du fond) ; clair et sombre selon l'appareil. Boutons : bloc « Boutons : un seul système » en bas de `style.css`.
- Page Réalisations : section `#realisations` dans `index.html`. Pour ajouter une photo ou une vidéo, copie une balise `<figure class="tile ...">` du groupe « Création de contenu » ; le compteur et les filtres se mettent à jour tout seuls. Styles : bloc « Page Réalisations » en bas de `style.css`.
