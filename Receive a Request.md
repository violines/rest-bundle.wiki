Declare the type of your controller argument and you will receive your object populated with the content from your request. In the following Example Candy has the `@HttpApi` annotation.

```php
/**
 * @Route("/create_order", methods={"POST"}, name="create_order")
 */
public function createOrder(Order $order): Ok
{
    // write implementation

    return Ok::new();
}
```

## Array of objects
To get an array of objects from an array in your request, define the parameter with the type declaration as veriadic. Be aware, that this argument needs to be the last argument, because PHP just supports the last argument to be veriadic. For reference see [RFC: variadic functions - Syntactic restrictions](https://wiki.php.net/rfc/variadics#syntactic_restrictions)

```php
/**
 * @Route("/create_orders", methods={"POST"}, name="create_orders")
 */
public function createOrders(Order ...$orders): Ok
{
    // write implementation

    return Ok::new();
}
```

## Modify Serializer Context
Symfony's SerializerInterface gives the possibility to provide a context array. Using the Argument Value Resolvers from TerryApi you can use the TerryApiBundle\Serialize\DeserializeEvent to provide this context. If you want for example throw an exception if a property is in your json, xml, etc what is not in your target object, you can register a subscriber like:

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