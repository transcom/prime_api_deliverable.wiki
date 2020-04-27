## About
The Prime API uses the [Swagger 2.0 spec](https://swagger.io/docs/specification/2-0/basic-structure/) and [ReDoc CLI](https://github.com/Redocly/redoc/blob/master/cli/README.md) to provide the most up-to-date documentation for developers. 

ReDoc CLI uses the `prime.yaml` file committed to the master branch of the `transcom/mymove` repo to auto-generate API documentation. This ensures that the docs you're viewing are in sync with the production-ready API. 

If you have not already checked out the `transcom/mymove` repo, follow the instructions in [Getting Started: Checkout Project](https://github.com/transcom/prime_api_deliverable/wiki/Getting-Started#checkout-project).

*Important*: Make sure to always pull the latest from `transcom/mymove` before generating docs in case there are any updates.

## Documentation Using ReDoc

* Install redoc-cli
  * `yarn install redoc-cli`
  * If you use `npx`, skip to the next step.
* Generate docs
  * `redoc-cli serve mymove/swagger/prime.yaml`
  * or use npx:
    * `npx redoc-cli serve mymove/swagger/prime.yaml`
 
* View docs at `http://localhost:8080`

* If successful, you should see the API endpoints documentation (copy may be different from screenshot):

  #TODO: upload screenshot


## Using Postman

## Set Up Postman for Mutual TLS
If you are planning to use [Postman](https://www.getpostman.com/) for testing the api you will need to make the following changes to support Mutual TLS.

### General Postman Settings

Open the general settings panel by clicking the wrench icon in the upper left corner

![Postman Settings Menu Upper Right Corner](./images/postman_settings_menu.png)

Under the _General_ tab turn off **SSL certificate verification**

![Postman SSL certification verification switch](./images/postman_ssl_verification.png)

Switch to the **Certificates** tab and add the development certificate with the following settings:

* **Host** `primelocal`
* **Port** `9443`
* **CRT File** `config/tls/devlocal-mtls.cer`
* **KEY File** `config/tls/devlocal-mtls.key`

![Postman client cert settings](./images/postman_client_cert.png)

### Postman Environment settings

You will need to configure the base url for development or other environment you plan to connect to. Click on the gear icon near the environment pull down in the upper right of the application.

![Postman open environment dialog](./images/postman_environment.png)

This will open the _Manage Environments_ dialog. Select **Add** in the lower right corner

![Postman environment dialog](./images/postman_manage_environment_dialog.png)

Fill in the following details in the add new dialog and click **Add**

* **Variable** `baseUrl`
* **Initial Value** `https://primelocal:9443/prime/v1`
* **Current Value** `https://primelocal:9443/prime/v1`

![Postman environment add dialog](./images/postman_manage_environment_add.png)

Once you have added this environment and closed the dialog select the new environment from the pull down.

![Postman select environment](./images/postman_set_environment.png)


## Using the Prime API Client


## Using the CLI Prime API Client

This document details how to test the Prime API locally using the Prime API Client.


## Requirements

You've successfully run the [Prime Docker](run-prime-docker.md) via `make run_prime_docker`. If you haven't, please follow [these instructions](#tbd)


## Sub-commands

- `fetch-mtos`
  * Fetches all the move task orders
- `update-mto-shipment` 
  * Updates an mto shipment with the data passed in
- `create-mto-service-item` 
  * Creates a new mto service item for a shipment

For more details on the endpoints targeted with these commands, view the [API Endpoints documentation](#api-endpoints).

## Testing Prime API: Fetch MTOS

1. Run this command:

    ```sh
    go run ./cmd/prime-api-client --insecure fetch-mtos | jq
    ```

2. If successful you should receive a response similar to:

    ```json
    [
      {
        "createdAt": "2020-01-22",
        "id": "5d4b25bb-eb04-4c03-9a81-ee0398cb7791",
        "isAvailableToPrime": true,
        "isCanceled": false,
        "moveOrderID": "6fca843a-a87e-4752-b454-0fac67aa4981",
        "mto_service_items": [{ ... }],
        "mto_shipments": [{ ... }],
        "payment_requests": [],
        "reference_id": "1234-4321",
        "updatedAt": "2020-01-22"
      },
      {...},
    ]
    ```

## Testing Prime API: Update MTO Shipment

Before updating a shipment, you need to figure out the ID, the MTO ID, and the ETag of the shipment you'll be updating. You can accomplish this by using the `fetch-mtos` sub-command. You must also have data to pass in the form of a JSON file. Data must have at least the ID and MTO ID. Additionally, any field you are attempting to update should be part of this data. For example:

```json
{
  "id": "df2725cf-ee88-4fe5-90e7-a693b551dd3a",
  "moveTaskOrderID": "5d4b25bb-eb04-4c03-9a81-ee0398cb7791",
  "actualPickupDate": "2020-03-25"
}
```

1. Run this command:

    ```sh
    go run ./cmd/prime-api-client --insecure update-mto-shipment --etag {ETAG} --filename {PATH TO FILE} | jq
    ```

2. If successful you should receive a response similar to:

    ```json
         {
            "actualPickupDate": "2020-03-25",
            "agents": [
              {
                "agentType": "RELEASING_AGENT",
                "createdAt": "0001-01-01",
                "email": "test@test.email.com",
                "firstName": "Test",
                "id": "b870fe0c-f2a1-4372-9d44-eaaf54a1b45d",
                "lastName": "Agent",
                "mtoShipmentID": "df2725cf-ee88-4fe5-90e7-a693b551dd3a",
                "updatedAt": "0001-01-01"
              },
              {...}
            ],
            "createdAt": "2020-03-25T15:42:28.992Z",
            "customerRemarks": "please treat gently",
            "destinationAddress": {...},
            "eTag": "MjAyMC0wMy0yNVQxNTo0MjoyOC45OTI1ODFa",
            "id": "df2725cf-ee88-4fe5-90e7-a693b551dd3a",
            "moveTaskOrderID": "5d4b25bb-eb04-4c03-9a81-ee0398cb7791",
             ...
          }
    ```

## Testing Prime API: Create MTO Service Item

Before creating a new MTO service item, you need to figure out the ID and the MTO ID of the shipment you'll be updating. You can accomplish this by using the `fetch-mtos` sub-command. You must also have data to pass in the form of a JSON file. Data must have at least the ID and MTO ID plus the Model Type, Pickup Postal Code, and Reason for the new service item. For example:

  ```json
 {
   "modelType": "MTOServiceItemDOFSIT",
   "moveTaskOrderID": "5d4b25bb-eb04-4c03-9a81-ee0398cb7791",
   "mtoShipmentID": "df2725cf-ee88-4fe5-90e7-a693b551dd3a",
   "pickupPostalCode": "90802",
   "reason": "sometimes stuff happens"
 }
  ```

  1. Run this command:

      ```sh
      go run ./cmd/prime-api-client --insecure create-mto-service-item --filename {PATH TO FILE} | jq
      ```

  2. If successful you should receive a response similar to:

      ```json
        {
          "pickupPostalCode": "90802",
          "reServiceCode": "DOFSIT",
          "reason": "sometimes stuff happens",
          "eTag": "MjAyMC0wMy0yNVQxNjowMTowMS41ODg0MTha",
          "id": "10873d77-b617-40a3-a66d-3b8f4389ba5e",
          "modelType": "MTOServiceItemDOFSIT",
          "moveTaskOrderID": "5d4b25bb-eb04-4c03-9a81-ee0398cb7791",
          "reServiceID": "998beda7-e390-4a83-b15e-578a24326937"
        }
      ```


## Quick Tricks

You've seen this at the beginning of each command:

```sh
go run ./cmd/prime-api-client
```

You can shorten it by doing the following

```sh
rm -f bin/prime-api-client
make bin/prime-api-client
```

Then every time you see `go run ./cmd/prime-api-client` you can replace it with simply `prime-api-client`. For example:

```shell script
prime-api-client --insecure fetch-mtos
```