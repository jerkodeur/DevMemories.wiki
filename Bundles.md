<a name="top"></a>
# Table des matières
- [ckeditor-bundle](#ckeditor) `Editeur WYSIWYG`
- [doctrine-extensions-bundle](#doctrineExtensionsBundle) `Nouvelles fonctionnalités pour Doctrine`
- [Faker](#faker) `Création de fausses données`
- [verify-email-bundle](#verifyEmail)

<a name="ckeditor"></a>
## CKEditor
[Installation](https://symfony.com/doc/current/bundles/FOSCKEditorBundle/installation.html) | [Premiers pas avec FOSCKEditorBundle](https://symfony.com/doc/current/bundles/FOSCKEditorBundle/index.html)
```sh
composer require friendsofsymfony/ckeditor-bundle
```
### Installation de ckeditor
- Avec la commande de bundle ```php bin/console ckeditor:install```
- [Avec Webpack Encore](https://symfony.com/doc/current/bundles/FOSCKEditorBundle/installation.html#using-webpack-encore)

[⬆️ Haut de la page](#top)

<a name="verifyEmail"></a>
## verify-email-bundle
[Documentatio nofficielle](https://github.com/SymfonyCasts/verify-email-bundle)
> Vous ne savez pas si vos utilisateurs ont une adresse e-mail valide? Le VerifyEmailBundle peut vous aider!
VerifyEmailBundle génère - et valide - une URL sécurisée et signée qui peut être envoyée par e-mail aux utilisateurs pour confirmer leur adresse e-mail. Il le fait sans avoir besoin de stockage, vous pouvez donc utiliser vos entités existantes avec des modifications mineures. 
> Ce pack fournit :
> - Un générateur pour créer une URL signée qui doit être envoyée par courrier électronique à l'utilisateur.
> - Un validateur d'URL signé.
> - Tranquillité d'esprit sachant que cela se fait sans divulguer l'adresse e-mail de l'utilisateur dans les journaux de votre serveur (en évitant les problèmes de PII).

```sh
composer require symfonycasts/verify-email-bundle
```

[⬆️ Haut de la page](#top)

<a name="faker"></a>
## Faker
[Documentation officielle](https://github.com/fzaninotto/Faker)
> `Création de fausses données pour les fixtures`
```sh
# Installer le bundle
composer require fzaninotto/faker --dev

# ColorFixtures
use Faker\Factory;
use Faker\Provider\color as fakerColor;

class ColorFixtures extends Fixture
{
    public function load(ObjectManager $manager)
    {
        $faker = Factory::create('fr_FR');

        for($i = 0; $i<50; $i++) {
            $color = new Color();
            $color->setCodeText(fakerColor::hexColor());
            $color->setCodeBg(fakerColor::hexColor());
            $manager->persist($color);
        }

        $manager->flush();
    }
}
```

[⬆️ Haut de la page](#top)

<a name="doctrineExtensionsBundle"></a>
## doctrine-extensions-bundle
[Documentation officielle](https://github.com/doctrine-extensions/DoctrineExtensions/tree/v2.4.x/doc) | [Documentation symfony](https://symfony.com/doc/current/bundles/StofDoctrineExtensionsBundle/index.html)

> Ce bundle permet l'intégration de DoctrineExtensions dans vos projets Symfony.
> Caractéristiques
> - Tree - cette extension automatise le processus de gestion de l'arborescence et ajoute des fonctions spécifiques à l'arborescence sur le référentiel.
> - Translatable - vous offre une solution très pratique pour traduire des enregistrements dans différentes langues. Facile à installer, plus facile à utiliser.
> - [Sluggable](#Sluggable) - urlise vos champs spécifiés en un seul slug unique
> - [Timestampable](#Timestampable) - met à jour les champs de date lors de la création, de la mise à jour et même du changement de propriété.
> - Blameable - met à jour les champs de chaîne ou d'association lors de la création, de la mise à jour et même du changement de propriété avec un nom d'utilisateur resp. Référence.
> - Loggable - permet de suivre les modifications et l'historique des objets, prend également en charge la gestion des versions.
> - Sortable - rend tout document ou entité triable
> - Translator  - manière explicite de gérer les traductions
> - Softdeleteable - permet de supprimer implicitement les enregistrements
> - Téléchargeable - fournit la gestion du téléchargement de fichiers dans les champs d'entité
> - Reference Integrity - fournit l'intégrité de référence pour MongoDB, prend en charge l'annulation et la restriction.
> Toutes ces extensions peuvent être imbriquées ensemble. Et la plupart n'utilisent déjà que des annotations sans exigence d'interface pour ne pas agréger l'entité elle-même et a mis en place une mise en cache appropriée pour les métadonnées.

#### Installation
```sh
composer require stof/doctrine-extensions-bundle
```
### Sluggable
```sh
# Entity
use Gedmo\Mapping\Annotation as Gedmo;

// Sluggable
/**
 * @Gedmo\Slug(fields={"title", "created"}, style="camel", separator="_", updatable=false, unique=false, dateFormat="d/m/Y H-i-s")
 * @Doctrine\ORM\Mapping\Column(length=128, unique=true)
 */
private $slug;
```

[⬆️ Haut de la page](#top)

### Timestampable
```sh
# Entity
use Gedmo\Mapping\Annotation as Gedmo;

/**
 * @ORM\Column(type="datetime_immutable")
 * @Gedmo\Timestampable(on="update")
 */
private $updated_at;

/**
 * @ORM\Column(type="datetime_immutable")
 * @Gedmo\Timestampable(on="create")
 */
private $created_at;

/**
 * On data change
 *
 * @var \DateTime $contentChanged
 *
 * @ODM\Date
 * @Gedmo\Timestampable(on="change", field={"title", "body"})
  */
private $contentChanged;


/**
 * With ManyToOne relation
 *
 * @ORM\ManyToOne(targetEntity="Type", inversedBy="articles")
 */
private $type;

/**
 * @var \DateTime $published
 *
 * @ORM\Column(type="datetime", nullable=true)
 * @Gedmo\Timestampable(on="change", field="type.title", value="Published")
 *
 * or for example
 * @Gedmo\Timestampable(on="change", field="type.title", value={"Published", "Closed"})
 */
private $published;
```

[⬆️ Haut de la page](#top)