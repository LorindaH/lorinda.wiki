In the .env file on the local site, use something like this to send emails:
```
EMAIL_HOSTNAME=localhost
EMAIL_PORT=1025
EMAIL_AUTHENTICATION=0
EMAIL_USERNAME=null
EMAIL_PASSWORD=null
EMAIL_ENCRYPTION=none
```

DDEV gives you a way of catching emails out of the box. If you trigger any emails from the local site, they will show up in Mailhog instead of being sent to their addressed recipients. Run the following command in your local site’s terminal to open the UI for Mailhog: `ddev launch -m`