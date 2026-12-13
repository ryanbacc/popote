# Popote

Planning de repas simples pour la semaine, liste de courses, frigo et restes à finir.
Appli web installable (PWA). Aucun serveur : les données restent dans le navigateur du téléphone.

## Mettre en ligne sur GitHub Pages
1. Crée un dépôt et pousse ces fichiers à la racine.
2. Settings > Pages > Source : branche `main`, dossier `/ (root)`.
3. Ouvre l'adresse `https://<login>.github.io/<dépôt>/` sur le téléphone.
4. Installer : Safari > Partager > « Sur l'écran d'accueil » ; Chrome Android > menu > « Installer l'application ».

## Fichiers
- `index.html` : toute l'appli (données de départ, logique, interface).
- `sw.js` : cache hors ligne.
- `manifest.webmanifest`, `icon*` : installation sur l'écran d'accueil.

Les calories, l'équilibre et les durées de conservation sont des estimations moyennes.
