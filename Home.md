## Create a Struct
For definition of your request's or response's body as a PHP representation TerryApiBundle uses structs. See: [Create a struct](https://github.com/simon-schubert/terry-api/wiki/Create-a-Struct).

## Get the request body
To get the request body inside your controller you need to declare the type of a controller argument to be the expected struct or array of structs. See: [Get the request body](https://github.com/simon-schubert/terry-api/wiki/Get-the-request-body).

## Return a Response
To let TerryApiBundle create a symfony response object for you, you need to return a struct or array of structs from your controller. See: [Return a Response](https://github.com/simon-schubert/terry-api/wiki/Return-a-Response).

## HTTP Headers
The behaviour of your api can be controlled to some given extend by the consumer of the api by sending HTTP headers. See: [HTTP Headers](https://github.com/simon-schubert/terry-api/wiki/HTTP-Headers).