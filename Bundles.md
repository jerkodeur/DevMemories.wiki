> Faker `Création de fausses données pour les fixtures`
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