Regardless of using the REST or GraphqQL endpoints, a client must have a valid OAuth 2 token.

## OAuth 2 Application Credentials

Each client must have its own set of ID and secret. You can either request us to create it or do it on your own.

### Create an OAuth 2 Application Credential

Use the following links to access the web UI:

- [Production](https://survey-api.nimblehq.co/oauth/applications)
- [Staging](https://nimble-survey-web-staging.herokuapp.com/oauth/applications)

🔐  These pages are basic-auth protected. Credentials can be found in Nimble 1Password.

## User Authentication

- Use the OAuth 2 application credentials to create a new account via the [Sign up endpoint](https://documenter.getpostman.com/view/11835486/UVsPNPfU#daa23571-75ab-4a34-b7e0-1e3f264e316f)
- Use the OAuth 2 application credentials to sign in the newly created user via the [Sign in endpoint](https://documenter.getpostman.com/view/11835486/UVsPNPfU#5e3f9e18-3e0b-4c78-b71c-9b6daf905516)
- The sign in response will include a user token required for all endpoints