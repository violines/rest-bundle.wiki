## Create a Struct
TerryApiBundle uses a special kind of object as a PHP representation of the request or response body. See: [Create a struct](https://github.com/simon-schubert/terry-api/wiki).

## Get the request body
To get the request Body it is necessary to declare the types of the controller properly. And tell the expected Struct or Array of Structs. See: [Get the request body](https://github.com/simon-schubert/terry-api/wiki).

## Return a Response
To let TerryApiBundle create a symfony response object for you, you need to return a struct or array of structs in your controller. See: [Return a Response](https://github.com/simon-schubert/terry-api/wiki).

## HTTP Headers
The behaviour of your api can be controlled to some given extend by the consumer of the api by sending HTTP headers. See: [HTTP Headers](https://github.com/simon-schubert/terry-api/wiki).