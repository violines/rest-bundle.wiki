## Class
Create a PHP class and add `@HttpApi` Annotation. Violines\RestBundle relies on the symfony serializer. Therefore you can use any of it's supported ways to create or read from your objects, including constructor (immutable), public properties, setter-/getter.

```php
/**
 * @Violines\RestBundle\HttpApi\HttpApi
 */
class Order
{
    public $amount;
    public $articles;
}
```

## Properties

### Annotations
Violines\RestBundle relies on the symfony/serializer and symfony/validator. Therefore the regular annotations (or other configuration possibilites) can be applied.

```php
/**
 * @Violines\RestBundle\HttpApi\HttpApi
 */
class Order
{
    /**
     * @var int
     * @Serializer\Annotation\SerializedName("amount")
     * @Assert\Positive
     */
    public $amount;

    /**
     * @var Article[]
     * @Serializer\Annotation\SerializedName("articles")
     * @Assert\Valid
     */
    public $articles;
}
```
## Helpful ressources 
* [Docs Serializer](https://symfony.com/doc/current/components/serializer.html)
* [Docs Validator](https://symfony.com/doc/current/validation.html)


