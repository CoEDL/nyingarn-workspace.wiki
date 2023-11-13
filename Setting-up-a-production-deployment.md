- [Define a name](#define-a-name)
- [Set up Auth providers](#set-up-auth-providers)
  - [AAF Authentication](#aaf-authentication)
  - [Google Authentication](#google-authentication)
- [Set up your DNS names](#set-up-your-dns-names)
- [Get the required SSL certificates from letsencrypt](#get-the-required-ssl-certificates-from-letsencrypt)
- [Generate dhparams.pem for nginx](#generate-dhparamspem-for-nginx)
- [Setup the docker configuration](#setup-the-docker-configuration)
  - [Create the .env and configuration files](#create-the-env-and-configuration-files)
  - [Describo configuration](#describo-configuration)
  - [Workspace configuration](#workspace-configuration)
  - [Environment configuration](#environment-configuration)
- [First time setup](#first-time-setup)
  - [Set up postgres DB's](#set-up-postgres-dbs)
  - [Set up minio service accounts](#set-up-minio-service-accounts)
- [Starting the environment](#starting-the-environment)
- [Stopping the environment](#stopping-the-environment)
- [Restarting the environment](#restarting-the-environment)
- [Scaling out the service with kubernetes](#scaling-out-the-service-with-kubernetes)

Example configuration referenced in this document is @
[https://github.com/CoEDL/nyingarn-workspace/tree/master/production](https://github.com/CoEDL/nyingarn-workspace/tree/master/production).

# Architecture Schematic

![Nyingarn architecture](https://github.com/CoEDL/nyingarn-workspace/assets/2639995/2cffca37-a680-40e9-b413-11a1e3dd8dcb)


# Set up Auth providers

## AAF Authentication

If you want to use AAF authentication you will need to email the following to support. Be sure to
change the placeholders as required:

More information:
[https://support.aaf.edu.au/support/solutions/articles/19000096640-openid-connect-](https://support.aaf.edu.au/support/solutions/articles/19000096640-openid-connect-)

```
* redirect url: https://{SERVICE NAME}/callback-oauth-login
* descriptive name: {DESCRIPTIVE NAME FOR THIS SERVICE - e.g. nyingarn platform}
* org name: {ORGANISATION - the AAF org this service will be associated to}
* purpose: production
* keybase account: {YOUR KEYBASE USERNAME - this is how they pass you secrets}
```

## Google Authentication

Set up an OIDC via the google API Console. See
[https://developers.google.com/identity/protocols/oauth2/openid-connect](https://developers.google.com/identity/protocols/oauth2/openid-connect)

-   Go to the credentials tab and create a new OAuth 2.0 Client
-   Name as you wish: `{SERVICE NAME} makes sense`
-   Authorised Javascript Origins: `https://{SERVICE NAME}`
-   Authorised redirect URIs: `https://{SERVICE NAME}/callback-oauth-login`

# Set up your DNS names

This guide assumes you are running all of the containers on a single host or in a cluster behind a
single floating IP. Adjust accordingly if this is not the case.

Set up DNS records for:

- workspace.nyingarn.net
- repository.nyingarn.net


# Setup your server to run the workspace and repository

For this example we'll assume you are setting up the workspace and repository to run from the same virtual machine, in the path `/srv/nyingarn`

-   copy `${GITHUB SOURCE CODE}/production/*` -> `/srv/nyingarn/*`
-   copy `${GITHUB SOURCE CODE}/configuration/example-configuration.json` to `/srv/nyingarn/configuration/configuration.json` and edit as required
-   copy `${GITHUB SOURCE CODE}/configuration/error-definitions.json` to `/srv/nyingarn/configuration/error-definitions.json`
-   edit the `/srv/nyingarn/.env` file - be sure to fill to replace all instances of `{SET_THIS}`
-   npm install


# First time setup

You'll notice that there are 2 docker compose files. The file `docker-compose-01-base-services.yml`
starts up the supporting services. When setting up the environment for the first time, run
this compose file manually to start those services then do the following:

## Set up postgres DB's

Exec into the db container and connect to the postgres service to setup the required databases.

```
> docker exec it ${container id} bash
> psql postgres
$ create database nyingarn;
>
```

The postgres user is root and the password will be whatever you set in the .env file.


# Starting the environment

```
./workspace-init.sh start
```

Starts the base services and then after a brief pause, the workspace and repository containers.

# Stopping the environment

```
./workspace-init.sh stop
```

# Restarting the environment

```
./workspace-init.sh restart
```

# Maintenance mode

If you need to go into maintenance mode do the following:
* dump the letsencrypt certificates to file so they can be used by the maintenance web server:
  * `docker compose -f docker-compose-dump-certs.yml up && docker compose -f docker-compose-dump-certs.yml stop && docker compose -f docker-compose-dump-certs.yml rm -f`
  * Ctrl C to stop it - doesn't auto stop after dumping the certificates
* `./workspace-init.sh mon`: turns on maintenance mode (a simple html page is displayed at each url saying the sites are in maintenance)
* `./workspace-init.sh moff`: turn maintenance mode off and restart the application
