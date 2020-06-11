By returning an instance of a object with the `@HTTPApi` annotation (Candy in the example), TerryApiBundle will be able to transform this into a Symfony Response object.

```php
/**
 * @Route("/candy/{id}", methods={"GET"}, name="candy_detail")
 */
public function candyDetail(int $id): Candy
{
    return new Candy();
}
```

## Array of Objects
To return an array, you need to return an array of objects with the `@HTTPApi` annotation.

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

## Associative Arrays
It is also possible to return an associative array containing at least one string key. This is especially usefull if you have separation of read/write and e.g. want to return directly from a PDO result.

```php
/**
 * @Route("/categories", methods={"GET"}, name="categories")
 */
public function categories(): array
{
    return [
        [
            'title' => 'Chocolate',
            'sorting' => 1
        ],
        [
            'title' => 'Biscuits',
            'sorting' => 2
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
If you do not return objects with `@HTTPApi` annotation or an associative array, the logic creating a response for you will be skipped. So you can use your own listeners or create the Response manually in the controller. This is for example necessary to handle binaries, where TerryApiBundle does not have any implementation yet. If you want to disable the response listeners, this is also possible. See: [Configuration](https://github.com/simon-schubert/terry-api/wiki/Configuration).

## Add Headers to Response
If you need to manipulate the Headers (or other data of the Response) be aware, that you can register listeners or subscribers to `kernel.view` after terry api's `terry_api.event_listener.object_response_listener` or `terry_api.event_listener.array_response_listener` where you are still able to modify the response before delivery to the client.