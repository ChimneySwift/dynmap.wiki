This page assumes your root directory of your webserver is found at `/srv/http/`. Replace `/srv/http/` with your own www-root-path. Make sure that it is a full absolute path (starts with `/`). Also, it is required to have Minecraft and your webserver running on the same machine.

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

* Make sure your Minecraft server has write permissions in `/srv/http/dynmap/tiles/`. If you're finding problems with this, you can use `sudo chmod a+rwx /srv/http/dynmap/tiles` to make sure Minecraft (among others) can write there.
* Restart your Minecraft server.
* Join your Minecraft server and place a few blocks (randomly) to trigger dynmap to generate tiles for your map.

If everything went alright, you should now find some new `.png` files in `/srv/http/dynmap/tiles/`. You can also go to *http://mywebserver/dynmap/* in your browser. It should display the map, but also display an error not being able to update (player locations and map changes).

To fix this, we need to configure the webserver:

* apache2 under Debian/Ubuntu: [[Setting up Dynamic Map with Apache2 under Debian]]
* apache/httpd under Arch Linux: [[Setting up Dynamic Map with apache/httpd under Arch Linux]]
* lighttpd under Arch Linux: [[Setting up Dynamic Map with lighttpd under Arch Linux]]