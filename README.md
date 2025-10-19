# 🧱 Base Laravel – Guide de Réutilisation

Ce dépôt sert de **base de démarrage rapide** pour mes futurs projets Laravel.  
⚠️ **Ne pas modifier directement ce dépôt pour un nouveau projet.**  
Suivre les étapes ci-dessous pour créer un nouveau projet propre à partir de cette base.

---

## 🚀 Étapes pour créer un nouveau projet

### 1️⃣ Cloner la base dans un nouveau dossier

Remplacer `nom-du-projet` par le nom souhaité :

```bash
git clone https://github.com/TON-USERNAME/base-laravel.git nom-du-projet
cd nom-du-projet
```

2️⃣ Supprimer le dossier .git pour couper le lien avec la base
rmdir .git -r -force
👉 Cela permet d’avoir un nouveau projet indépendant, sans modifier la base.

3️⃣ Initialiser un nouveau dépôt Git
git init
git add .
git commit -m "Initialisation du projet"

4️⃣ Créer un nouveau dépôt GitHub pour ce projet

Aller sur https://github.com/new

Donner un nom au dépôt (ex. nom-du-projet)

Créer le dépôt vide (ne pas cocher README)

5️⃣ Lier le projet local au nouveau dépôt GitHub
git branch -M main
git remote add origin https://github.com/TON-USERNAME/nom-du-projet.git
git push -u origin main

6️⃣ Installer les dépendances Laravel
composer install
cp .env.example .env
php artisan key:generate

Configurer ensuite le fichier .env (base de données Supabase, etc.).

Exemple de .env :

APP_LOCALE=en
APP_FALLBACK_LOCALE=en
APP_FAKER_LOCALE=en_US

APP_MAINTENANCE_DRIVER=file

# APP_MAINTENANCE_STORE=database

PHP_CLI_SERVER_WORKERS=4

BCRYPT_ROUNDS=12

LOG_CHANNEL=stack
LOG_STACK=single
LOG_DEPRECATIONS_CHANNEL=null
LOG_LEVEL=debug

DB_CONNECTION=pgsql

# DB_HOST=127.0.0.1

# DB_PORT=3306

# DB_DATABASE=laravel

# DB_USERNAME=root

# DB_PASSWORD=

DB_URL=

SESSION_DRIVER=database
SESSION_LIFETIME=120
SESSION_ENCRYPT=false
SESSION_PATH=/
SESSION_DOMAIN=null

BROADCAST_CONNECTION=log
FILESYSTEM_DISK=local
QUEUE_CONNECTION=database

CACHE_STORE=database

# CACHE_PREFIX=
