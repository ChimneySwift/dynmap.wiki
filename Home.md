Dynamic Map, or dynmap for short, is a plugin for Minecraft's hMod and Bukkit server. It gives you a web-based map - which shows you player positions, and updates itself with world changes, both in real time. The web map has a player list with center on player and follow player functionality.

The original project maintained by k-zed is available on SVN ([[https://port70.net/svn/dynmap/trunk]].

The master branch here on Github is the port from the hMod version to Bukkit with nowadays different features. The port is discussed on Bukkit's forums ([[http://forums.bukkit.org/threads/dynmap-realtime-minecraft-maps.489/]])

A somewhat modified version of the original Dynmap for hMod is still available in the hmod branch of this repo.

# Contact #
* [Bukkit Forums](http://forums.bukkit.org/threads/misc-dynmap-v0-12-1-realtime-minecraft-maps-314.489/)
* [BukkitDev project page](http://dev.bukkit.org/server-mods/dynmap/)
* IRC: irc://irc.esper.net/#dynmap ([via web](http://webchat.esper.net/?nick=Webuser&channels=dynmap&prompt=0))

# Compiling #
Use maven to compile the code, just like Bukkit/CraftBukkit. For this, first 'install' Bukkit with maven (`mvn install` inside the Bukkit repo).

The dynmap project consists of multiple components that have been divided to allow for support of multiple server platforms, as well as allowing our 'published API' to be more clearly expressed.  The components needed to build 'dynmap' (the Dynmap plugin for Bukkit) are the following (in the order they need to be built):

* [DynmapCoreAPI](https://github.com/webbukkit/DynmapCoreAPI) - this is the platform neutral API for Dynmap: plugin writers can use this to interface with Dynmap on any platform (by casting the Plugin instance for the dynmap plugin to 'org.dynmap.DynmapCoreAPI').

* [DynmapCore](https://github.com/webbukkit/DynmapCore) - this is the server-neutral core of Dynmap: nearly all the web and rendering logic for Dynmap is here (as much of it as we can put in).  The build results here are not runnable - they're input to the 'dynmap' component build and others (e.g. 'DynmapSpout', which is for the Spout server).

* [dynmap-api](https://github.com/webbukkit/dynmap-api) - this is the Bukkit-specific API library for Dynmap - it defines the org.dynmap.DynmapAPI interface, which includes Bukkit-specific calls.  As with the DynmapCoreAPI (which DynmapAPI extends), take the Plugin instance for 'dynmap' and cast it to org.dynmap.DynmapAPI to access the published interfaces.

* [dynmap](https://github.com/webbukkit/dynmap) - this component builds the actual dynmap-for-Bukkit deliverable, and only includes code which cannot be made server-neutral.

Each of the dependencies can be built using `mvn install`, and then 'dynmap' itself can be built using `mvn install` or `mvn package`.

# Setup #

* [[Setting up without the Internal Web Server]]
* [[Setting up the Dynamic Map plugin under Linux]]
* [[Setting up the Dynamic Map plugin under Windows]]
* [[Setting up Dynmap through hosting services]]
* [[Configuration]]
    + [[Base Plugin Settings]]
    + [[Component Configuration]]
    + [[World and Template Settings]]
    + [[HD Map Configuration]]
* [[Commands]]
* [[Web UI Parameters]]
* [[Using Markers]]
* [[Advanced Block Definitions]]