## Handling a Struct
Declare the type of your controller argument and you will receive an object of that struct populated with the content from your request.

```php
/**
 * @Route("/candy", methods={"POST"}, name="terry_api_candy_save")
 */
public function candySave(Candy $candy): Ok
{
    // do business logic with Candy

    return Ok::create();
}
```

## Handling Array
To get an array of struct from an array in your request, define the parameter with the type declaration as veriadic. Be aware, that your struct's argument needs to be the last argument, because PHP just supports the last argument to be veriadic. For reference see [RFC: variadic functions - Syntactic restrictions](https://wiki.php.net/rfc/variadics#syntactic_restrictions)

```php
/**
 * @Route("/candies", methods={"POST"}, name="terry_api_candies_save")
 */
public function candiesSave(Candy ...$candies): Ok
{
    // do business logic with Candy[]

    return Ok::create();
}
```