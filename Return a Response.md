## Return an instance of a Struct
In order to return a Symfony's HTTPFoundation response object, you need to return an instance of a struct.

```php
/**
 * @Route("/candy/{id}", methods={"GET"}, name="candy_detail")
 */
public function candyDetail(int $id)
{
    // do something

    /** @var CandyStruct $candy */
    return $candy;
}
```

## Handling of Arrays
To return an array, you need to return an array of structs.

```php
/**
 * @Route("/candies", methods={"GET"}, name="candy_list")
 */
public function candyList(int $id)
{
    // do something

    /** @var CandyStruct[] $candy */
    return $candy;
}
```

## Handling of special cases
If you do not send a instance of a struct or an array of structs, the logic creating a response for you will be skipped. So you can use a custom implementation with models not having the `@Struct` annotation or create the Response manually in the controller. This is for example necessary to handle binaries, where TerryApiBundle does not have any implementation yet.