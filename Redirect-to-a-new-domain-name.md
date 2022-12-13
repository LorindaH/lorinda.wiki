Add the code below to your htaccess file. Make sure the old domain name’s DNS settings point to the server that the htaccess file is on. So, if you point the old domain name at the new hosting account you can add an htaccess rule on the new domain to ensure that it redirects correctly to the new domain.

When you’re done, use a redirect checker like [redirect-checker.org](http://www.redirect-checker.org/index.php) to make sure everything's working properly.

```
# Redirect from an old domain to a new domain
RewriteEngine on
RewriteBase /
RewriteRule (.*) http://www.newdomain.com/$1 [L,R=301]

# Redirect to the www location
RewriteEngine on
RewriteCond %{HTTP_HOST} ^domain\.com$
RewriteRule ^(.*)$ "https\:\/\/www\.domain\.com\/$1" [L,R=301]

# Redirect to the non-www location
RewriteEngine on
RewriteCond %{HTTP_HOST} ^www.domain.com [NC]
RewriteRule ^(.*)$ http://domain.com/$1 [L,R=301]

# Redirect to the www location with a subdirectory
RewriteEngine on
RewriteBase /
RewriteCond %{HTTP_HOST} domain.com [NC]
RewriteRule ^(.*)$ http://www.domain.com/directory/index.html [R=301,NC]

# Redirect from old domain to new domain with full path and query string
Options +FollowSymLinks
RewriteEngine On
RewriteRule ^(.*) http://www.newdomain.com%{REQUEST_URI} [R=302,NC]

# Redirect from old domain with subdirectory to new domain without subdirectory including full path and query string
Options +FollowSymLinks
RewriteEngine On
RewriteCond %{REQUEST_URI} ^/subdirname/(.*)$
RewriteRule ^(.*) http://www.newdomain.com/%1 [R=302,NC]
```

- Original URL: http://www.example.com/index.php?id=1
- Desired destination URL: http://www.example.com/path-to-new-location/
```
# Rewrite and redirect URLs with query parameters (files placed in the root directory)
RewriteEngine on
RewriteCond %{QUERY_STRING} id=1
RewriteRule ^index\.php$ /path-to-new-location/? [L,R=301]
```

- Original URL: http://www.example.com/sub-dir/index.php?id=1
- Desired destination URL: http://www.example.com/path-to-new-location/
```
# Redirect URLs with query parameters (files placed in a subdirectory)
RewriteEngine on
RewriteCond %{QUERY_STRING} id=1
RewriteRule ^sub-dir/index\.php$ /path-to-new-location/? [L,R=301]
```

- Original URL: http://www.example.com/old-page/
- Desired destination URL: http://www.example.com/new-page/
```
# Redirect one clean URL to a new clean URL:
RewriteEngine On
RewriteRule ^old-page/?$ $1/new-page$2 [R=301,L]
```

- Original URL: http://www.example.com/index.php?id=100
- Desired destination URL: http://www.example.com/100/
```
# Rewrite and redirect URLs with query parameter to directory-based structure, retaining query string in URL root level
RewriteEngine On
RewriteRule ^([^/d]+)/?$ index.php?id=$1 [QSA]
```

- Original URL: http://www.example.com/index.php?category=fish
- Desired destination URL: http://www.example.com/category/fish/
```
# Rewrite URLs with query parameter to directory-based structure, retaining query string parameter in URL subdirectory
RewriteEngine On
RewriteRule ^/?category/([^/d]+)/?$ index.php?category=$1 [L,QSA]
```

##Code explanation## 
- Options +FollowSymLinks is an Apache directive, a prerequisite for mod_rewrite.
- RewriteEngine On enables mod_rewrite.
- RewriteRule defines a particular rule.
- The first string of characters after RewriteRule defines what the original URL looks like. There's a more detailed explanation of the special characters at the end of this article.
- The second string after RewriteRule defines the new URL. This is in relation to the document root (HTML) directory. “/” means the HTML directory itself, and subfolders can also be specified.
$1 at the end matches the part in parentheses () from the first string. Basically, this makes sure that sub-pages get redirected to the same sub-page and not the main page. Leave it out to redirect to the main page. (It is left out in the first two examples for this reason. If you don't have the same content in the new directory that you had in the old directory, leave this out.)
- [R=301,L] - this performs a 301 redirect and also stops any later rewrite rules from affecting this URL (a good idea to add after the last rule). It's on the same line as RewriteRule, at the end.