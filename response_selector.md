# Response Selector
To make the mocks more reactive, you can instruct the system which response it should use, based on contextual factors.

To do that, at the operation level, use the `x-mockambo.responseSelector` key to implement the logic using JavaScript.

Example:
```yaml
/pet/{petId}:
    get:
        tags:
        - pet
        summary: Find pet by ID
        description: Returns a single pet
        operationId: getPetById
        x-mockambo:
            responseSelector: |-
                if(error == "validation_error")
                    400
                else
                    200
```

The function should return an integer.

**Scope:**
The scope contains the following varialbes:
* `url`
* `query`
* `path`
* `pathItems`
* `method`
* `error`