## Headers
It's possible to retrive the following header data via a type decleration in the controller:
* 'Accept'
* 'Accept-Charset'
* 'Accept-Encoding'
* 'Accept-Language'
* 'Content-Type'

## Extend AbstractClient
Create a value object that extends TerryApiBundle\ValueObject\AbstractClient and implement accessors. Then declare your value object as a type of an argument of your controller.

```php
use TerryApiBundle\ValueObject\AbstractClient;

class Client extends AbstractClient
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
public function candyList(Client $client): array
{
    //...
}
```

## Negotiation
AbstractClient has implemented a method negotiate() which handles negotiation of preferences. This can be used to e.g. retrive the prefered language of the client.

```php
public function getContentLanguage(): string
{
    $preferredLanguage = $this->negotiate(
        $this->acceptLanguage,
        self::ACCEPT_LANGUAGE,
        self::LANGUAGE_DEFAULTS,
        self::LANGUAGE_AVAILABLES,
    );

    return self::LANGUAGE_MAP[$preferredLanguage];
}

```
