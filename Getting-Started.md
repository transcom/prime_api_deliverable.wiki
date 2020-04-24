To develop using the Prime API, you'll need to do three things:

1. Install dependencies
2. Run the Docker container
3. Use Postman or the CLI API client to make API calls


## Install Dependencies
You'll need to clone the MyMove code base to your local machine and install the necessary dependencies, but we'll use Docker to set up your environment, databases, and apps.

* Go to the [MyMove repo](https://github.com/transcom/mymove) and `$ git clone git@github.com:transcom/mymove.git`

* Homebrew
  * Use the following command `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
* Go
  * `brew install go`
  * **Notes**:
    * Current Go version:  go1.14 (released 2020/02/25)
    *  We normally use the latest version of Go unless there's a known conflict (which will be announced by the team) or if we're in the time period just after a new version has been released.
    * If you have previously modified your PATH to point to a specific version of go, make sure to remove that. This would be either in your `.bash_profile` or `.bashrc`, and might look something like `PATH=$PATH:/usr/local/opt/go@1.12/bin`.
  * Add the following to your `.bash_profile`:
    * `export GOPATH=${GOPATH:-$(go env GOPATH)}`
    * `export PATH=$(go env GOPATH)/bin:$PATH`
  * Apply the changes to your shell:
    * `source ~/.bash_profile`
    
* Docker
  * Download the desktop app: https://www.docker.com/products/docker-desktop
  * Once downloaded, install and run. 

* Docker Compose
  * The Mac OS desktop app already includes Compose
  * For Windows, see Docker's installation instructions here: https://docs.docker.com/compose/install/

* direnv
  * `direnv` should already be included as part of Homebrew. If you have any issues using the `direnv` command, please refer to these installation instructions: https://direnv.net/docs/installation.html

* jq
`brew install jq`

* yarn
`brew install yarn`


## Checkout Project
You can checkout this repository by running `git clone git@github.com:transcom/mymove.git`. Please check out the code in a directory like `~/Projects/mymove` and NOT in your $GOPATH. As an example:

```
mkdir -p ~/Projects
git clone git@github.com:transcom/mymove.git
cd mymove
```

### Local Env Variables
* Copy `.envrc.local.template` to `.envrc.local` if you do not already have `.envrc.local`.
  `cp .envrc.local.template .envrc.local`

* Modify `/etc/hosts` to include the `prime`, `office`, and `milmove` hosts.
```
  echo "127.0.0.1 primelocal" | sudo tee -a /etc/hosts
  echo "127.0.0.1 officelocal" | sudo tee -a /etc/hosts
  echo "127.0.0.1 milmovelocal" | sudo tee -a /etc/hosts
```

## Run Prime Docker
From the `/mymove` directory, run:
`make run_prime_docker`

Wait for the script to finish running. To verify your setup is working correctly, you can quickly test the API using the `prime-api-client` cli tool.

Run:
`go run ./cmd/prime-api-client --insecure fetch-mtos`

You should see a response similar to:
```
   [
        {
          "createdAt": "2020-03-23",
          "id": "c66e2e16-4b3c-467b-a3a8-c80e46135dd2",
          "isAvailableToPrime": true,
          "isCanceled": false,
          "moveOrder": {
            "confirmationNumber": "GBQP4Q",
            "customer": {
              "branch": "COAST_GUARD",
              "currentAddress": {
                "city": "",
                "id": "00000000-0000-0000-0000-000000000000",
                "postalCode": "",
                "state": "",
                "streetAddress1": ""
              },
              ...
        },
        ...
    ]
```

Congrats! You've made your first call to the Prime API. For more details on using the prime-api-client, visit the [Using the Prime API Client](#prime-api-client) section.

### Shutting down Docker
When you're finished testing, remember to shut down the server:

`make docker_compose_down`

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
