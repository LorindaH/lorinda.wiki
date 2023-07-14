SMTP stands for Simple Mail Transfer Protocol (SMTP). SMTP is the email protocol that allows you to send messages from one email account to another email account. If email notifications aren't being received from your website, you probably need to use SMTP.

## Change the email settings on a Craft site
Add the following variables to the .env file:
```
EMAIL_HOSTNAME=
EMAIL_PORT=
EMAIL_AUTHENTICATION=
EMAIL_USERNAME=
EMAIL_PASSWORD=
EMAIL_SENDER_NAME=
EMAIL_FROM=
EMAIL_REPLYTO=
EMAIL_ENCRYPTION=
```

For the variable values, use the SMTP details for the email address that you are using to send the emails. If you are working with a client, get them to ask their email provider for these. Some hosting servers, like Krystal, block port 25, so use a different port if they give you options.

I've also documented some information about using [Gmail for SMTP](https://github.com/LorindaH/lorinda/wiki/SMTP-with-Gmail) or [SendGrid for SMTP](https://github.com/LorindaH/lorinda/wiki/SMTP-with-SendGrid), as well as how to use [Mailhog on your local site](https://github.com/LorindaH/lorinda/wiki/Use-Mailhog-to-send-emails-on-your-local-site).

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
- Username: $EMAIL_USERNAME
- Password: $EMAIL_PASSWORD
- Encryption type: $EMAIL_ENCRYPTION
5. In the email settings, select “Test”.
