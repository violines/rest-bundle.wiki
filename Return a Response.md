## Return an instance of a Struct
By returning an instance of a struct, TerryApiBundle will be able to transform this into a Symfony Response object.

```php
/**
 * @Route("/candy/{id}", methods={"GET"}, name="candy_detail")
 */
public function candyDetail(int $id): Candy
{
    return new Candy();
}
```

## Handling of Arrays
To return an array, you need to return an array of structs.

```php
/**
 * @Route("/candies", methods={"GET"}, name="candy_list")
 * @return Candy[]
 */
public function candyList(): array
{
    // do something
    
    return $candies;
}
```

## Returning Arrays with string keys
Additionally to returning a struct or an array of structs it is possible to just return an array containing at least one string key an no structs. This is especially usefull if you have separation of read/write and e.g. want to return directly from a PDO result.

```php
/**
 * @Route("/categories", methods={"GET"}, name="frontend_categories")
 */
public function categories(): array
{
    return [
        [
            'title' => 'Chocolate'
        ],
        [
            'title' => 'Biscuits'
        ]
    ];
}
```

## Modify Serializer Context
Symfony's SerializerInterface gives the possibility to provide a context array. Using the Response Listeners from TerryApi you can use the TerryApiBundle\Event\SerializeEvent to provide this context. If you want for example hide `null` values in your responses, you can register a subscriber like:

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
If you do not send a instance of a struct or an array of structs, the logic creating a response for you will be skipped. So you can use a custom implementation with models not having the `@Struct` annotation or create the Response manually in the controller. This is for example necessary to handle binaries, where TerryApiBundle does not have any implementation yet. If you want to disable the response listener generally, this is also possible. See: [Configuration](https://github.com/simon-schubert/terry-api/wiki/Configuration).

## Add Headers to Response
If you need to manipulate the Headers (or other data of the Response) be aware, that you can register listeners or subscribers to `kernel.view` after terry api's `terry_api.event_listener.response_transform_listener` where you are still able to modify the response before delivery to the client.