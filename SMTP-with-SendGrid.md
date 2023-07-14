If you can't get the SMTP details for your email address, you could use SendGrid to send email notifications. You can send up to 100 emails per day for free. 

To set up an account:
1. Set up a free account on SendGrid using an email subaddress (e.g. lori+clientname@domainname.co.uk): https://sendgrid.com/ 
1. Click the verification email sent to the email address you used for the account.
1. When you try to log in again, it’ll force you to set up two-factor authentication (the only option they give you is to use a mobile phone number).

Or get the client to set up the account and then add you by doing the following in the account:
1. Select “Teammates” in the left sidebar.
1. Select “Add Teammate”.
1. Add the email address “lori+clientname@domainname.co.uk”.
1. Select “Invite”.

The verification sent when you are enabling SMTP seems to expire (when a client clicked it three days after it was sent it said that verification for that sender had failed). So make sure that the client is aware that they will need to do something on that day.

Then to enable SMTP in SendGrid:
1. In the SendGrid account, select “Email API” then “Integration guide”.
1. Select “SMTP Relay”.
1. Name the API key “Website CMS” and select “Create Key”.
1. Copy the API key (you won’t be able to access this later).
1. Select “Create a sender identity” and add the client’s email address as a sender. 
1. Email the client to ask them to click on the link labeled “Verify Single Sender” in the email from SendGrid.
1. The email sender will be verified a few minutes after clicking on the verification link.

If you have access to the DNS, you can authenticate the domain name to make sure that your emails don’t get stuck in spam:
1. In the SendGrid dashboard, select “Authenticate domain”.
1. Select the Domain Name Server (DNS) host used by the domain name.
1. Select “No” as the option for “Would you also like to brand the links for this domain?”

Use the following in your `.env` file with the API key as the email password:
```
EMAIL_HOSTNAME=smtp.sendgrid.net
EMAIL_PORT=465
EMAIL_USERNAME=apikey
EMAIL_AUTHENTICATION=1
EMAIL_ENCRYPTION=ssl
```

[See details about setting up SMTP in the Craft CMS](https://github.com/LorindaH/lorinda/wiki/Use-SMTP-on-a-Craft-site).

[See details about setting up SMTP in the WordPress CMS](https://github.com/LorindaH/lorinda/wiki/Use-SMTP-on-a-WordPress-site).