## Content Negotiation

### Accept Header
In every request the consumer of your API will need to send the 'Accept' Header. The minimum expected value will be '*/*'. Which tells TerryApiBundle that everything is accepted. If the Header is completely missing or has no value, its even not possible to send proper errors, because there is no common ground for a content format. So always send at least 'Accept':'... */*'

### Content Type Header
For POST or PUT requests the consumer need to specify the content format by the Content-Type header. The specified content type only tells the api, what it can expect to deserialize. There is no relation to Accept. So if you e.g. send the following headers:
* 'Content-Type':'application/json'
* 'Accept':'application/xml, */*'

TerryApiBundle will try to deserialize the content of your request from json and will serialize your response as xml.