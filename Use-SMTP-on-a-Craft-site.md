SMTP stands for Simple Mail Transfer Protocol (SMTP). SMTP is the email protocol that allows you to send messages from one email account to another email account. If email notifications aren't being received from your website, you probably need to use SMTP for the email address.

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

For the variable values, use the SMTP details for the email address that you are using to send the emails. If you are working with a client, get them to ask their email provider these. 

Some hosting servers, like Krystal, block port 25, so use a different port.

To set up SMTP on your Craft site, do the following:
1. Log in to the Craft control panel on your local version of the site.
1. Go to the email settings (Settings > Email). 
1. Select “SMTP” as the transport type.
1. Add the following variables to the fields (leave “HTML Email Template” blank and timeout as “10”):
- System Email Address: $EMAIL_FROM
- Reply-To Address: $EMAIL_REPLYTO
- Sender Name: $EMAIL_SENDER_NAME
- Hostname: $EMAIL_HOSTNAME
- Port: $EMAIL_PORT
- Username: $EMAIL_USERNAME
- Password: $EMAIL_PASSWORD
- Encryption type: $EMAIL_ENCRYPTION
1. In the email settings, select “Test”.

## Use a Gmail email address
If the email address is set up in Gmail, use the following (from [Google’s documentation](https://developers.google.com/gmail/imap/imap-smtp)) in your .env file:
```
EMAIL_HOSTNAME=smtp.gmail.com
EMAIL_PORT=587
EMAIL_AUTHENTICATION=1
EMAIL_ENCRYPTION=tls
```

Use your full Gmail email address as the email username. The password is the one that you use to log in to Gmail for this email address.

If the test fails, this is usually because you need to allow less secure apps in your Gmail account. To do this, check the email account you used for an email from Google. If you get an email titled “Review blocked sign-in attempt”, click the link in the email to allow less secure apps in your Gmail account. If you didn’t get this email, you can access your account settings using one of these links: 
Less Secure Apps (Admin Side): https://admin.google.com/ac/security/lsa 
Less Secure Apps (Inbox Side): https://myaccount.google.com/lesssecureapps?pli=1

## Use SendGrid SMTP
If you’re using a SendGrid account to send emails, use the following in your .env file:
```
EMAIL_HOSTNAME=smtp.sendgrid.net
EMAIL_PORT=465
EMAIL_USERNAME=apikey
EMAIL_AUTHENTICATION=1
EMAIL_ENCRYPTION=ssl
```

Use the API key as the email password.

Details of how to set up the SendGrid API: https://docs.google.com/document/d/15ZYmrZbUOdtyIon6dgPoKl0dltQ0ajDvp6B4j-1QYow/edit?usp=sharing 

## Use Mailhog on your local site
In the .env file on the local site, use something like this:
```
EMAIL_HOSTNAME=localhost
EMAIL_PORT=1025
EMAIL_AUTHENTICATION=0
EMAIL_USERNAME=null
EMAIL_PASSWORD=null
EMAIL_ENCRYPTION=none
```

DDEV gives you a way of catching emails out of the box. If you trigger any emails from the local site, they will show up in Mailhog instead of being sent to their addressed recipients. Run the following command in your local site’s terminal to open the UI for Mailhog: `ddev launch -m`