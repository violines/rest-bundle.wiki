## Configuration File
Create a file config/packages/terry_api.yaml (or your prefered configuration format).

## Disable entry points
TerryApi has several entrypoints that can be disabled. For example, if you want to build your error handling completely custom, add to your config file:

```yaml
terry_api:
    event_listener: 
        http_error_listener: 
            enable: false
```

## Content Negotiation
You can define, which `formats` (mimetypes) map to which serializer result (currently json or xml are supported) and you can also specify, to which format wildcard Accept-Header entries like `*/*` or `application/*` should resolve with `format_default`.

```yaml
    http_server:
        formats:
            json:
                - 'application/json'
            xml:
                - 'application/xml'
                - 'text/html'
        format_default: 'application/json'
```

## Example of default config

```yaml
terry_api:
    event_listener: 
        array_response_listener:
            enable: true
        http_error_listener: 
            enable: true
        object_response_listener: 
            enable: true
    argument_value_resolver:
        abstract_http_client_resolver:
            enable: true
        single_object_resolver:
            enable: true
        objects_array_resolver:
            enable: true
    http_server:
        formats:
            json:
                - 'application/json'
        format_default: 'application/json'
```