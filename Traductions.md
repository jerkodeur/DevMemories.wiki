<a name="top"></a>

[Documentation officielle](https://symfony.com/doc/current/translation.html) | 
[Installation et configuration d'un fournisseur tiers](https://symfony.com/doc/current/translation.html#installing-and-configuring-a-third-party-provider)

# Sommaire
- [Installation et configuration](#install)
- [Utilisation basique](#usage)
- [Création du dictionnaire de traduction](#dictionnaire)
- [Traduction dans les modèles](#template)
- [Extraction du contenu de la traduction et mise à jour automatique des catalogues](#extract)
<a name="install"><a/>

## Installation et configuration
```sh 
composer require symfony/translation 
```
> La commande précédente crée un fichier de configuration initial où vous pouvez définir les paramètres régionaux par défaut de l'application et le répertoire où se trouvent les fichiers de traduction:

```yaml
# config/packages/translation.yaml
framework:
    default_locale: 'en'
    translator:
        default_path: '%kernel.project_dir%/translations'
```

<a name="usage"></a>
## Utilisation basique
### Au niveau du contrôleur:
```php
// ...
use Symfony\Contracts\Translation\TranslatorInterface;

public function index(TranslatorInterface $translator)
{
    $translated = $translator->trans('Symfony is great');

    // ...
}
```
[⬆️ Haut de la page](#top)

<a name="dictionnaire"></a>
## Création du dictionnaire de traduction
- [Utilisation de messages réels ou de mots clés](https://symfony.com/doc/current/translation.html#using-real-or-keyword-messages) 
- [Le processus de traduction](https://symfony.com/doc/current/translation.html#the-translation-process)
- [Comment traduire des messages à l'aide de l'ICU MessageFormat](https://symfony.com/doc/current/translation/message_format.html)

Lorsque ce code est exécuté, Symfony tentera de traduire le message « Symfony is great » en fonction des paramètres régionaux de l'utilisateur. Pour que cela fonctionne, vous devez indiquer à Symfony comment traduire le message via une 'ressource de traduction', qui est généralement un fichier contenant une collection de traductions pour un paramètre régional donné.  
Ce « dictionnaire » de traductions peut être créé sous plusieurs formats différents : 
### yaml
`translations/messages.fr.yaml`
```yaml
# Messages réels:
Symfony is great: J'aime Symfony

# Mots clés:
symfony:
    is:
        # id is symfony.is.great
        great: Symfony is great
        # id is symfony.is.amazing
        amazing: Symfony is amazing
    has:
        # id is symfony.has.bundles
        bundles: Symfony has bundles
user:
    # id is user.login
    login: Login
```
### php
`translations/messages.fr.php`
```php
# Messages réels
return [
    'Symfony is great' => "J'aime Symfony",
];

# Mots clés:
[
    'symfony' => [
        'is' => [
            // id is symfony.is.great
            'great'   => 'Symfony is great',
            // id is symfony.is.amazing
            'amazing' => 'Symfony is amazing',
        ],
        'has' => [
            // id is symfony.has.bundles
            'bundles' => 'Symfony has bundles',
        ],
    ],
    'user' => [
        // id is user.login
        'login' => 'Login',
    ],
];
```
[⬆️ Haut de la page](#top)

<a name="template"></a>
## Traduction dans les modèles
- [Documentation officielle](https://symfony.com/doc/current/translation.html#using-twig-filters)
```twig
{% trans %}Hello %name%{% endtrans %}

{% trans with {'%name%': 'Fabien'} from 'app' %}Hello %name%{% endtrans %}

{% trans with {'%name%': 'Fabien'} from 'app' into 'fr' %}Hello %name%{% endtrans %}

{{ message|trans }}

{{ message|trans({'%name%': 'Fabien'}, 'app') }}
```
[⬆️ Haut de la page](#top)

<a name="extract"></a>
## Extraction du contenu de la traduction et mise à jour automatique des catalogues
- [Documentation officielle](https://symfony.com/doc/current/translation.html#extracting-translation-contents-and-updating-catalogs-automatically)
```sh
# Voir tous les messages devant être traduits en Français
php bin/console translation:update --dump-messages fr

# Mise à jour des traductions encore non effectuées pour la locale fr 
php bin/console translation:update --force fr

# Voir toutes les options de traductions possibles
php bin/console translation:update --help
```
[⬆️ Haut de la page](#top)