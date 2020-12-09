## Content Negotiation

### Accept Header
In every request the consumer of your API should send the `'Accept'` Header to specify the format for the response body. If it is not specified, the `format_default` from configuration will be used. The same happens, if wildcard types like `'*'`, `'*/*'` or `'application/*'` are send with the request.

### Content Type Header
For POST or PUT requests the consumer need to declare the body's content format via the Content-Type header. This only tells the api, what it can expect in the request body to deserialize. There is no relation to the Response. 

So if for example a consumer would (even if it's ridiculous) send the following headers in a POST request:
* `Content-Type: application/json`
* `Accept: application/xml, */*`

Violines\RestBundle would try to deserialize the content of this request from json and serialize the response's body to xml.