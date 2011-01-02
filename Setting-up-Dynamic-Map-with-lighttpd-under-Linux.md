This page assumes your root directory of your webserver is found at `/srv/http/` and that you have lighttpd installed.

This example shows how to put dynmap on your lighttpd webserver in *http://mywebserver/dynmap/*.

* In `/etc/lighttpd/lighttpd.conf`, be sure you have the correct modules enabled:

```lighttpd
    server.modules = ( "mod_access",
    "mod_rewrite",
    "mod_proxy",
    "mod_fastcgi"
    )
```

* Now we must 'redirect' `/dynmap/up/` to dynmap's internal webserver. To do this, put the following at the end of `/etc/lighttpd/lighttpd.conf`:

```lighttpd
    proxy.server = ( "/dynmap/up/" => (( "host" => "127.0.0.1", "port" => 8123 )) )
```

* Restart lighttpd (`sudo /etc/init.d/lighttpd restart` for Debian based systems).

It should now display online players on *http://mywebserver/dynmap/*, keeping them up-to-date.