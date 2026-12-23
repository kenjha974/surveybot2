# SurveyBot 2.0 — prototype PWA

## Contenu
- `index.html` : interface mobile, profil local, aide à préparer une question, suivi des gains.
- `manifest.webmanifest` : métadonnées d'installation PWA.
- `sw.js` : cache hors-ligne de base et service worker.
- `icon.svg` : icône.

## Tester
Ouvrir `index.html` dans un navigateur permet de tester l'interface et le stockage local. Certaines fonctions PWA (installation, service worker, notifications) exigent un hébergement HTTPS ou `localhost`.

## Installer sur Android
1. Héberger le contenu du dossier sur un site HTTPS.
2. Ouvrir l'adresse dans Chrome sur Android.
3. Menu ⋮ > « Installer l'application » ou « Ajouter à l'écran d'accueil » (le libellé dépend de Chrome).
4. Autoriser les notifications si souhaité.

## Limites importantes
Cette version ne se connecte pas aux plateformes, ne détecte pas les nouveaux sondages, n'envoie aucune réponse et ne génère aucun revenu. Les notifications de test ne sont pas des alertes de sondages. Les données de profil et de gains sont stockées dans le navigateur de cet appareil et peuvent être perdues si les données du site sont effacées.

## Prochaine étape technique
Pour les alertes automatiques, il faudra un serveur HTTPS, un mécanisme Web Push et des sources de disponibilité autorisées (API officielle, flux partenaire ou e-mails d'alerte). Ne pas contourner les protections ni automatiser les réponses lorsque les conditions des plateformes l'interdisent.
