# Record/Playback
You may need to record a server response and later use it as a mock. This feature is typically combined with the [reverse proxy](reverse_proxy) mode.

As always, our `x-mockambo` extension will do all the work. You can place this declaration as the root level, acting a default, or within the definition of a specific operation, in which case record/playback will be activated only for that operation

Example:
```yaml
x-mockambo:
    proxy: true
    record: true
    playback: true
```

The first you will make a request to the given operation, the proxy will forward the request to the actual destination. Once the response is available it will be stored in the Mockambo database and returned to the client. The next time you'll perform the same request, the recording will be served.

Additionaly, there are two other settings you may want to use:

```yaml
recordingPath: /tmp/example
```
`recordingPath` will determine where the recordings will be stored. You can use multiple `recordingPath` settings in the same OpenAPI spec. The default value is `recording`

```yaml
recordingSignatureScript: "`${method}_${url}`"
```
`recordingSignatureScript` is a script that will determine how the recording signature will look like. The signature identifies the recording, like an ID. [Read more about the JavaScript Evaluator](evaluator)


## Invalidation
In case you need to invalidate a recording without dumping the entire database, perform a request to the given endpoint adding the following header:
```text
x-mockambo-invalidate-recording: true
```
Mind that the generated signature needs to be identical to the signature of the recording you need to invalidate. The system will then respond with a fresh payload.