## Environments

- Production: `https://survey-api.nimblehq.co/`
- Staging: `https://nimble-survey-web-staging.herokuapp.com/`

## Authentication

[Doorkeeper](https://github.com/doorkeeper-gem/doorkeeper) provides all OAuth 2 functionality. 

💡 Refer to [this page](https://github.com/nimblehq/nimble-survey-web/wiki/Authentication) for instructions on how to make authenticated API requests.

## Structure

The application follows the standard [JSON API spec](https://jsonapi.org/) v1.

It's recommended for client applications to either use [a third-party or custom adapter](https://jsonapi.org/implementations/) to deserialize JSON API responses with ease. 

### Android

Refer to this list of adapters for [Android](https://jsonapi.org/implementations/#client-libraries-android).

### iOS

Refer to this list of adapters for [iOS](https://jsonapi.org/implementations/#client-libraries-ios).