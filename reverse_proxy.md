# Reverse Proxy
Mockambo can also work as a reverse proxy, obviosly supported by an OpenAPI specification.

There are multiple reasons why you may want to use it in reverse proxy mode, here are some:

* **Contract Testing:** by using Mockambo as man-in-the-middle with both request and response validation, you can perform API calls and verify whether both the client and the server are comforming to the provided OpenAPI specification
* **Selective mocking:** you can enable proxy to some endpoints and mock everything else. This is particularly useful when we want to test a portion of a function that will call multiple endpoints, but we're only interested in one of them.
* **Mock recording:** by enabling the [record/playback](record_playback), you can record samples of responses that can then be used as mocks in *playback mode*, to mock the specifics of realistic payloads

To enable the reverse-proxy, we will use our `x-mockambo` extension as follows:

```yaml
x-mockambo:
    proxy: true
```

To determine which target server should be used, we need the index from the `servers` array. The default is `0`.

Assuming we have a `servers` section like this:
```yaml
servers:
    - url: http://localhost:8080/api
    - url: https://example.com/api
```

Where the first one is the address of Mockambo, while the second is the actual endpoint, we will need to tell Mockambo we want to target the second, that is, index=1 (come on, we're programmers, you know we count from zero).

Example:
```yaml
x-mockambo:
    proxy: true
    proxyServerIndex: 1
```
