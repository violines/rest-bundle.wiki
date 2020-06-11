Declare the type of your controller argument and you will receive your object populated with the content from your request. In the following Example Candy has the `@HTTPApi` annotation.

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

## Array of objects
To get an array of objects from an array in your request, define the parameter with the type declaration as veriadic. Be aware, that this argument needs to be the last argument, because PHP just supports the last argument to be veriadic. For reference see [RFC: variadic functions - Syntactic restrictions](https://wiki.php.net/rfc/variadics#syntactic_restrictions)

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

## Modify Serializer Context
Symfony's SerializerInterface gives the possibility to provide a context array. Using the Argument Value Resolvers from TerryApi you can use the TerryApiBundle\Event\DeserializeEvent to provide this context. If you want for example throw an exception if a property is in your json, xml, etc what is not in your target object, you can register a subscriber like:

```php
class DeserializeContextSubscriber implements EventSubscriberInterface
{
    public function onDeserialize($event)
    {
        $event->mergeToContext([AbstractNormalizer::ALLOW_EXTRA_ATTRIBUTES => false]);
    }

    public static function getSubscribedEvents()
    {
        return [
            DeserializeEvent::NAME => 'onDeserialize',
        ];
    }
}
```