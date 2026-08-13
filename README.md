# Ayoub EL ANDALOUSSI — Portfolio

Portfolio statique prêt à être hébergé.

## Fichiers

- `index.html` — page complète
- `styles.css` — design responsive
- `script.js` — navigation mobile, animations et barre de progression
- `assets/cv.pdf` — place ton CV PDF ici

## Déploiement

### Nginx

Copier le contenu du dossier vers le répertoire web, par exemple :

```bash
sudo mkdir -p /var/www/ayoub-portfolio
sudo cp -r . /var/www/ayoub-portfolio/
```

Puis configurer Nginx avec :

```nginx
server {
    listen 80;
    server_name ton-domaine.com www.ton-domaine.com;

    root /var/www/ayoub-portfolio;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

Le site ne nécessite ni Node.js ni base de données.
