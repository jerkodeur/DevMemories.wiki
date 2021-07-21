<a name="fixtures_install"></a>
[Documentation officielle](https://symfony.com/doc/current/bundles/DoctrineFixturesBundle/index.html)
## Installation
```sh
composer require --dev orm-fixtures
```
### Utilisation
[Injection de services](https://symfony.com/doc/current/bundles/DoctrineFixturesBundle/index.html#accessing-services-from-the-fixtures) | 
[Diviser des fixtures en plusieurs fichiers](https://symfony.com/doc/current/bundles/DoctrineFixturesBundle/index.html#splitting-fixtures-into-separate-files) | 
[Définir l'ordre de chargement des fixtures](https://symfony.com/doc/current/bundles/DoctrineFixturesBundle/index.html#loading-the-fixture-files-in-order) | 
[N'exécuter que certaines fixtures](https://symfony.com/doc/current/bundles/DoctrineFixturesBundle/index.html#fixture-groups-only-executing-some-fixtures)
```sh
// src/DataFixtures/AppFixtures.php
namespace App\DataFixtures;

use App\Entity\Product;
use Doctrine\Bundle\FixturesBundle\Fixture;
use Doctrine\Persistence\ObjectManager;

class AppFixtures extends Fixture
{
    public function load(ObjectManager $manager)
    {
        // create 20 products! Bam!
        for ($i = 0; $i < 20; $i++) {
            $product = new Product();
            $product->setName('product '.$i);
            $product->setPrice(mt_rand(10, 100));
            $manager->persist($product);
        }

        $manager->flush();
    }
}
```

<a name="fixtures_load"></a>
### Charger les fixtures
```sh
php bin/console doctrine:fixtures:load
php bin/console doctrine:fixtures:load -n                      # Ne demande pas de confirmation 
php bin/console doctrine:fixtures:load --append                # N'ajoute queue les données manquantes
php bin/console doctrine:fixtures:load --group <fixtures>      # Ne charge que les fixtures sélectionnées
php bin/console doctrine:fixtures:load --purge-with-truncate   # Réinitialize les ids à 0
php bin/console doctrine:fixtures:load --help                  # Voir toutes les options
```
## Installation du bundle Faker 
> `Création de fausses données pour peupler la bdd` 

[Utilisation de Faker](bundles#faker)

```sh
composer require fzaninotto/faker --dev
```