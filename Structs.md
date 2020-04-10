## Class
A struct is a php class with the annotation `@Struct`.

```php
/**
 * @Struct
 */
class Candy
{
}
```

## Properties

### Annotations
TerryApiBundle relies on the symfony/serializer and symfony/validator. Therefore the regular annotations (or other configuration possibilites) can be applied.

### Typed Properties
It is recommendet to use `@var` annotations in favor over typed properties in structs. This is mostly because before validation your request's body must be deserialized. If you use typed properties, you will get type errors from the serializer before the validator even can handle the requests content.

### public vs private
It is recommendet to use public access inside structs. The symfony/serializer can also work with private properties + setter/getter functions. But the intention of a struct is not to be a value object used inside your business logic or an entity. It rather part of the application logic and therefore factories or factorymethods should exist to create your internal models/entities from structs.

```php
/**
 * @Struct
 */
class Candy
{
    /**
     * @var int
     * @Serializer\Annotation\SerializedName("weight")
     * @Assert\Positive
     */
    public $weight;

    /**
     * @var string
     * @Serializer\Annotation\SerializedName("name")
     * @Assert\Type("string")
     */
    public $name;

    /**
     * @var Rating[]
     * @Serializer\Annotation\SerializedName("ratings")
     * @Assert\Valid
     */
    public $ratings;
}
```
## Helpful ressources 
* [Docs Serializer](https://symfony.com/doc/current/components/serializer.html)
* [Docs Validator](https://symfony.com/doc/current/validation.html)


