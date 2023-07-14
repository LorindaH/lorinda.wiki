If the email address you are sending emails from is set up in Gmail, use the following SMTP details (from [Google’s documentation](https://developers.google.com/gmail/imap/imap-smtp)):
* Hostname: smtp.gmail.com
* Port: 587
* Authentification: Yes
* Encryption: TLS
* Username: your full Gmail email address 
* Password: the one that you use to log in to Gmail for this email address

If the test fails, this is usually because you need to allow less secure apps in your Gmail account. To do this, check the email account you used for an email from Google. If you get an email titled “Review blocked sign-in attempt”, click the link in the email to allow less secure apps in your Gmail account. If you didn’t get this email, you can access your account settings using one of these links: 
- If you are a Google Workspace admin: https://admin.google.com/ac/security/lsa 
- If you are the inbox owner: https://myaccount.google.com/lesssecureapps?pli=1

If you're using variables in a `.env` file, use the following:

```
EMAIL_HOSTNAME=smtp.gmail.com
EMAIL_PORT=587
EMAIL_AUTHENTICATION=1
EMAIL_ENCRYPTION=tls
```

[See details about setting up SMTP in the Craft CMS](https://github.com/LorindaH/lorinda/wiki/Use-SMTP-on-a-Craft-site).

[See details about setting up SMTP in the WordPress CMS](https://github.com/LorindaH/lorinda/wiki/Use-SMTP-on-a-WordPress-site).