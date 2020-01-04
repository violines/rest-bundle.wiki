## Expecting a Struct
If you want to configure your controller to receive a stringified representation (e.g. a JSON-string) which should be deserialized by TerryApiBundle to a Struct, you need to declare the type of one of its arguments to be that Struct what you expect.

```php
/**
 * @Route("/candy/save", methods={"POST"}, name="candy_save")
 */
public function candySave(CandyStruct $candy)
{
    // do something
}
```

## Handling Array
If you expect to get an array of structs, you need to you use a veriadic parameter as function argument of your controller. Be aware, that your struct's argument needs to be the last argument, because PHP just supports the last argument to be veriadic. For reference see [RFC: variadic functions - Syntactic restrictions](https://wiki.php.net/rfc/variadics#syntactic_restrictions)

```php
/**
 * @Route("/candies/save", methods={"POST"}, name="candies_save")
 */
public function candiesSave(CandyStruct ...$candy)
{
    // do something
}
```