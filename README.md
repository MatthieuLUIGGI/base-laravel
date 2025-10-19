# 🧱 Base Laravel — Guide de démarrage réutilisable

Ce dépôt est une base de démarrage rapide pour de nouveaux projets Laravel. Ne modifiez pas directement cette base pour un projet final : créez-en une copie et personnalisez-la.

Résumé rapide

-   Cloner cette base dans un dossier séparé
-   Supprimer l'historique Git de la base
-   Initialiser un nouveau dépôt et pousser vers votre nouveau repo GitHub
-   Installer les dépendances et configurer `.env`

---

## Prérequis

-   Git
-   PHP (compatible avec la version requise par Laravel dans `composer.json`)
-   Composer
-   Node.js & npm/yarn (pour les assets si nécessaire)
-   (Optionnel) Docker

## Étapes détaillées (Windows - PowerShell)

1. Cloner la base dans un nouveau dossier

Remplacez `mon-projet` par le nom souhaité :

```powershell
git clone https://github.com/TON-USERNAME/base-laravel.git mon-projet
cd 'mon-projet'
```

2. Supprimer l'historique Git de la base (détacher la copie)

```powershell
Remove-Item -Recurse -Force .git
```

3. Initialiser un nouveau dépôt Git local

```powershell
git init
git add .
git commit -m "Initialisation du projet à partir de base-laravel"
```

4. Créer le dépôt distant sur GitHub

-   Allez sur https://github.com/new et créez un nouveau dépôt (ne pas ajouter de README).

5. Lier le dépôt local au dépôt distant et pousser

Remplacez l'URL par celle de votre dépôt :

```powershell
git branch -M main
git remote add origin https://github.com/TON-USERNAME/mon-projet.git
git push -u origin main
```

6. Installer les dépendances PHP et préparer l'environnement

```powershell
composer install
Copy-Item .env.example .env
php artisan key:generate
```

7. Installer les dépendances front-end (si utilisées) et compiler les assets

```powershell
npm install
npm run build
```

8. Configurer `.env`

Éditez le fichier `.env` pour renseigner vos informations (base de données, mail, services externes, etc.).

Conseil : utilisez Supabase ou une base locale pour le développement et vérifiez `config/database.php`.

---

Raccourcis utiles

-   Lancer le serveur de développement : `php artisan serve`
-   Exécuter les migrations : `php artisan migrate`
-   Lancer les tests : `vendor\bin\phpunit` ou `php artisan test`

Notes et bonnes pratiques

-   Gardez cette base intacte, clonez-la pour chaque nouveau projet.
-   Pensez à modifier le nom d'application (`APP_NAME`) et les clés dans `.env`.
-   Ajoutez un fichier `.gitignore` adapté si vous en modifiez le contenu.

Si vous voulez, je peux :

-   Générer un script PowerShell d'initialisation pour automatiser ces étapes
-   Ajouter un template `LICENSE` et un `.gitignore` prêt à l'emploi
-   Adapter le README pour d'autres environnements (macOS / Linux)

---

Auteur : Vous pouvez personnaliser le champ auteur et les URL du dépôt selon vos besoins.
