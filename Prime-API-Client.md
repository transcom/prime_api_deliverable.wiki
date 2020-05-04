The Prime API Client, or `prime-api-client`, is a command-line tool for making calls to the Prime API. This section details how to use the client to make API calls locally.

Please note that you may generate a starter API client in many mainstream languages. To do so, visit the [Swagger editor website](https://editor.swagger.io/), paste the contents of `transcom/mymove/swagger/prime.yaml` in the editor, and click on `Generate Client`.


## Requirements
You've successfully run the [Prime Docker](https://github.com/transcom/prime_api_deliverable/wiki/Getting-Started#run-prime-docker) via `make run_prime_docker`.


## Setup
* Compile `prime-api-client` binary

```bash
rm -f bin/prime-api-client
make bin/prime-api-client
```

* To test, run `prime-api-client` in your shell. You'll see the available commands and optional flags:


```
Prime API client

Usage:
  prime-api-client [command]

Available Commands:
  completion                             Generates bash completion scripts
  create-mto-service-item                Create mto service item
  create-payment-request                 Create payment request
  fetch-mtos                             fetch mtos
  help                                   Help about any command
  support-create-mto                     Create a MoveTaskOrder
  support-get-mto                        Get an individual mto
  support-make-mto-available-to-prime    Make mto available to prime
  support-patch-mto-shipment-status      Update MTO shipment status for prime
  support-update-mto-service-item-status Update service item status
  support-update-payment-request-status  Update payment request status for prime
  update-mto-shipment                    update mto shipment
  update-post-counseling-info            update post counseling info

Flags:
      --cac                   Use a CAC for authentication
      --certlabel string      Smart card: label of the public cert (default "Certificate for PIV Authentication")
      --certpath string       Path to the public cert (default "./config/tls/devlocal-mtls.cer")
  -v, --debug-logging         log messages at the debug level.
  -h, --help                  help for prime-api-client
      --hostname string       The hostname to connect to (default "primelocal")
      --insecure              Skip TLS verification and validation
      --keylabel string       Smart card: label of the private key (default "PIV AUTH key")
      --keypath string        Path to the private key (default "./config/tls/devlocal-mtls.key")
      --pkcs11module string   Smart card: Path to the PKCS11 module to use (default "/usr/local/lib/pkcs11/opensc-pkcs11.so")
      --port int              The port to connect to (default 9443)
      --tokenlabel string     Smart card: name of the token to use

Use "prime-api-client [command] --help" for more information about a command.
```

## jq Library
The tool uses the jq library to process JSON on the command line, which was installed as a dependency for the Prime Docker. In the following examples, you'll see ` | jq` added on to the end of all commands.

## Commands

| Commands | API Endpoint| Description|
| ------------- | ------------- | ------------- |
| `create-mto-service-item` | `POST /move-task-orders/{moveTaskOrderID}/mto-shipments/{mtoShipmentID}/mto-service-items` | `Create mto service item`|
| `create-payment-request` | `POST /payment-requests` | `Create payment request`|
| `update-mto-shipment` | `PUT /mto-shipments/{mtoShipmentID}` | `update mto shipment`|
| `update-post-counseling-info` | | `update post counseling info`|
| `fetch-mtos` | `GET /move-task-orders` | `Fetch mtos`|
| `support-create-mto` | | `Create a MoveTaskOrder`|
| `support-get-mto` | | `Get an individual mto`|
| `support-make-mto-available-to-prime` | | `Make mto available to prime`|
| `support-patch-mto-shipment-status` | | `Update MTO shipment status for prime`|
| `support-update-mto-service-item-status` | | `Update service item status`|
| `support-update-payment-request-status` | | `Update payment request status for prime`|




For additional details on the endpoints, view the [API Endpoints documentation](https://github.com/transcom/prime_api_deliverable/wiki/API-Endpoints).

----
## Usage

The Prime API client works by sending an http request to a running server. To use the client, you must run the server locally before attempting to send a request to the API endpoint. 

Once the local development server is running, you may use the client in an insecure mode. 
`prime-api-client --insecure`

This will default to contacting the locally running server at `primelocal:9443`

A simple command like `fetch-mtos` requires no parameters, headers or body in the http request.

## Command: `fetch-mtos`
* Fetches all move task orders
  * `GET /move-task-orders`

### Usage
In your shell, run:

```bash
 prime-api-client --insecure fetch-mtos | jq
```

Sample output:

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

### Flags
  * `--insecure` - Skips TLS verification if you do not have a CAC

----

## Command: `update-mto-shipment`
* Updates an existing mto shipment
  * `PUT /mto-shipments/{mtoShipmentID}`

### Usage
In your shell, run:

```bash
prime-api-client --insecure update-mto-shipment --etag {ETAG} --filename {PATH TO FILE} | jq
```

Sample Output:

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

### Required Data (#TODO - Refactor)
Before updating a shipment, you need to figure out the ID and the eTag of the shipment you'll be updating. You can accomplish this by using the `fetch-mtos` sub-command. You must also have data to pass in the form of a JSON file. Data must have at least the ID of the MTO Shipment being updated. Additionally, any field you are attempting to update should be part of this data. For example:

```json
{
  "id": "df2725cf-ee88-4fe5-90e7-a693b551dd3a",
  "actualPickupDate": "2020-03-25"
}
```

There are some fields that _cannot_ be updated using this endpoint. They should not be included in this JSON file. To see the list of fields that may be updated, please build and view the API documentation for this endpoint using [these instructions](https://github.com/transcom/prime_api_deliverable/wiki/API-Endpoints).

### Flags
  * `--insecure` - Skips TLS verification if you do not have a CAC
  * `--filename {PATH/TO/FILE}` - JSON file containing data required for API call

---

## Command: `create-mto-service-item`
* Creates a new mto service item for a shipment
  * `POST /move-task-orders/{moveTaskOrderID}/mto-shipments/{mtoShipmentID}/mto-service-items`


### Usage
In your shell, run:
```bash
  prime-api-client --insecure create-mto-service-item --filename {PATH TO FILE} | jq
```
Sample Output:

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

### Required Data (#TODO - Refactor)
Before creating a new MTO service item, you need to figure out the ID and the MTO ID of the shipment you'll be updating. You can accomplish this by using the `fetch-mtos` command. You must also have data to pass in the form of a JSON file. Data must have at least the ID and MTO ID plus the Model Type, Pickup Postal Code, and Reason for the new service item. For example:

  ```json
 {
   "modelType": "MTOServiceItemDOFSIT",
   "moveTaskOrderID": "5d4b25bb-eb04-4c03-9a81-ee0398cb7791",
   "mtoShipmentID": "df2725cf-ee88-4fe5-90e7-a693b551dd3a",
   "pickupPostalCode": "90802",
   "reason": "sometimes stuff happens"
 }
  ```


### Flags
  * `--insecure` - Skips TLS verification if you do not have a CAC
  * `--filename {PATH/TO/FILE}` - JSON file containing data required for API call


