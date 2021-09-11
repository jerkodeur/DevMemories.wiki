- [Gérer les requêtes HTTP](https://symfony.com/doc/current/components/http_foundation.html)
- [Accéder à la session](https://symfony.com/doc/current/components/http_foundation.html#accessing-the-session)
- [Header](https://symfony.com/doc/current/components/http_foundation.html#processing-http-headers)
- [Response](https://symfony.com/doc/current/components/http_foundation.html#response)
- [Cookies](https://symfony.com/doc/current/components/http_foundation.html#setting-cookies)
- [Transformer une requête à un autre controlleur](https://symfony.com/doc/current/controller/forwarding.html)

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
