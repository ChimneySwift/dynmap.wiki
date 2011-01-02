This page assumes your root directory of your webserver is found at `C:\Inetpub\wwwroot\` and that you have IIS installed with .NET Framework 3.5.

This example shows how to put dynmap on your IIS webserver in *http://mywebserver/dynmap/*.

Open up `C:\Inetpub\wwwroot\dynmap\config.js` in Notepad and change the following lines:
```js
            updateUrl:   'up/',                             // For Apache and lighttpd
    //      updateUrl:   'up/default.aspx?lasttimestamp=',  // For IIS
```
To:
```js
    //      updateUrl:   'up/',                             // For Apache and lighttpd
            updateUrl:   'up/default.aspx?lasttimestamp=',  // For IIS
```

It should now display online players on *http://mywebserver/dynmap/*, keeping them up-to-date.