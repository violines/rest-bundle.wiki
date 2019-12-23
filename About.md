TerryApi is a Symfony Bundle to create REST APIs.

### Who should use TerryApi?
Symfony Developers who want to have full controll of what happens inside the controller: after the Arguments of the Controller are resolved and before the response is created.

### How does it work?
1. Create a PHP Class with public properties (like a Struct or DTO) and add some required annotations
1. POST/PUT: Declare the type of a controller property with it 
1. Return an instance in the controller

Example:
> /**
>  * @Route("/candy", methods={"POST"}, name="candy")
>  */
> public function candy(Candy $candy)
> {
>     // do something

>     return $iAmAnInstanceOfCandy;
> }
