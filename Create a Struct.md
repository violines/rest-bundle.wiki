## Class
TerryApiBundle uses a special kind of object as a PHP representation of the request or response body, which is named Struct. This is a php class with the annotation `@Struct`.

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
Because internally TerryApiBundle relies on the symfony/serializer as well as the symfony/validator, each property can be annotated the same way as those libraries expect. So you can make use of powerful functionality like `@SerializedName` or `@Assert`. 

### Typed Properties
It is recommendet to use `@var` annotations in favor over typed properties in Structs. Through the natur of HTTP being a text-based protocoll, the request and response hold strings (usually a JSON-string) and therefore in this particular step, the weak typed nature of PHP is a great benefit: someone can send the wrong type to your API, then the serializer is able to deserialize, PHP infers its type and then the validator checks wheater the type is right or wrong and inform the API-consumer about wrong send values.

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
     * @SerializedName("weight")
     * @Assert\Type("int")
     * @Assert\Positive
     */
    public $weight;

    /**
     * @var string
     * @SerializedName("name")
     * @Assert\Type("string")
     */
    public $name;

    /**
     * @var Rating[]
     * @SerializedName("ratings")
     * @Assert\Type("array<Rating>")
     */
    public $ratings;
}
```
## Helpful ressources 
* [Docs Serializer](https://symfony.com/doc/current/components/serializer.html)
* [Docs Validator](https://symfony.com/doc/current/validation.html)