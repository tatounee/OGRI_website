# Site de l'Organisation des Golems inclusifs

Site statique d'une seule page (`index.html`) présentant les statuts de l'association.
Aucune dépendance, aucun build : il suffit de servir le fichier avec nginx.

## Installation avec nginx

Exemples donnés pour Debian/Ubuntu. Adapter le nom de domaine (`golems.example.org`) à votre cas.

### 1. Installer nginx

```sh
sudo apt update
sudo apt install nginx
```

### 2. Copier le site

```sh
sudo mkdir -p /var/www/orgi
sudo cp index.html /var/www/orgi/
sudo chown -R www-data:www-data /var/www/orgi
```

> Seul `index.html` est nécessaire. Ne pas copier `status_signed.pdf` dans le
> dossier web sauf si vous voulez publier les signatures.

### 3. Configurer nginx

Créer `/etc/nginx/sites-available/orgi` :

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name golems.example.org;

    root /var/www/orgi;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Activer le site et recharger nginx :

```sh
sudo ln -s /etc/nginx/sites-available/orgi /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

## Mise à jour

Après modification de `index.html` :

```sh
sudo cp index.html /var/www/orgi/
```

Pas besoin de recharger nginx pour un simple changement de fichier.
