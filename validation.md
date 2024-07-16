# Validation
Validation of API calls against the contract are enabled by default. This setting can be changed using the `x-mockambo` tag.
Validation settings can be set globally and on an operation by operation basis.

Example:

```yaml
x-mockambo:
    validateRequest: true
    validateResponse: true
```

**IMPORTANT:** due to some technical limitations, if `validateResponse` is set to `true`, also `validateRequest` must be set to `true`.
