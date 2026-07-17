# Mode React + Node.js uniquement

Le projet fonctionne maintenant sans serveur PHP.

Node.js sert :

- l'API `/api/*` ;
- le frontend React builde ;
- l'admin React `/admin` ;
- les assets publics du dossier `Logo/` ;
- les anciennes URLs `.php` comme alias vers React, sans executer PHP.

## Lancer le projet complet

Depuis la racine du projet :

```bash
cd frontend
npm run build
```

Puis :

```bash
cd ../backend
npm run start
```

URL principale :

```text
http://localhost:3001
```

Admin React :

```text
http://localhost:3001/admin
```

API :

```text
http://localhost:3001/api/health
```

## Important

- IONOS/VPS n'est pas modifie dans cette etape.
- La configuration SMTP reelle n'est pas modifiee.
- Les fichiers PHP historiques ont ete retires du runtime projet.
- Les liens historiques `.php` restent compatibles uniquement par routage React.
