# Data generation
To customize how data generation is handled, we will use the `x-mockambo` extension.

## Generation priority
There are multiple ways in which a piece of data can be generated. The `x-mockambo` extension provdes the `payloadGenerationModes` list to determine the methods priority.
Following a fallback strategy, it will try and see whether a mode is available for a given piece of data. If it is, it will use the method, if it is not, it will attempt the next method in the priority list.

The default `payloadGenerationModes` list looks as follows:

```yaml
x-mockambo:
    payloadGenerationModes:
    - script
    - template
    - faker
    - default
    - example
    - schema
```

The this setting can be implemented at the top level of the OpenAPI spec or in most sub-branches. Once updated in a sub-branch, this setting will become the default for all requests going down that specific sub-branch.

### Modes

* **script**: it will attempt to execute a `script` string (if present)
* **template**: it will attempt to render a `template` string (if present)
* **faker**: will seek for the `faker` ID (if present)
* **default**: will render the default value (if present)
* **example**: will render an example value (if present)
* **schema**: will generate a random value based on the schema


## Script
A javascript string to evaluate to generate a custom value.

Example:
```yaml
x-mockambo:
    script: parseInt(pathItems.petId)
```

**Note:** the response value must match the type expected by the schema (if present)

**Scope:**
The scope contains the following varialbes:
* `url`
* `query`
* `path`
* `pathItems`
* `method`
* `error`

## Template
A Mustache-compatible template.

Example:
```yaml
schema:
    x-mockambo:
        template: |-
        {
            "path": "{{path}}",
            "error": "invalid request"
        }
    required:
        - error
        - path
    properties:
        error:
        type: string
        path:
        type: string
```
**Scope:**
The scope contains the following varialbes:
* `url`
* `query`
* `path`
* `pathItems`
* `method`
* `error`

## Faker
An ID of our faker library, as in:
```yaml:
firstName:
    type: string
    example: John
    x-mockambo:
        faker: firstName
```

Possible values are:
```text
address, zip, city, country, countryAbr, firstName, lastName, domain, url, email, creditCard, integer, float, boolean, currency, currencyCode, word
```

**Note:** this functionality is also available in `script` tags as functions invocations, such as:
```yaml
x-mockambo:
    script: "`http://example.com/${pathItems.petId}/${fake('integer')}`"
```

## Default, example, schema
These are the default JSON schema tags.
