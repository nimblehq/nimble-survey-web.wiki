The project uses Mailgun as the email service provider.

## Staging
On staging, the application uses the Mailgun add-on from Heroku add-ons section.

![Mailgun add-on](assets/images/infrastructure/mailgun-addon-staging.png)

_All the needs will be added automatically._

## Production
On production, use directly from Mailgun.

The mailgun domain is `mg.survey-api.nimblehq.co`.

You can change the domain settings on the Mailgun dashboard.

🔐  Credentials can be found in Nimble 1Password.

**Need to set the following environment variables on Heroku configuration:**

```
- MAILGUN_SMTP_LOGIN
- MAILGUN_SMTP_PASSWORD
- MAILGUN_SMTP_SERVER
- MAILGUN_SMTP_PORT
```

_These values can be found at [domain settings](https://app.mailgun.com/app/sending/domains/mg.survey-api.nimblehq.co/credentials)._
