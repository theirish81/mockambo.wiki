# Evaluator
There are two types of dynamic evaluators in Mockambo:

* `script`: the `x-mockambo` extension fields ending in "script" will be evaluated as JavaScript.
The scripts are expected to return a value, and the syntax is limited to the one often used by *arrow functions*, omitting the `return` keyword. Example:
```javascript
if(error == "validation_error")
    400
   else
    200
```
* `template`: currently the `template` field in `x-mockambo` supports this mode. Its value must be a [Mustache-like](https://github.com/janl/mustache.js) template. Example:
```json
{
    "path": "{{path}}",
    "error": "invalid request"
}
```

## Scope
The variables available to the evaluator are:

* `url`: the request URL
* `query`: a map of the request query params
* `path`: the path of the request URL
* `pathItems`: map of the path items, that is, the values of the variable pats of the request URL path
* `method`: the request mtehod
* `error`: a string representing an error detected during the request process