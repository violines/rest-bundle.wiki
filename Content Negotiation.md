## Content Negotiation

### Accept Header
In every request the consumer of your API will need to send the 'Accept' Header. The minimum expected value will be '*/*'. Which tells TerryApiBundle that everything is accepted. If the Header is completely missing or has no value, it's even not possible to send proper errors, because there is no common ground for a content format of the error. So at least 'Accept':'*/*' is required or the Response will be an Error 500 because Content Negotiation failed.

### Content Type Header
For POST or PUT requests the consumer need to declare the content format via the Content-Type header. This only tells the api, what it can expect in the request body to deserialize. There is no relation to the Response. 

So if for example a consumer would (even if it's ridiculous) send the following headers in a POST request:
* `Content-Type: application/json`
* `Accept: application/xml, */*`

TerryApiBundle would try to deserialize the content of this request from json and serialize the response's body to xml.