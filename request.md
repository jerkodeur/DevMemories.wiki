## Request
[Documentation symfony](https://symfony.com/doc/current/components/http_foundation.html#request)
### attributes  
[Documentation symfony](https://symfony.com/doc/current/components/http_foundation.html#accessing-request-data)  

__Permet d'ajouter des paramêtres à la requête courante__
```php
$variables = [
  'firstName' => 'Jérôme', 
  'lastName' => 'Potié'
]

// Ajout de nouveaux attributs à la request
$request->attributes->add($variables);
$request->attributes->set('age', 25);

// Extraire un attribut de la request
$firsName = $request->attributes->get('firstName'); 

// Récupérer un tableau avec tous les attributs
$attributes = $request->attributes->all();
```
