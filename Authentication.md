## Mutual TLS
When making web requests from a client (i.e. a web browser), it is extremely common for a client to verify that the server they are talking to is in fact the correct server. This is done by requesting a certificate from the server, and asking a Certificate Authority if that certificate is valid.

In some cases, it's preferable to perform this verification for not only the server, but the client as well. This is called Mutual TLS authentication, and requires the client to send a valid, signed certificate to the server with each request.

In order to interact with the MilMove API, you'll need to configure your API client to send a signed certificate for authentication in each request. Instructions to configure Postman are [here](#set-up-postman-for-mutual-tls).

## Local Setup
* #TODO: Make sure they have or know how to generate certificates for their dev environments.


## Set Up Postman for Mutual TLS
If you are planning to use [Postman](https://www.getpostman.com/) for testing the API you will need to make the following changes to support Mutual TLS.

### General Postman Settings

* Open the **Settings** panel
  * Click the wrench icon in the upper right corner > click **Settings**.

![Postman Settings Menu Upper Right Corner](https://github.com/transcom/prime_api_deliverable/blob/master/images/postman_settings_menu.png)

* Click on the **General** tab
* Toggle the switch for **SSL certificate verification** to **off**.

![Postman SSL certification verification switch](https://github.com/transcom/prime_api_deliverable/blob/master/images/postman_ssl_verification.png)

* Click on the **Certificates** tab
* Add the development certificate with the following settings:
  * **Host** `primelocal`
  * **Port** `9443`
  * **CRT File** `config/tls/devlocal-mtls.cer`
  * **KEY File** `config/tls/devlocal-mtls.key`

![Postman client cert settings](https://github.com/transcom/prime_api_deliverable/blob/master/images/postman_client_cert.png)

### Postman Environment settings

You will need to configure the base url for development or other environment you plan to connect to. Click on the gear icon near the environment pull down in the upper right of the application.

![Postman open environment dialog](https://github.com/transcom/prime_api_deliverable/blob/master/images/postman_environment.png)

This will open the _Manage Environments_ dialog. Select **Add** in the lower right corner

![Postman environment dialog](https://github.com/transcom/prime_api_deliverable/blob/master/images/postman_manage_environment_dialog.png)

Fill in the following details in the add new dialog and click **Add**

* **Variable** `baseUrl`
* **Initial Value** `https://primelocal:9443/prime/v1`
* **Current Value** `https://primelocal:9443/prime/v1`

![Postman environment add dialog](https://github.com/transcom/prime_api_deliverable/blob/master/images/postman_manage_environment_add.png)

Once you have added this environment and closed the dialog select the new environment from the pull down.

![Postman select environment](https://github.com/transcom/prime_api_deliverable/blob/master/images/postman_set_environment.png)
