To get started with SMTP on your Craft site, add the following variables to your `.env` file:
```
EMAIL_HOSTNAME=
EMAIL_PORT=
EMAIL_AUTHENTICATION=
EMAIL_USERNAME=
EMAIL_PASSWORD=
EMAIL_SENDER_NAME=
EMAIL_FROM=
EMAIL_REPLYTO=
EMAIL_AUTHENTICATION=
EMAIL_ENCRYPTION=
```

For the variable values, use the SMTP details for the email address that you are using to send the emails. 

If you are working with a client, get them to ask their email provider for these. 

Some hosting servers, like Krystal, block port 25, so use a different port if you are given options.

I've documented more information about [using SMTP to send email notifications](https://github.com/LorindaH/lorinda/wiki/Use-SMTP-to-send-email-notifications), as well as how to use [Mailhog on your local site](https://github.com/LorindaH/lorinda/wiki/Use-Mailhog-to-send-emails-on-your-local-site).

To set up SMTP on your Craft site, do the following:
1. Log in to the Craft control panel on your local version of the site.
2. Go to the email settings (Settings > Email). 
3. Select “SMTP” as the transport type.
4. Add the following variables to the fields (leave “HTML Email Template” blank and timeout as “10”):
- System Email Address: $EMAIL_FROM
- Reply-To Address: $EMAIL_REPLYTO
- Sender Name: $EMAIL_SENDER_NAME
- Hostname: $EMAIL_HOSTNAME
- Port: $EMAIL_PORT
- Use authentication: $EMAIL_AUTHENTICATION
- Username: $EMAIL_USERNAME
- Password: $EMAIL_PASSWORD
- Encryption type: $EMAIL_ENCRYPTION
5. In the email settings, select “Test”.