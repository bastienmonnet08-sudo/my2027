# MY 2027

Une application web progressive (PWA) de suivi personnel, en français.

## Fonctionnalités
- Accueil et progression de la semaine
- Tracker sport (deux séances, activité, durée, distance)
- Tracker alimentation bienveillant
- Découverte musicale et apprentissage hebdomadaires
- Statistiques mensuelles et collection des découvertes
- Sauvegarde locale, export et import JSON
- Cache hors ligne via service worker

## Tester sur ordinateur
Ouvrir `index.html` dans un navigateur. Pour tester l'installation PWA et le mode hors ligne, servir le dossier via HTTPS ou localhost (par exemple `python3 -m http.server 8000`).

## Installer sur iPhone
1. Héberger le dossier sur un site HTTPS (GitHub Pages, Netlify ou autre).
2. Ouvrir l'adresse dans Safari sur l'iPhone.
3. Appuyer sur Partager, puis « Sur l'écran d'accueil ».
4. Ouvrir MY 2027 depuis l'icône créée.

## Données
Les données sont stockées dans `localStorage` sur l'appareil et le navigateur utilisés. Utiliser Paramètres > Exporter mes données pour créer une sauvegarde. L'export/import est prévu pour faciliter un transfert manuel.

## Personnalisation
- Couleurs : variables CSS au début de `styles.css`.
- Textes, onglets et champs : `app.js`.
- Nom et apparence installable : `manifest.webmanifest` et `icon.svg`.

Les semaines sont ancrées au lundi 4 janvier 2027 afin de proposer 52 périodes complètes de sept jours.
