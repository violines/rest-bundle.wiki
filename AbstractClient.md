## Headers
It's possible to retrive the following header data via a type decleration in the controller:
* `'Accept'`
* `'Accept-Charset'`
* `'Accept-Encoding'`
* `'Accept-Language'`
* `'Content-Type'`

## Extend AbstractClient
Create a value object that extends TerryApiBundle\ValueObject\AbstractClient and implement accessors. Then declare your value object as a type of an argument of your controller.

```php
use TerryApiBundle\ValueObject\AbstractClient;

class AnonymousUser extends AbstractClient
{
    //...

    public function getAcceptLanguage():string {
        return $this->acceptLanguage;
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
        $this->acceptLanguage,
        self::ACCEPT_LANGUAGE,
        ['*' => 'en-GB'],
        ['de', 'en', 'de-DE', 'en-GB'], // or array_keys(self::LANGUAGE_ISO_MAP)
    );

    return self::LANGUAGE_ISO_MAP[$preferredLanguage];
}

```
