- [Define a name](#define-a-name)
- [Set up Auth providers](#set-up-auth-providers)
  - [AAF Authentication](#aaf-authentication)
  - [Google Authentication](#google-authentication)
- [Set up your DNS names](#set-up-your-dns-names)
- [Setup the docker configuration](#setup-the-docker-configuration)
- [Get the required SSL certificates from letsencrypt](#get-the-required-ssl-certificates-from-letsencrypt)
- [Generate dhparams.pem for nginx](#generate-dhparamspem-for-nginx)
- [Set up the application config file](#set-up-the-application-config-file)
- [Set up minio service accounts](#set-up-minio-service-accounts)
- [Manage the service](#manage-the-service)
-

# Define a name

You need to determine the URL where this app is to be hosted before you do anything else. The config
files and documentation will refer to `workspace.nyingarn.net` - adjust as required.
`{SERVICE NAME}` will be used to refer to this name in the documentation.

# Set up Auth providers

## AAF Authentication

If you want to use AAF authentication you will need to email the following to support. Be sure to
change the placeholders as required:

More information:
[https://support.aaf.edu.au/support/solutions/articles/19000096640-openid-connect-](https://support.aaf.edu.au/support/solutions/articles/19000096640-openid-connect-)

```
* redirect url: https://{SERVICE NAME}/callback-aaf-login
* descriptive name: {DESCRIPTIVE NAME FOR THIS SERVICE - e.g. nyingarn platform}
* org name: {ORGANISATION - the AAF org this service will be associated to}
* purpose: production
* keybase account: {YOUR KEYBASE USERNAME - this is how they pass you secrets}
```

## Google Authentication

Set up an OIDC via the google API Console. See
[https://developers.google.com/identity/protocols/oauth2/openid-connect](https://developers.google.com/identity/protocols/oauth2/openid-connect)

-   Go to credentials tab and create a new OAuth 2.0 Client
-   Name as you wish: `{SERVICE NAME} makes sense`
-   Authorised Javascript Origins: `https://{SERVICE NAME}`
-   Authorised redirect URIs: `https://{SERVICE NAME}/callback-google-login`

# Set up your DNS names

This guide assumes you are running all of the containers on a single host or in a cluster behind a
single floating IP. Adjust accordingly if this is not the case.

Set up DNS records for:

-   {SERVICE NAME}
-   s3.{SERVICE DOMAIN NAME}
-   s3-console.{SERVICE DOMAIN NAME}
-   tus.{SERVICE DOMAIN NAME}

# Setup the docker configuration

-   Copy the production folder to your server
-   adjust the endpoint names in the `nginx-*` files to match the names you defined above.
-   setup up the required variables - look for `{SET THIS...}`
    -   Set a password on the db container
    -   Set that same password on the API container at DB_PASSWORD
    -   Set a root password on the minio container
    -   Update the hostname in MINIO_BROWSER_REDIRECT_URL on the minio container

# Get the required SSL certificates from letsencrypt

Be sure to replace:

-   `{your email}` with your email address
-   `{folder}` with a path to a folder you can mount into a docker container. You can use the
    default of letsencrypt but I find it useful to keep the letsencrypt config near the rest of my
    docker config which is usually somewhere in /srv.

```
>  \sudo certbot certonly --standalone --agree-tos -m {your email} --config-dir {folder} -n -d {SERVICE NAME}
>  \sudo certbot certonly --standalone --agree-tos -m {your email} --config-dir {folder} -n -d s3.{SERVICE DOMAIN NAME}
>  \sudo certbot certonly --standalone --agree-tos -m {your email} --config-dir {folder} -n -d s3-console.{SERVICE DOMAIN NAME}
>  \sudo certbot certonly --standalone --agree-tos -m {your email} --config-dir {folder} -n -d tus.{SERVICE DOMAIN NAME}
```

# Generate dhparams.pem for nginx

Generate Diffie-Hellman params for nginx in the docker folder with the rest of the configuration.

```
> openssl dhparam -out dhparam.pem 2048
```

# Set up the application config file

-   Copy `configuration/example-configuration.json` to the docker folder
-   name as `configuration.json`
-   revise the content with the information above.

# Set up minio service accounts

In order for tus to talk to minio you need to create service accounts. To do this:

-   Start the environment with `docker-compose up`
-   Log in to minio @ `https://s3-console.{SERVICE DOMAIN NAME}`
-   `Create Service Account` on the Service Accounts tab
-   Note the `Access Key` and `Secret Key` in the docker compose file on the tus container at
    `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` respectively.
-   Stop and restart the service. As these are environment variables you need to do this for the tus
    container to see them. This is also required if you ever change these credentials.

# Manage the service

Assuming you re-name `docker-compose.production.yml` to `docker-compose.yml` you can then use normal
compose commands to manage the environment.

```
> docker-compose up -d
```
