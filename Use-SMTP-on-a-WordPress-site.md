For WordPress sites, we can set up SMTP using a plugin like WP Mail SMTP (originally created by Callum Macdonald, now owned and maintained by the team behind WP Forms): https://wordpress.org/plugins/wp-mail-smtp/

Use the following in the email settings (Settings > Email):
* Mailer: Send all WordPress emails via SMTP.
* Return Path: Set the return path to match the 'From Email'

The return path is the address to which any undeliverable message notices (usually known as bounces) are sent. By enabling the return path, those emails will be sent to the email address you entered in the 'From Email' field.

For the rest of the options, use the SMTP details for the email address that you are using to send the emails. 

If you are working with a client, get them to ask their email provider for these.

Some hosting servers, like Krystal, block port 25, so use a different port if you are given options.

I've documented more information about [using SMTP to send email notifications](https://github.com/LorindaH/lorinda/wiki/Use-SMTP-to-send-email-notifications).