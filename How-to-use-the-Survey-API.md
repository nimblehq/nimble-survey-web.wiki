# Steps
### 1. Get OAuth 2 Application credentials
### 2. Integrate with the following API collection:
*Postman:* https://documenter.getpostman.com/view/11835486/T1LJjTqj

*Environments:* 
- Production: `https://survey-api.nimblehq.co/`
- Staging: `https://nimble-survey-web-staging.herokuapp.com/`

*Authentication*:
- Use the credentials from step 1 to create a new account using Sign up endpoint
- All the authentication endpoints require OAuth 2 Application credentials

### 3. GraphQL (optional)
*Environments:* 
- Production: `https://survey-api.nimblehq.co/graphql`
- Staging: `https://nimble-survey-web-staging.herokuapp.com/graphql`

_Use the token from OAuth 2 API for authentication_

# Details
## OAuth Application
You need an OAuth Application credentials before using the API.
To get it, you can:
- Ask the manager
- Create it by yourself

### Create an OAuth Application credential
Links:
- [Production](https://survey-api.nimblehq.co/oauth/applications)
- [Staging](https://nimble-survey-web-staging.herokuapp.com/oauth/applications)

_This page has the basic authentication, and you can find the credential on 1Password_

The only required field is `Name`. You can use either your name or your email to create.

Then use the generated `UID` and `Secret` on the endpoints which require `client_id` and `client_secret`

# Nimble Survey API
## Postman collection
[Nimble Survey API Collection](https://nimblehq.postman.co/collections/11835486-63105f38-c20f-493d-b4d8-873a18c8d8c7?workspace=9daf6b25-882e-4ad0-8299-95529e2883ff)

## OAuth Authentication
We used OAuth2 to authenticate both RESTful APIs and GraphQL API

## Using APIs
The first thing is creating a new account with the above generated `UID` and `Secret`.

Then you can use that account to log in to the API via `/oauth/token` endpoint and get the access token.

Use that access token and send requests to the Nimble Survey

## GraphQL
You can use any GraphQL client to test the GraphQL

My recommendation is [Altair GraphQL Client](https://altair.sirmuel.design/)

The GraphQL endpoint: `{base-url}/graphql` with `{base-url}` is the corresponding URL of the current environment, you can find it in Postman

_Don't forget to add Authorization header with the Bearer access token before using GraphQL_