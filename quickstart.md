# Quickstart
You can choose between two types of installation: **binary** and **Docker**. Before you proceed, though, here are a couple of requirements common to both methods:
* You will need a valid OpenAPI 3 Specification file. Download the [default Petstore](https://github.com/OAI/OpenAPI-Specification/blob/main/examples/v3.0/petstore.yaml) or [our version contaioning dynamic elements](https://github.com/theirish81/mockambo/blob/main/test_data/petstore.yaml)
* regardless of the OpenAPI spec you will use, make sure the `servers` section could meet localhost identification.
For example, Petstore's server section says:
  ```yaml
  servers:
    - url: /api/v3
  ```
  which can very well apply to localhost. If, however, your specification shows an explicit hostname, make sure to also add a `server` containing `localhost:8080` or whatever port you wish to use, like this:
  ```yaml
  servers:
    - url: https://example.com/api/v3
    - url: http://localhost:8080/api/v3
  ```

## Binary
To get started, you will need:
* To download the [Mockambo binary for your system](https://github.com/theirish81/mockambo/releases). Once the file is downloaded I recommend you:
  * rename it to remove the platform from the name
  * move it to a directory that is part of the global path. In *NIX systems it could be `/usr/local/bin`

### Important

* *NIX users (Linux, OSX...) are required to make the file executable. Ie. `chmod u+x mockambo`
* Windows users may be required to trust the application as it's directly downloaded from the internet
* OSX users may be required to give execution authorization to the `mockambo` file

### Running
Run Mockambo using the OpenAPI file:

Windows:
```sh
mockambo.exe run -s petstore.yaml
```

*NIX:
```sh
mockambo run -s petstore.yaml
```

The default port is `8080`, but you can change it by using the `-p` command line parameter. If you do, make sure the `servers` match this change.

## Docker
Not many requirements here except having [Docker](https://docker.com/) installed and having the permissions to run it.

### Running
We will assume you have an OpenAPI spec file named `petstore.yaml` located in the `specs` directory.
```sh
docker run -v ./specs:/usr/local/mockambo/specs -p 8080:8080 theirish81/mockambo run -s specs/petstore.yaml
 ```

## Executing a request
If all went as expected, you should see an output like this:
```sh
2024/07/16 11:18:21 loading OpenAPI File:  petstore.yaml
2024/07/16 11:18:21 initializing server on port: 8080
2024/07/16 11:18:21 starting server
```

You should now be able to hit the generated URLs. In the case of `petstore.yaml` you may want to hit: `http://localhost:8080/api/v3/pet/123`