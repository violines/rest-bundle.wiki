## Headers
It's possible to retrive content negotiation relevant headers and symfony's locale via extending `AbstractHTTPClient` and adding your created value object as type decleration in the controller. The available protected methods to read are:
* `accept()`
* `acceptCharset()`
* `acceptEncoding()`
* `acceptLanguage()`
* `contentType()`
* `locale()`

## Extend AbstractClient
Create a value object that extends TerryApiBundle\ValueObject\AbstractHTTPClient and implement accessors. Then declare your value object as a type of an argument of your controller.

```php
use TerryApiBundle\ValueObject\AbstractHTTPClient;

class AnonymousUser extends AbstractHTTPClient
{
    //...

    public function getLanguage(): string {
        return $this->locale();
    }
}
```

```php
/**
 * @Route("/candy/list", name="candy_list")
 */
public function candyList(AnonymousUser $user): array
{
    //...
}
```

## Negotiation
AbstractClient has implemented a method negotiate() which handles negotiation of preferences. This can be used to e.g. retrive the prefered language of the client.

```php
//..

private const LANGUAGE_ISO_MAP = [
    'de' => 'de',
    'en' => 'en',
    'de-DE' => 'de',
    'en-GB' => 'en'
];

public function getPreferredLanguage(): string
{
    $preferredLanguage = $this->negotiate(
        $this->acceptLanguage(),
        self::ACCEPT_LANGUAGE,
        ['*' => 'en-GB'],
        ['de', 'en', 'de-DE', 'en-GB'], // or array_keys(self::LANGUAGE_ISO_MAP)
    );

    return self::LANGUAGE_ISO_MAP[$preferredLanguage];
}

```
