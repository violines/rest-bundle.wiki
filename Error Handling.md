## Validation
The messages from the symfony/validation will be returned according to [RFC 7807](https://tools.ietf.org/html/rfc7807) including `Content-Type: application/problem+json` or `problem+xml` with a HTTP Bad Request (400) Status Code.

```json
{
    "message": "The request body contains invalid values.",
    "violations": [
        {
            "property": "name",
            "message": "This value should be of type string."
        },
        {
            "property": "ratings[0].amountOfStars",
            "message": "This value should be positive."
        }
    ]
}
```

## Header Errors
If a consumer of your api does not specify the Content-Type Header for a request that contains a body, an error with an HTTP Status Code and a response body in the accepted format will be send.

```json
{
    "type": "about:blank",
    "title": "Request Header wrong",
    "detail": "Value:  of Header: Content-Type is not allowed."
}
```

## Custom Errors
If you want to send custom error messages, you can implement the HTTPErrorInterface for any exception and then if you throw it, your Content (object with `@HTTPApi` or assoc array) and HTTP status code will be transformed into a response.

```php
<?php

namespace TerryApiBundle\Exception;

interface HTTPErrorInterface
{
    /**
     * must return an Object with TerryApiBundle\Annotation\HTTPApi annotation
     */
    public function getContent(): object;

    /**
     * use the consts from Symfony\Component\HttpFoundation\Response
     */
    public function getHTTPStatusCode(): int;
}

```