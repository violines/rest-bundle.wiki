## Configuration File
Create a file config/packages/violines_rest.yaml (or your prefered configuration format).

## Content Negotiation
You can define, which `formats` (mimetypes) map to which serializer result (currently json or xml are supported) and you can also specify, to which format wildcard Accept-Header entries like `*/*` or `application/*` should resolve with `format_default`.

```yaml
violines_rest:
    serialize:
        formats:
            json:
                - 'application/json'
            xml:
                - 'application/xml'
                - 'text/html'
        format_default: 'application/json'
```