If you return an instance of an object with `#[HttpApi]` or `@HttpApi` from a controller violines/rest-bundle will transform this into a Symfony Response object:
```php
#[Route('/order/{id}', methods: ['GET'], name:'find_order']
public function findOrder(int $id): Order
{
    // get your object

    return $order;
}

#[Violines\RestBundle\HttpApi\HttpApi]
class Order
{
    public $amount;
    public $articles;
}
```

## Array of Objects
To return an array, you need to return an array of objects with the `@HttpApi` annotation.

```php
/**
 * @return Order[]
 */
#[Route('/orders', methods: ['GET'], name:'find_orders']
public function findOrders(): array
{
    // get your objects
    
    return $orders;
}
```

## Modify Serializer Context
Symfony's SerializerInterface gives the possibility to provide a context array. Using the Response Listener from TerryApi you can use the Violines\RestBundle\Serialize\SerializeEvent to provide this context. If you want for example hide `null` values in your responses, you can register a subscriber like:

```php
class SerializeContextSubscriber implements EventSubscriberInterface
{
    public function onSerialize(SerializeEvent $event)
    {
        $event->mergeToContext([AbstractObjectNormalizer::SKIP_NULL_VALUES => true]);
    }

    public static function getSubscribedEvents()
    {
        return [
            SerializeEvent::NAME => 'onSerialize',
        ];
    }
}
```

## Handling of special cases
If you do not return objects with `@HttpApi` annotation the logic creating a response for you will be skipped. So you can use your own listeners or create the Response manually in the controller. This is for example necessary to handle binaries, where Violines\RestBundle does not have any implementation yet.

## Add Headers to Response
If you need to manipulate the headers (or other data of the Response) be aware, that you can register listeners or subscribers to `kernel.view` after terry api's `violines_rest.response.response_listener` where you are still able to modify the response before the delivery to the client.