Let's walk through setting up your environment to make your first API call to the Prime API.

1. [Install dependencies](#install-dependencies)
2. [Check out the MilMove project](#checkout-project)
2. [Run the Docker container](#run-prime-docker)
3. [Use the CLI Prime API Client](#run-prime-api-client)


## Install Dependencies
Required Libraries:
* [Homebrew](#homebrew)
* [Go](#go)
* [Docker](#docker)
* [Docker Compose](#docker-compose)
* [direnv](#direnv)
* [jq](#jq)
* [yarn](#yarn)


### Homebrew
* Use the following command to install Homebrew:
  * `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`
  * **Note**: You'll be prompted to install Xcode Command Line Tools if you don't have them already.

### Go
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
    
### Docker
* Install the Docker desktop app
  * Download the desktop app: https://www.docker.com/products/docker-desktop
  * Once downloaded, install and run. 
* Or install Docker via Homebrew
  * `brew cask install docker`
  * `open /Applications/Docker.app`

### Docker Compose
  * The Mac OS desktop app already includes Compose
  * For Windows, see Docker's installation instructions here: https://docs.docker.com/compose/install/

### direnv
  * `brew install direnv`
  * For direnv to work properly, it needs to be hooked into the shell.
    * Once the hook is configured, restart your shell for direnv to be activated.

#### BASH
Add the following line at the end of your `~/.bash_profile`:

`eval "$(direnv hook bash)"`

Make sure it appears even after rvm, git-prompt and other shell extensions that manipulate the prompt.

#### ZSH

Add the following line at the end of the ~/.zshrc file:

`eval "$(direnv hook zsh)"`


### jq
  * `brew install jq`

### yarn
  * `brew install yarn`


## Checkout Project
You can checkout this repository by running `git clone git@github.com:transcom/mymove.git`. Please check out the code in a directory like `~/Projects/mymove` and NOT in your $GOPATH. As an example:

```
mkdir -p ~/Projects
git clone git@github.com:transcom/mymove.git
cd mymove
```

### Local Env Variables
* Copy `.envrc.local.template` to `.envrc.local` if you do not already have `.envrc.local`.
  * `cp .envrc.local.template .envrc.local`

* Copying the `.envrc.local.template` gives you some environment variables needed to start using the application. But it is missing one value for `LOGIN_GOV_SECRET_KEY`. We need to generate a value for it which is a PEM encoded PKCS8 value.
  * Run `openssl pkcs8 -topk8 -inform pem -in private.txt -outform PEM -nocrypt -out private8.txt` which creates a `private8.txt` file in your current directory
  * Copy the value inside the created file and assign it to the `LOGIN_GOV_SECRET_KEY` located in the `.envrc.local`. It would look something like:
```
LOGIN_GOV_SECRET_KEY=$(cat <<EOM
{contents from private8.txt}
EOM
)
```
* `(Optional)`If you would like to create your own personal key/certs for `MOVE_MIL_DOD_TLS_KEY` and `MOVE_MIL_DOD_TLS_CERT` env vars
  * Open file `scripts/generate-devlocal-cert`
  * Replace contents of file with
```
#! /usr/bin/env bash

CA_KEY=temp-ca.key
CA_PEM=temp-ca.pem
CA_SRL=temp-ca.srl

# Generate the CA private key
openssl genrsa -out "${CA_KEY}" 2048

# Generate the CA root certificate
# Default subject fields
C="US"
ST="DC"
L="Washington"
CN="localhost"
openssl req -new -key "${CA_KEY}" -x509 -days 3652 -out "${CA_PEM}" -subj "/C=$C/ST=$ST/L=$L/O=$O/OU=$OU/CN=$CN"

# Generate devlocal cert
DEVLOCAL_CER=temp-devlocal.cer
DEVLOCAL_KEY=temp-devlocal.key
DEVLOCAL_CSR=temp-devlocal.csr

openssl req -nodes -new -keyout "${DEVLOCAL_KEY}" -out "${DEVLOCAL_CSR}" -subj "/C=$C/ST=$ST/L=$L/O=$O/OU=$OU/CN=$CN"
openssl x509 -req -in "${DEVLOCAL_CSR}" -CA "${CA_PEM}" -CAkey "${CA_KEY}" -CAcreateserial -out "${DEVLOCAL_CER}" -days 3652 -sha256
echo -n "SHA256 digest: "
openssl x509 -outform der -in "${DEVLOCAL_CER}" | openssl dgst -sha256

# Cleanup
rm -f "${DEVLOCAL_CSR}"
rm -f "${CA_SRL}"
```
  * Run `scripts/generate-devlocal-certs`
  * The script should create 4 new files `temp-ca.key`, `temp-ca.pem`, `temp-devlocal.cer`, `temp-devlocal.key`
  * Use these files for our env vars like so:
```
export MOVE_MIL_DOD_CA_CERT=$(cat "${MYMOVE_DIR}"/temp-ca.pem)
export MOVE_MIL_DOD_TLS_KEY=$(cat "${MYMOVE_DIR}"/temp-devlocal.key)
export MOVE_MIL_DOD_TLS_CERT=$(cat "${MYMOVE_DIR}"/temp-devlocal.cer)
```
 
* Re-run `direnv allow` to make use of the environment variables in the `.envrc`

* Modify `/etc/hosts` to include the `prime`, `office`, and `milmove` hosts.
```
  echo "127.0.0.1 primelocal" | sudo tee -a /etc/hosts
  echo "127.0.0.1 officelocal" | sudo tee -a /etc/hosts
  echo "127.0.0.1 milmovelocal" | sudo tee -a /etc/hosts
```

## Run Prime Docker
Make sure you've [installed the dependencies](#install-dependencies) before proceeding. From the `/mymove` directory, run:
`make run_prime_docker`

Wait for the script to finish running. When finished, you should see [#TODO--get expected view/text].

## Run Prime API Client
To verify your setup is working correctly, you can quickly test the API using the `prime-api-client` CLI tool. For this example, we'll GET `/move-task-orders`, which returns an array of all move task orders.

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

Congrats! You've made your first call to the Prime API. For more details on using the Prime API Client, visit the [Using the Prime API Client](https://github.com/transcom/prime_api_deliverable/wiki/Prime-API-Client) section. To learn more about available endpoints, visit [API Endpoints](https://github.com/transcom/prime_api_deliverable/wiki/API-Endpoints).

### Shutting down Docker
When you're finished testing, remember to shut down the server:

`make docker_compose_down`