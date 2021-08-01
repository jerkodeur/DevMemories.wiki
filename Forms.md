[Options des champs de formulaire](https://symfony.com/doc/current/reference/forms/types/form.html) | 
[Symfony Forms documentation](https://symfony.com/doc/current/forms.html) |
[Liste des champs type](https://symfony.com/doc/current/reference/forms/types.html)

## [Validations](https://symfony.com/doc/current/forms.html)
[Intercepter les erreurs](https://symfony.com/doc/current/validation.html#using-the-validator-service) | 
[Les différentes contraintes](https://symfony.com/doc/current/validation.html#constraints) | 
[Gérer plusieurs niveaux d'erreurs](https://symfony.com/doc/current/validation/severity.html) | 

### Activer le validator
```php
# config/packages/framework.yaml

framework:
    validation: { enabled: true }
    # OU si vous computer utiliser les annotations pour configurer la validation
    validation: { enable_annotations: true }
```
### Définir des contraintes à un champ de formulaire 
#### Directement dans l'entité
```php
use Symfony\Component\Validator\Constraints as Assert;

#[Assert\Length(min: 3)]
#[Assert\NotBlank] # Ne doit pas être nul
#[Assert\Type(\DateTime::class)] # doit respecter le format de la date

#[Assert\Type(
   type: 'integer',
   message: 'The value {{ value }} is not a valid {{ type }}.',
)]
```

#### [Dans la classe de formulaire](https://symfony.com/doc/current/validation.html#constraints-in-form-classes)
```php
public function buildForm(FormBuilderInterface $builder, array $options)
{
    $builder
        ->add('myField', TextType::class, [
            'required' => true,
            'constraints' => [new Length(['min' => 3])],
        ])
    ;
}
```