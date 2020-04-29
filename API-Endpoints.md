## About
The Prime API uses the [Swagger 2.0 spec](https://swagger.io/docs/specification/2-0/basic-structure/) and [ReDoc CLI](https://github.com/Redocly/redoc/blob/master/cli/README.md) to provide the most up-to-date documentation for developers. 

ReDoc CLI uses the `prime.yaml` file committed to the master branch of the `transcom/mymove` repo to auto-generate API documentation. This ensures that the docs you're viewing are in sync with the production-ready API. 

If you have not already checked out the `transcom/mymove` repo, follow the instructions in [Getting Started: Checkout Project](https://github.com/transcom/prime_api_deliverable/wiki/Getting-Started#checkout-project).

**Important**: Make sure to always pull the latest from `transcom/mymove` before generating docs in case there are any updates.

## Documentation Using ReDoc

* Install redoc-cli
  * `yarn add redoc-cli`
  * If you use `npx`, skip to the next step.
* Generate docs
  * `redoc-cli serve mymove/swagger/prime.yaml`
  * or use npx:
    * `npx redoc-cli serve mymove/swagger/prime.yaml`
 
* View docs at `http://localhost:8080`

* If successful, you should see the API endpoints documentation (copy may be different from screenshot):

 ![Generated API Docs](https://github.com/transcom/prime_api_deliverable/blob/master/images/api-docs.png)


----

_Related_: [Using the Prime API Client](https://github.com/transcom/prime_api_deliverable/wiki/Prime-API-Client) | [Using Postman](https://github.com/transcom/prime_api_deliverable/wiki/Using-Postman)