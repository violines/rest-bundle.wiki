## Body Format
The consumer of your API needs to send a `Content-Type` header, to inform TerryApiBundle about which body format can be expected to deserialize as well as how the response should be formatted. Valid `Content-Type` headers are currently:
* 'application/json'