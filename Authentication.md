Regardless of using the REST or GraphqQL endpoints, a client must have a valid OAuth 2 token.

## OAuth 2 Application Credentials

Each client must have its own set of ID and secret. You can either request us to create it or do it on your own.

### Create an OAuth 2 Application Credential

Use the following links to access the web UI:

- [Production](https://survey-api.nimblehq.co/oauth/applications)
- [Staging](https://nimble-survey-web-staging.herokuapp.com/oauth/applications)

🔐  These pages are basic-auth protected. Credentials can be found in Nimble 1Password.

## User Authentication

- Use the OAuth 2 application credentials to create a new account via the [Sign up endpoint](https://documenter.getpostman.com/view/11835486/UVsPNPfU#36fee165-afbe-4ab7-9b8b-7ad27276782b)
- Use the OAuth 2 application credentials to sign in the newly created user via the [Sign in endpoint](https://documenter.getpostman.com/view/11835486/UVsPNPfU#77974979-334f-4518-8d32-a0c0d87f1c40)
- The sign in response will include a user token required for all endpoints