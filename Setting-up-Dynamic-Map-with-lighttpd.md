This page assumes your root directory of your webserver is found at `/srv/http/`.

This example shows how to put dynmap on your lighttpd webserver in *http://mywebserver/dynmap/*.

* To start, create the directory `/srv/http/dynmap/`.
* Copy the contents of the `web` directory found in the repository to `/srv/http/dynmap/`.

You should now have the following directories: `/srv/http/dynmap/tiles/` and `/srv/http/dynmap/up/`.

* Go to `server.properties` in your Minecraft-directory and make sure you have the property `map-tilepath` set to `/srv/http/dynmap/tiles/`:

```cfg
map-tilepath=/srv/http/dynmap/tiles/
map-colorsetpath=colors.txt
map-signspath=signs.txt
map-serverport=8123
map-showmarkers=all
map-portraitgeneration=0
```

* Make sure your Minecraft server has write permissions in `/srv/http/dynmap/tiles/`.
* Restart your Minecraft server.
* Join your Minecraft server and place a few blocks (randomly) to trigger dynmap to generate tiles for your map.

Now, you can check whether this succeeded by going to *http://mywebserver/dynmap/* in your browser. It should display the map, but also display an error not being able to update (player locations and map changes).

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

* Restart lighttpd.

It should now display online players on *http://mywebserver/dynmap/*, keeping them up-to-date.