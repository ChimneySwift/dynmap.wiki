Dynamic Map, or dynmap for short, is a plugin for Minecraft's hMod and Bukkit server. It gives you a web-based map - which shows you player positions, and updates itself with world changes, both in real time. The web map has a player list with center on player and follow player functionality.

The original project maintained by k-zed and fescen9 is available on SVN ([[https://port70.net/svn/dynmap/trunk]] and [[https://port70.net/svn/dynmap/branches/fescen9]]).

The master branch here on Github is the port from the hMod version to Bukkit with nowadays different features. The port is discussed on Bukkit's forums ([[http://forums.bukkit.org/threads/dynmap-realtime-minecraft-maps.489/]])

A somewhat modified version of the original Dynmap for hMod is still available in the hmod branch of this repo.

# Contact #
* Bukkit Forums: [[http://forums.bukkit.org/threads/misc-dynmap-v0-12-1-realtime-minecraft-maps-314.489/]]
* IRC: irc.esper.net #dynmap

# Compiling #
Use maven to compile the code, just like Bukkit/CraftBukkit. For this, first 'install' Bukkit with maven (`mvn install` inside the Bukkit repo).
Alternatively use `ant` to compile the code. Note that the plugin requires Bukkit. Edit `build_parameters.xml` to supply ant with the correct paths.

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