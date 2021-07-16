<a name="top"></a>
# Configuration du projet
> ### Sommaire
> - [Installation du projet en local avec Symfony](#install_symfony)  
> - [Mise en place du dépôt Github](#github)  
> - [Installation des différentes dépendances](#dependencies)  
>     - [yarn](#yarn)  
>     - [Webpack](#webpack)  
>         - [SASS](#sass)
>         - [bootstrap](#bootstrap)  
>         - [jquery / popperJs](#jquery)
>         - [postCSS](#postcss)  


##<a name="install_symfony"></a> Installation du projet en local avec Symfony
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
- Création d'un fichier .env.local
- Informer le Readme avec les instructions pour installer le projet
#### Compléter le .gitignore
- ajouter .vscode  

[⬆️ Haut de la page](#top)
## <a name="github"></a>Mise en place du dépôt Github
- Création du dépôt
- Connecter le dépôt local avec le dépôt distant
```sh
# Création du Readme.md s'il n'est pas déjà existant
echo "# DevMemories" >> README.md
git add README.md
git commit -m "first commit"
# Modifie la branche master en main
git branch -M main
# Connecte le répertoire local au répertoire distant
git remote add origin git@github.com:jerkodeur/DevMemories.git
git push -u origin main

```

[⬆️ Haut de la page](#top)
## <a name="depencencies"></a>Installation des différentes dépendances
### <a name="webpack"></a> Installation de WebPack encore
[Configurer Encore](https://symfony.com/doc/current/frontend/encore/simple-example.html) - 
[Activer le SCSS](https://symfony.com/doc/current/frontend/encore/css-preprocessors.html) - 
[PostCss](https://symfony.com/doc/current/frontend/encore/postcss.html) - 
[Installer et configurer boostrap](https://symfony.com/doc/current/frontend/encore/bootstrap.html)
```sh 
### Installation de webpack-encore
composer require symfony/webpack-encore-bundle
```

[⬆️ Haut de la page](#top)
### <a name="yarn"></a> Installation de yarn si nécessaire
#### Sur Linux
```sh
# Installation via le dépôt officiel de Yarn
sudo curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
sudo sh -c "echo 'deb https://dl.yarnpkg.com/debian/ stable main' >> /etc/apt/sources.list"
sudo apt update

# Si Node.js est déjà présent sur la machine
sudo apt --no-install-recommends install yarn

# Sinon
sudo apt install yarn

# Vérification de la version de Yarn
yarn --version
```

### <a name="sass"></a> Installation de SASS
```sh
yarn add sass-loader@^12.0.0 sass --dev

```

### <a name="bootstrap"></a> Installation de bootstrap
```sh
yarn add bootstrap@next
```

### <a name="jquery"></a> Installation de Jquery, popperjs
```sh
# jQuery is only required in versions prior to Bootstrap 5
 yarn add jquery @popperjs/core --dev
```

### <a name="postcss"></a> Installation de postCss
```sh
yarn add postcss-loader autoprefixer --dev
```
[⬆️ Haut de la page](#top)