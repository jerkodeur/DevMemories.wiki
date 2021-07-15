# Configuration du projet
### Installation du projet en local avec Symfony
```sh
# Vérification des vulnérabilités
symfony check:security

# Vérification des pré-requis
composer require symfony/requirements-checker

# Création du nouveau projet
symfony new devMemories --version=5.3

# Activer TLS
symfony server:ca:install
```
- Création d'une branche dev et d'une branche de configuration
- Création des dossiers nécessaires
- Création d'un fichier .env.local
- Informer le Readme avec les instructions pour installer le projet
#### Compléter le .gitignore
- ajouter .vscode
### Mise en place du dépôt Github
- Création du dépôt
- Mise en place d'issues et de milestones
- Connecter le dépôt local avec le dépôt distant
### Installation des différentes dépendances
#### Installation de WebPack encore
[Configurer Encore](https://symfony.com/doc/current/frontend/encore/simple-example.html) - 
[Activer le SCSS](https://symfony.com/doc/current/frontend/encore/css-preprocessors.html) - 
[PostCss](https://symfony.com/doc/current/frontend/encore/postcss.html) - 
[Installer et configurer boostrap](https://symfony.com/doc/current/frontend/encore/bootstrap.html)
```sh 
# Installation de webpack-encore
composer require symfony/webpack-encore-bundle

# Installation de yarn si nécessaire

# Installation de SASS
yarn add sass-loader@^12.0.0 sass --dev

# installation de bootstrap
yarn add bootstrap@next

# installation de Jquery, popperjs
# jQuery is only required in versions prior to Bootstrap 5
 yarn add jquery @popperjs/core --dev

# installation de postCss
yarn add postcss-loader autoprefixer --dev
```
### Raccorder le dépôt local et distant
