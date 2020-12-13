ViolinesRestBundle can transform the body of your request (json, xml) or the query-string `?filter_name=Chocolate&filter_price_from=100` into an object. Declare the type of your controller argument and you will receive your object populated with the content from your request. The `requestInfoSource` you specify with the `#[HttpApi(requestInfoSource: HttpApi::BODY)]` attribute.

```php
#[Route('/order/create', methods: ['POST'], name:'create_order']
public function createOrder(Order $order): Ok
{
    // write implementation

    return Ok::new();
}
```

## Body (default)
To populate the object by the request body, you can specify HttpApi config `requestInfoSource=HttpApi::Body` or leave it out as it is the defaut:

```php
#[HttpApi(requestInfoSource: HttpApi::BODY)] 
final class Order
{
}
```

## Query String
To populate the object by the query string, you need to specify `requestInfoSource=HttpApi::QUERY_STRING`. Because the denormalizer from symfony/serializer is used you can also rely on annotations like `@SerializedName`.

```php
#[HttpApi(requestInfoSource: HttpApi::QUERY_STRING)] 
final class Order
{
}
```

## Array of objects
To get an array of objects from an array in your request body, define the parameter with the type declaration as veriadic. This only works for `requestInfoSource=HttpApi::BODY`. Be aware, that this argument needs to be the last argument, because PHP just supports the last argument to be veriadic. For reference see [RFC: variadic functions - Syntactic restrictions](https://wiki.php.net/rfc/variadics#syntactic_restrictions)

```php
#[Route('/orders/create', methods: ['POST'], name:'create_orders']
public function createOrders(Order ...$orders): Ok
{
    // write implementation

    return Ok::new();
}
```

## Modify Serializer Context
Symfony's SerializerInterface gives the possibility to provide a context array. Using the Argument Value Resolvers from TerryApi you can use the Violines\RestBundle\Serialize\DeserializeEvent to provide this context. If you want for example throw an exception if a property is in your json, xml, etc what is not in your target object, you can register a subscriber like:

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