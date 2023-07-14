A website not sending emails is a common issue. This means when someone fills in a form, you don’t receive the email notification to let you know it’s been submitted. This document has information to help you with troubleshooting and some workarounds. 

## Send via SMTP
Some hosting servers are not being configured to use the PHP mail() function. Even if they would allow it to work, many email service providers use a variety of tools to reduce email spam. These tools often try to detect that an email is originating from the location it claims to be originating from (and emails sent by websites fail this test).

SMTP (Simple Mail Transfer Protocol) is the industry standard for sending emails. Unlike the PHP mail function, SMTP uses proper authentication which increases email deliverability.

[Use SMTP to send email notifications](https://github.com/LorindaH/lorinda/wiki/Use-SMTP-to-send-email-notifications).

## Use the remote mail exchanger
Usually, the website is hosted on our hosting server, and email is set up by the client’s IT company and hosted on a separate server (e.g. Gmail). If the server that hosts the website thinks it also hosts the email, the email won’t get sent. 

To get the email sent, select “Remote Mail Exchanger” in the hosting settings (instead of "Local Mail Exchanger"). To do this, go to the Email section of the hosting control panel, and select “Email Routing”. These instructions are for cPanel, but other hosting control panels are similar (they may just word things a bit differently). For example, in Plesk, I unticked “Activate mail service on this domain” in the mail service settings.

## Mark it as not spam
Before you start troubleshooting, check that the email hasn’t been quarantined or gone into spam/junk mail folders. If it is in there, mark it as “not spam” or “not junk”, so that it won’t be placed there in the future.

## Set up “to” and “from” correctly
For security purposes, some hosts have specific criteria you need to meet before they will send the email (though I haven’t had these issues with our Simple Servers’ hosting).

Make sure you’re sending from an email on the website's domain name, e.g. if the website is on yourdomain.co.uk, send from contact@yourdomain.co.uk. Using any other email address greatly increases the chances that your email will appear in someone’s spam folder, and it also looks unprofessional. Make sure you enter the email address in the form’s advanced settings as if the field is left blank, email notifications will send from the WordPress admin email (the one in the WordPress dashboard under: General > Settings).

Make sure emails are sent “to” and “from” different email addresses. As an example, send to contact@yourdomain.co.uk and from admin@yourdomain.co.uk (not to contact@yourdomain.co.uk and from contact@yourdomain.co.uk). This also means the email notification may not send if you use the same email to test the forms that you have set up for the “from” email.

## Bypass SSL certificate
One of my sites set up on GoDaddy hosting couldn’t send email through the plugin. The SMTP debugging output included this:
`OpenSSL Error messages: error:14090086:SSL routines:SSL3_GET_SERVER_CERTIFICATE:certificate verify failed`

This error message means the SSL config of the server you are connecting to is invalid, misconfigured, or a self-signed certificate. The recommended fix is to replace the certificate with a good one, but the GoDaddy support team brushed me off, saying the email address worked so everything was fine. A fix is to allow insecure connections by adding this to the functions.php:
```
/* WP-Mail-SMTP Self-signed Certificate Patch */
add_filter( 'wp_mail_smtp_custom_options' , function( $phpmailer ){
	$phpmailer->SMTPOptions = array(
		'ssl' => array(
			'verify_peer' => false, 
			'verify_peer_name' => false,
			'allow_self_signed' => true
		)
	);
	return $phpmailer;
});
```

This fix from spreadsheetman.co.uk can also be [downloaded as a plugin](https://www.spreadsheetman.co.uk/wp-content/uploads/2017/04/wp-mail-smtp-ssc-patch.zip).