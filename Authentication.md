## Mutual TLS
When making web requests from a client (i.e. a web browser), it is extremely common for a client to verify that the server they are talking to is in fact the correct server. This is done by requesting a certificate from the server, and asking a Certificate Authority if that certificate is valid.

In some cases, it's preferable to perform this verification for not only the server, but the client as well. This is called Mutual TLS authentication, and requires the client to send a valid, signed certificate to the server with each request.

In order to interact with the MilMove API, you'll need to configure your API client to send a signed certificate for authentication in each request. Instructions to configure Postman are [here](#set-up-postman-for-mutual-tls).

## Set Up Postman for Mutual TLS
If you are planning to use [Postman](https://www.getpostman.com/) for testing the API you will need to make the following changes to support Mutual TLS.

* [General Postman Settings](#general-postman-settings)
* [Postman Environment Settings](#postman-environment-settings)



### General Postman Settings

* Open the **Settings** panel
  * Click the wrench icon in the upper right corner > click **Settings**.


<img src="https://github.com/transcom/prime_api_deliverable/blob/master/images/postman_settings_menu.png" width="75%" alt="Postman Settings Menu Upper Right Corner">


* Click on the **General** tab
* Toggle the switch for **SSL certificate verification** to **off**.


<img src="https://github.com/transcom/prime_api_deliverable/blob/master/images/postman_ssl_verification.png" width="75%" alt="Postman SSL certification verification switch">


* Click on the **Certificates** tab
* Add the development certificate with the following settings:
  * **Host** `primelocal`
  * **Port** `9443`
  * **CRT File** `config/tls/devlocal-mtls.cer`
  * **KEY File** `config/tls/devlocal-mtls.key`


<img src="https://github.com/transcom/prime_api_deliverable/blob/master/images/postman_client_cert.png" width="75%" alt="Postman client cert settings">



### Postman Environment settings

You'll need to configure the **base url** for your environments: One for the main, production-ready [Prime API](https://github.com/transcom/mymove/blob/master/swagger/prime.yaml), and one for the [Support API](https://github.com/transcom/mymove/blob/master/swagger/support.yaml), which provides non-production endpoints to help with development.

#### Prime API Environment
* Click on the **gear icon** in the right-hand corner near the top of the window. 
  * It's located below the environment dropdown menu in the upper right of the application.

![Postman open environment dialog](https://github.com/transcom/prime_api_deliverable/blob/master/images/postman_environment.png)

* This will open the **Manage Environments** modal. Click **Add** in the lower right corner.

<img src="https://github.com/transcom/prime_api_deliverable/blob/master/images/postman_manage_environment_dialog.png" width="50%" alt="Postman environment dialog">


* For **Environment Name**, use something recognizable such as "Prime API Development".
* Fill in the following values in the table provided:
  * **Variable** `baseUrl`
  * **Initial Value** `https://primelocal:9443/prime/v1`
  * **Current Value** `https://primelocal:9443/prime/v1`
* Click **Add**. Close the modal dialog.

<img src="https://github.com/transcom/prime_api_deliverable/blob/master/images/postman_manage_environment_add.png" width="50%" alt="Postman environment add dialog">

* Select the new environment from the environment dropdown menu in the top right corner of the application (to the left of the gear icon used previously).

* **You're good to go!** Now you can start making requests to the Prime API using Postman.

#### Support API Environment
Repeat the same process as setting up your Prime API environment, changing the following values in the Manage Environment modal:

* For **Environment Name**, use something recognizable such as "Support API Development".
* Fill in the following values in the table provided:
  * **Variable** `baseUrl`
  * **Initial Value** `https://primelocal:9443/support/v1`
  * **Current Value** `https://primelocal:9443/support/v1`
* Click **Add**. Close the modal dialog.

#### Joint Prime & Support Environment (Optional)
It is possible to set up one environment to handle both the Prime and Support APIs. This can be advantageous because it eliminates the need to switch the environment selected frequently during testing. However, it does require a few extra setup steps. 

Repeat the same process as above. When you reach the step of creating your environment, add two extra variables with the following values: 

* **Variable 1** - `baseUrl` | **Initial Value** - `https://primelocal:9443` | **Current Value** - `https://primelocal:9443`
* **Variable 2** - `prime` | **Initial Value** - `prime/v1` | **Current Value** - `prime/v1`
* **Variable 3** - `support` | **Initial Value** - `support/v1` | **Current Value** - `support/v1`

<img src="https://github.com/transcom/prime_api_deliverable/blob/sw-mb-2565-joint-postman-env/images/postman-alt-env-1.jpg" width="70%" alt="Postman joint environment setup">

Now when you select a Prime API endpoint, you will need to make the url look like `{{baseUrl}}/{{prime}}/<endpoint path>`. Once you change this, click “Save” on the far right so that you will not have to change this format again.

<img src="https://github.com/transcom/prime_api_deliverable/blob/sw-mb-2565-joint-postman-env/images/postman-alt-env-2.jpg" width="80%" alt="Postman joint environment prime url">

For a Support API endpoint, you should do the same but with `{{support}}` in the place of `{{prime}}`.

<img src="https://github.com/transcom/prime_api_deliverable/blob/sw-mb-2565-joint-postman-env/images/postman-alt-env-3.jpg" width="60%" alt="Postman joint environment support url">


----

[Return to top](#wiki-wrapper)
