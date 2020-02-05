## Structs represent your request/response body
TerryApiBundle uses structs to define the PHP data structure of your request's or response's body. See: [Structs](https://github.com/simon-schubert/terry-api/wiki/Structs).

## Transform the request body into a struct
To transform the body of your request (e.g. as json), declare a struct as your controller argument. See: [Receive a Request](https://github.com/simon-schubert/terry-api/wiki/Receive-a-Request).

## Transform a struct into a response
If your controller returns an instance of a struct (or an array of structs), a Symfony response  will be created for you. See: [Return a Response](https://github.com/simon-schubert/terry-api/wiki/Return-a-Response).

## Define the content types
You need to send content relevant HTTP headers to help TerryApiBundle to determine the correct de-/serializer type for your request. See: [Content Negotiation](https://github.com/simon-schubert/terry-api/wiki/Content-Negotiation).

## Error Handling
TerryApiBundle ships with build in error handlers for validation and to verify headers. Additionally you can also throw own HTTP exceptions by implementing an interface and they will get transformed into the requested format. See: [Error Handling](https://github.com/simon-schubert/terry-api/wiki/Content-Negotiation).

## Example of a controller

```php
<?php

declare(strict_types=1);

namespace App\Controller;

use App\Exception\AuthenticationFailedException;
use App\Struct\Candy;
use App\Struct\Ok;
use App\Struct\User;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\Routing\Annotation\Route;

class TerryApiController extends AbstractController
{
    /**
     * @Route("", methods={"GET"}, name="terry_api_index")
     */
    public function index()
    {
        $_candies = [];

        for ($i = 0; $i < 5; ++$i) {
            $candy = new Candy();
            $candy->weight = 100;
            $candy->name = 'No.' . $i . 'Candy';
            $_candies[] = $candy;
        }

        return $_candies;
    }

    /**
     * @Route("/candy/{id}", methods={"GET"}, name="candy")
     */
    public function candyDetail(int $id)
    {
        return new Candy();
    }


    /**
     * @Route("/candy", methods={"POST"}, name="terry_api_candy_save")
     */
    public function candySave(Candy $candy)
    {
        // do business logic with Candy

        return Ok::create();
    }

    /**
     * @Route("/candies", methods={"POST"}, name="terry_api_candies_save")
     */
    public function candiesSave(Candy ...$candies)
    {
        // do business logic with Candy[]

        return Ok::create();
    }


    /**
     * @Route("/admin", methods={"POST"}, name="terry_api_admin")
     */
    public function admin(User $user)
    {
        // verify user

        throw new AuthenticationFailedException();
    }
}
```
