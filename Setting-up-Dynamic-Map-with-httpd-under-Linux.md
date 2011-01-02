This page assumes your root directory of your webserver is found at `/srv/http/` and that you have httpd installed.

This example shows how to put dynmap on your httpd webserver in *http://mywebserver/dynmap/*. All credits go to ShagNasticator for the original tutorial ([[http://forum.hey0.net/showthread.php?tid=1295&pid=17175#pid17175]]).

In `/etc/httpd/lighttpd.conf`, be sure you have the correct modules enabled. Remove the comment (#) in front of the following lines:

```apache
    LoadModule rewrite_module modules/mod_rewrite.so
    LoadModule proxy_module modules/mod_proxy.so
    LoadModule proxy_connect_module modules/mod_proxy_connect.so
    LoadModule proxy_http_module modules/mod_proxy_http.so
```

Next, add the following to the bottom. This will 'redirect' requests from *http://mywebserver/dynmap/up* to *http://localhost:8123*, which is dynmap's internal webserver:
```apache
    <VirtualHost *:80>
    RewriteEngine on
    RewriteRule /up/(.*) http://localhost:8123/$1 [P,L]
    </VirtualHost>
    
    <Proxy http://localhost:8123/*>
    Order deny,allow
    Allow from all
    </Proxy>
```

Restart httpd (`sudo /etc/init.d/httpd restart` for Debian based systems).

It should now display online players on *http://mywebserver/dynmap/*, keeping them up-to-date.