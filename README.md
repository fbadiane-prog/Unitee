# UNIT-EE - Application React + Node.js

Ce projet est maintenant une application web sans runtime PHP.

La partie visible du site est faite avec React/Vite. Le backend est fait avec Node.js et expose les routes API, sert le build React en production locale, et communique avec MySQL.

## Architecture

```text
backend/
  src/
    server.js                 # entree Node principale
    routes/                   # declaration des routes API
    controllers/              # adaptation HTTP vers services
    services/                 # logique metier, MySQL, email, fichiers statiques
    validators/               # validation des donnees entrantes
    utils/                    # helpers HTTP, rate-limit, erreurs

frontend/
  src/
    App.jsx                   # router React simple
    api/                      # client API centralise
    components/               # composants reutilisables
    pages/                    # pages publiques et admin
    utils/                    # assets, formulaires, routes

database/
  schema.sql                  # structure MySQL compatible phpMyAdmin
  seed.sql                    # donnees initiales du site

Logo/
  images publiques utilisees par React et par les contenus MySQL
```

## Lancer le projet en local

Construire React :

```bash
cd frontend
npm run build
```

Lancer Node :

```bash
cd ../backend
npm run start
```

URL principale :

```text
http://localhost:3001
```

Admin :

```text
http://localhost:3001/admin
```

API de verification :

```text
http://localhost:3001/api/health
```

## Developpement frontend

Pour travailler avec le serveur Vite :

```bash
cd frontend
npm run dev
```

Vite proxy les appels `/api` vers le backend Node local.

## Variables d'environnement

Les vrais secrets ne doivent jamais etre mis dans le code.

Backend :

```text
backend/.env
```

Exemple :

```text
backend/.env.example
```

Frontend :

```text
frontend/.env
```

Exemple :

```text
frontend/.env.example
```

## Securite deja en place

- Validation des donnees formulaire cote backend.
- Limites de taille de payload selon les routes.
- Rate limit pour login admin, admin, contact, devis et newsletter.
- Headers de securite HTTP centralises.
- CORS configure par variable d'environnement.
- Upload admin limite aux images et au dossier public `Logo/`.
- Protection anti-spam simple cote formulaires.
- Les erreurs API renvoient un `requestId` pour faciliter le diagnostic.

## Compatibilite anciennes URLs

Les anciennes URLs publiques en `.php` peuvent encore ouvrir React pour ne pas casser les liens deja partages.

Important : aucun fichier PHP n'est servi ou execute. C'est seulement un alias vers l'application React.

## Notes pour la suite

- Ne pas remettre de logique PHP dans ce projet.
- Ne pas versionner `.env`, logs ou exports contenant des donnees client.
- Garder IONOS/VPS et SMTP reel pour la derniere etape de deploiement.
- Tester apres chaque changement : build React, serveur Node, pages publiques, admin, formulaires.
