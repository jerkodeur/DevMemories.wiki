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

## doctrine-extensions-bundle
[Documentation officielle](https://github.com/doctrine-extensions/DoctrineExtensions/tree/v2.4.x/doc)
#### Installation
```sh
composer require stof/doctrine-extensions-bundle
```
### Slug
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

### Timestamp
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