## Classes represent your request/response body
As a part of your API-definition you will use PHP classes to represent the body of your HTTP requests and responses. Those are often referred to as Command/Read or Data Transfer Objects. TerryApiBundle does not make any restriction how you user your objects in the context of your application. If you use immutable objects, public properties or setter/getter is up to you. Everything is possible as long as the serializer can work with them. Important is, that you add the `@HttpApi` Annotation. See: [HttpApi](https://github.com/simon-schubert/terry-api/wiki/HttpApi).

## Transform the request body or query-string into a object
To transform the body (e.g. as json) or query-string of your request into an object declare your class annotated with `@HttpApi` as your controller argument. See: [Receive a Request](https://github.com/simon-schubert/terry-api/wiki/Receive-a-Request).

## Transform a object or associative array into a response
If your controller returns an instance of an `@HttpApi` annotated class (or an array of this) a Symfony response will be created for you. See: [Return a Response](https://github.com/simon-schubert/terry-api/wiki/Return-a-Response).

## Define the content types
The consumer of your api will need to send content relevant HTTP headers to help TerryApiBundle to determine the correct de-/serializer type for your request. See: [Content Negotiation](https://github.com/simon-schubert/terry-api/wiki/Content-Negotiation).

## Configuration
You can configure defaults and format handling for Content Negotiation. [Configuration](https://github.com/simon-schubert/terry-api/wiki/Configuration).

## Error Handling
TerryApiBundle ships with build in error handlers for validation and to verify headers. Additionally you can also throw own HTTP exceptions by implementing an interface and they will get transformed into the requested format. See: [Error Handling](https://github.com/simon-schubert/terry-api/wiki/Error-Handling).

### Example of a Controller in your project

```php
<?php

declare(strict_types=1);

namespace App\DTO;

/**
 * @TerryApiBundle\HttpApi\HttpApi
 */
final class Order
{
    public $amount;
    public $articles;
}
```

```php
<?php

declare(strict_types=1);

namespace App\Controller;

use App\Exception\AuthenticationFailedException;
use App\DTO\Order;
use App\DTO\Ok;
use App\DTO\User;
use Symfony\Component\Routing\Annotation\Route;

class OrderController
{
    /**
     * @Route("/orders", methods={"GET"}, name="orders")
     * @return Order[]
     */
    public function orders(): array
    {
        return $this->orderRepository->findOrders();
    }

    /**
     * @Route("/order/{id}", methods={"GET"}, name="order")
     */
    public function order(int $id): Order
    {
        $order = $this->orderRepository->find($id);

        if (null === $order) {
            throw NotFoundException::new();
        }

        return $order;
    }


    /**
     * @Route("/create_order", methods={"POST"}, name="create_order")
     */
    public function createOrder(Order $order): Ok
    {
        // create order

        return Ok::new();
    }

    /**
     * @Route("/create_orders", methods={"POST"}, name="create_orders")
     * @param Order[] $orders
     */
    public function createOrders(Order ...$orders): Ok
    {
         // create orders

        return Ok::new();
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
