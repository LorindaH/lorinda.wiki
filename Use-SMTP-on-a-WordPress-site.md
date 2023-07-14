For WordPress sites, we can set up SMTP using a plugin like WP Mail SMTP (originally created by Callum Macdonald, now owned and maintained by the team behind WP Forms): https://wordpress.org/plugins/wp-mail-smtp/

In the email settings (Settings > Email) use the following:
* From Email: [your email address]
* Mailer: Send all WordPress emails via SMTP.
* Return Path: Set the return path to match the From Email

The return path is the address to which any undeliverable message notices, usually known as bounces are sent. By enabling the return path, those emails will be sent to the email address you entered in the From Email field above.

I've documented information about using [Gmail for SMTP](https://github.com/LorindaH/lorinda/wiki/SMTP-with-Gmail) and [SendGrid for SMTP](https://github.com/LorindaH/lorinda/wiki/SMTP-with-SendGrid).