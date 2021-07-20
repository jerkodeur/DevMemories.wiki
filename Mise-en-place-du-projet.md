<a name="top"></a>
# Mise en place du projet
> ### Sommaire
> - [Installation du projet en local avec Symfony](#symfony_new_project)  
> - [Mise en place du dépôt Github](#github_create)  
> - [Installation des différentes dépendances](#dependencies_install)  
>     - [composer](#composer_install)  
>     - [yarn](#yarn_install)  
>     - [Webpack](#webpack_encore_install)  
>         - [SASS](#webpack_sass_install)
>         - [bootstrap](#webpack_bootstrap_install)  
>         - [jquery / popperJs](#webpack_jquery_install)
>         - [postCSS](#webpack_postcss_install)  


##<a name="symfony_new_project"></a> Installation du projet en local avec Symfony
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
## <a name="github_create"></a>Mise en place du dépôt Github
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
## <a name="dependencies_install"></a>Installation des différentes dépendances
### <a name="webpack_encore_install"></a> Installation de WebPack encore
[Configurer Encore](https://symfony.com/doc/current/frontend/encore/simple-example.html) - 
[Activer le SCSS](https://symfony.com/doc/current/frontend/encore/css-preprocessors.html) - 
[PostCss](https://symfony.com/doc/current/frontend/encore/postcss.html) - 
[Installer et configurer boostrap](https://symfony.com/doc/current/frontend/encore/bootstrap.html) - 
[Définir plusieurs configurations webpack](https://symfony.com/doc/current/frontend/encore/advanced-config.html) - 
[Compilez vos ressources avec Symfony Encore](http://iulianpopa.ro/symfony/2017/06/18/symfony-encore/)
```sh 
### Installation de webpack-encore
composer require symfony/webpack-encore-bundle
```

[⬆️ Haut de la page](#top)
### <a name="composer_install"></a> Installation de composer si nécessaire
#### Sur Windows
> [Site officiel](https://getcomposer.org/download/)
#### Sur Linux
```sh
# Installation de Composer
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('sha384', 'composer-setup.php') === '756890a4488ce9024fc62c56153228907f1545c228516cbf63f885e036d37e9a59d27d63f46af1d4d07ee0f76181c7d3') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php composer-setup.php
php -r "unlink('composer-setup.php');"

# Ajouter Composer dans le PATH
sudo mv composer.phar /usr/local/bin/composer
```
[⬆️ Haut de la page](#top)
### <a name="yarn_install"></a> Installation de yarn si nécessaire
> [Site officiel](https://yarnpkg.com/getting-started/install)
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

### <a name="webpack_sass_install"></a> Installation de SASS
```sh
yarn add sass-loader@^12.0.0 sass --dev

```

### <a name="webpack_bootstrap_install"></a> Installation de bootstrap
```sh
yarn add bootstrap@next
```

### <a name="webpack_jquery_install"></a> Installation de Jquery, popperjs
```sh
# jQuery is only required in versions prior to Bootstrap 5
 yarn add jquery @popperjs/core --dev
```

### <a name="webpack_postcss_install"></a> Installation de postCss
```sh
yarn add postcss-loader autoprefixer --dev
```
[⬆️ Haut de la page](#top)