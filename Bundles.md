<a name="faker"></a>
####  - Faker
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

### doctrine-extensions-bundle
[[Documentation officielle](https://github.com/doctrine-extensions/DoctrineExtensions/tree/v2.4.x/doc)]
#### Installation
```sh
composer require stof/doctrine-extensions-bundle
```
#### Slug
```sh
# Entity
use Gedmo\Mapping\Annotation as Gedmo;

/**
 * @Gedmo\Slug(fields={"title", "created"}, style="camel", separator="_", updatable=false, unique=false, dateFormat="d/m/Y H-i-s")
 * @Doctrine\ORM\Mapping\Column(length=128, unique=true)
 */
private $slug;
```