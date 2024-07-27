# Merger
Especially in testing scenarios, you may want to alter the defaults of the OpenAPI specification to validate special cases. Editing the OpenAPI itself is inconvenient, single pointed, can dramatically complicate your pipelines.

For this reason Mockambo allows you to **merge** your OpenAPI spec with another YAML file on the fly.

Take this spec fragment for example:
```yaml
paths:
  "/additional-properties":
    get:
      operationId: additionalProperties
      responses:
        200:
          description: testing additional properties
          content:
            application/json:
              schema:
                additionalProperties:
                  type: integer
```
When fed to Mockambo, the system will generate random `string:int` pairs in the response, which is suitable in most testing scenarios, but for a test you need to do, you want it to provide an exact payload back. In this case, create a secondary YAML file looking like this:
```yaml
paths:
  "/additional-properties":
    get:
      responses:
        200:
          content:
            application/json:
              x-mockambo:
                payloadGenerationModes:
                  - mediaExample
              example:
                foo: 22
```
Specifying only the properties you want to enrich, extend, or overwrite.

Then when, launching Mockambo, you can specify the merger file like this:
```sh
mockambo run -s test_data/custom.yaml -m test_data/merger.yaml
# syntax may change slightly based on the platform
```
Now exercising this enpoint will present the fixed mediaExample.