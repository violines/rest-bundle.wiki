## Classes represent your request/response body
As a part of your API-definition you will use PHP classes to represent the body of your HTTP requests and responses. Those are often referred to as DTOs, but TerryApiBundle does not make any restriction how you create your objects. If you use immutable objects, public properties or setter/getter is up to you. Important is, that you add the `@HTTPApi` Annotation. See: [HTTPApi](https://github.com/simon-schubert/terry-api/wiki/HTTPApi).

## Transform the request body into a object
To transform the body of your request (e.g. as json), declare your class annotated with `@HTTPApi` as your controller argument. See: [Receive a Request](https://github.com/simon-schubert/terry-api/wiki/Receive-a-Request).

## Transform a object or associative array into a response
If your controller returns an instance of an `@HTTPApi` annotated class (or an array of this) or an associative array, a Symfony response will be created for you. See: [Return a Response](https://github.com/simon-schubert/terry-api/wiki/Return-a-Response).

## Define the content types
The consumer of your api will need to send content relevant HTTP headers to help TerryApiBundle to determine the correct de-/serializer type for your request. See: [Content Negotiation](https://github.com/simon-schubert/terry-api/wiki/Content-Negotiation).

## Configuration
It is possible to disable parts of TerryApi's functionality to create a high level of flexibility in your app. Additionally you can configure defaults and format handling for Content Negotiation. [Configuration](https://github.com/simon-schubert/terry-api/wiki/Configuration).

## Client Information
You can get information like the prefered language about the consumer of your api by extending AbstractHTTPClient and declare your implementation as a type of a controller argument. See [AbstractHTTPClient](https://github.com/simon-schubert/terry-api/wiki/AbstractHTTPClient).

## Error Handling
TerryApiBundle ships with build in error handlers for validation and to verify headers. Additionally you can also throw own HTTP exceptions by implementing an interface and they will get transformed into the requested format. See: [Error Handling](https://github.com/simon-schubert/terry-api/wiki/Error-Handling).


### Example of a Controller in your project

```php
<?php

declare(strict_types=1);

namespace App\Controller;

use App\Exception\AuthenticationFailedException;
use App\DTO\Candy;
use App\DTO\Ok;
use App\DTO\User;
use Symfony\Component\Routing\Annotation\Route;

class CandyController
{
    /**
     * @Route("/candies", methods={"GET"}, name="candy_list")
     */
    public function candyList(): array
    {
        $_candies = [];

        foreach ($this->candyRepository->findAll() as $entity) {
            $_candies[] = $entity->toDTO();
        }

        return $_candies;
    }

    /**
     * @Route("/candy/{id}", methods={"GET"}, name="candy_detail")
     */
    public function candyDetail(int $id): Candy
    {
        $entity = $this->candyRepository->findOneBy(['id' => $id]);

        if (null === $candy) {
            throw NotFoundException::create();
        }

        return $entity->toDTO();
    }


    /**
     * @Route("/candy", methods={"POST"}, name="candy_save")
     */
    public function candySave(Candy $candy): Ok
    {
        // do business logic with Candy

        return Ok::create();
    }

    /**
     * @Route("/candies", methods={"POST"}, name="candies_save")
     */
    public function candiesSave(Candy ...$candies): Ok
    {
        // do business logic with Candy[]

        return Ok::create();
    }


    /**
     * @Route("/admin", methods={"POST"}, name="admin")
     */
    public function admin(User $user)
    {
        // verify user

        throw AuthenticationFailedException::create();
    }
}
```
