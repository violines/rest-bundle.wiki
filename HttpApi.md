## Class
Create a PHP class and add the `#[HttpApi]` Attribute. ViolinesRestBundle relies on the symfony serializer. Therefore you can use any of it's supported ways to create or read from your objects, including __construct for immutable objects, public properties or setter/getters. For PHP 7.4 install doctrine/annotations and use `@HttpApi` as Annotation.

```php
#[Violines\RestBundle\HttpApi\HttpApi]
class Order
{
    public $amount;
    public $articles;
}
```

## Properties

### Annotations
The Bundle integrates the symfony/serializer and symfony/validator. Therefore the regular attributes (or annotations) and other possibilites, like e.g. implementing custom normalizers can be applied.

```php
#[Violines\RestBundle\HttpApi\HttpApi]
class Order
{
    /**
     * @var int
     */
    #[Serializer\Annotation\SerializedName("amount")]
    #[Assert\Positive]
    public $amount;

    /**
     * @var Article[]
     */
    #[Serializer\Annotation\SerializedName("articles")]
    #[Assert\Valid]
    public $articles;
}
```
## Helpful ressources 
* [Docs Serializer](https://symfony.com/doc/current/components/serializer.html)
* [Docs Validator](https://symfony.com/doc/current/validation.html)


