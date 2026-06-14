# Blue Caravelle — Version en ligne

Build prêt à héberger. Aucun mot de passe ni outil de prévisualisation dans le code.

## Structure des fichiers

```
index.html          ← point d'entrée unique
styles.css          ← feuille de style
db.js               ← couche de données (API ou repli localStorage)
app.jsx             ← routeur principal
pages.jsx           ← pages publiques (accueil, chambres, restaurant…)
admin.jsx           ← back-office administrateur
ui.jsx              ← composants partagés
roles.jsx           ← gestion des rôles et permissions
ops.jsx             ← opérations (planning, housekeeping)
folio.jsx           ← folio client
crm.jsx             ← gestion clients
revenue.jsx         ← module revenus
booking_docs.jsx    ← documents de réservation
siteadmin.jsx       ← pilotage du site (super admin)
assets/             ← logos, photos de plats, favicon
```

## Hébergement statique

Uploadez **l'intégralité de ce dossier** sur n'importe quel hébergeur statique :

- **Netlify** : glissez-déposez le dossier sur app.netlify.com/drop
- **Vercel** : `vercel deploy --prod`
- **GitHub Pages** : push sur une branche `gh-pages`
- **Hébergement cPanel** : uploadez via FTP dans `public_html/`
- **Firebase Hosting** : `firebase deploy`

> Routage par hash (`#/`) — aucune configuration serveur requise.

## Connexion au backend (recommandé en production)

Par défaut, les données vivent dans le `localStorage` du navigateur (mode démo).
Pour une persistance centralisée et une authentification sécurisée (JWT + bcrypt) :

1. Déployez le dossier `server/` sur Render, Railway ou un VPS.
2. Dans `index.html`, renseignez l'URL de l'API et retirez les balises de commentaire :
   ```html
   <script>window.BLEU_API = "https://api.votre-domaine.ci";</script>
   ```

Une fois le backend connecté, le **premier accès** à `#/admin` propose la création
du compte super administrateur (aucun identifiant n'est stocké dans le code).

## Accès administrateur

- URL : `votresite.com/#/admin`
- Les comptes et mots de passe sont gérés par le backend, jamais dans le code source.
