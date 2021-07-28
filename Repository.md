[Doctrine ORM](https://symfony.com/doc/current/doctrine.html) | [Documentation officielle](https://www.doctrine-project.org/projects/doctrine-orm/en/current/reference/query-builder.html)
[Utiliser le Repository](https://symfony.com/doc/current/doctrine.html#querying-for-objects-the-repository) | 

<a name="query_builder"></a>
## Le query builder
[Utiliser le query Builder](https://symfony.com/doc/current/doctrine.html#querying-with-the-query-builder) |
> Doctrine fournit également un générateur de requêtes, une manière orientée objet d'écrire des requêtes. Il est recommandé de l'utiliser lorsque les requêtes sont construites dynamiquement

```php
 public function findDuplicateCategories(string $label, int $cat_id, int $user_id, null|int $parent_id): array
    {
        return $this->createQueryBuilder('c')
        // ...
        ->where('c.label = :label_id')
        ->andWhere('c.user = :user_id')
        // Différent de
        ->andWhere('c.id != :cat_id')
        // Utilisation de Expr pour aider à la création d'expression
        ->andWhere(
            new Expr\Orx([
                // Est Null
                "c.parent IS NULL",
                "c.parent = :parent_id",
            ])
        )
        ->setParameter('user_id', $user_id)
        // ...
        ->getQuery()
        ->getResult();
    }
```