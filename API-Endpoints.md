## About
The Prime API uses the [Swagger 2.0 spec](https://swagger.io/docs/specification/2-0/basic-structure/) and [ReDoc CLI](https://github.com/Redocly/redoc/blob/master/cli/README.md) to provide the most up-to-date documentation for developers. 

ReDoc CLI uses two yaml files committed to the master branch of the `transcom/mymove` repo to auto-generate API documentation. This ensures that the docs are in sync with the latest version of the API. 

* `prime.yaml` - Prime API. Collection of production-ready endpoints.
* `support.yaml` - Support API. Collection of endpoints to support development. They are **not** available in production.

If you have not already checked out the `transcom/mymove` repo, follow the instructions in [Getting Started: Checkout Project](https://github.com/transcom/prime_api_deliverable/wiki/Getting-Started#checkout-project).

**Important**: Make sure to always pull the latest from `transcom/mymove` before generating docs in case there are any updates.

## Documentation Using ReDoc

### Install redoc-cli
  * `yarn add redoc-cli`
  * If you use `npx`, skip to the next step.

### About redoc-cli
ReDoc uses the following command to generate and serve documentation from yaml:

`redoc-cli serve [-p PORT] /path/to/file.yaml`

* The default port is `8080`. 
* You may optionally pass in a different port. If you want to view the Prime API and Support API docs at the same time, you'll need to pass in a different port for one of your instances.

### Generate Docs
  * `redoc-cli serve swagger/prime.yaml`
  * In a separate terminal window, run:
    * `redoc-cli serve -p 8000 swagger/support.yaml`
  * or use `npx`:
    * `npx redoc-cli serve swagger/prime.yaml`
    * In a separate terminal window, run:
      * `npx redoc-cli serve -p 8000 swagger/support.yaml`
 
* View docs at `http://localhost:8080`, or if you passed in a specific port,  `http://localhost:<PORT>`

* If successful, you should see the API endpoints documentation (copy may be different from screenshot):

 ![Generated API Docs](https://github.com/transcom/prime_api_deliverable/blob/master/images/api-docs.png)


----

_Related_: [Using the Prime API Client](https://github.com/transcom/prime_api_deliverable/wiki/Prime-API-Client) | [Using Postman](https://github.com/transcom/prime_api_deliverable/wiki/Using-Postman)