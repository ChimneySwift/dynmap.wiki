# This page contains all known addons to Dynmap
NOTE: All addons here are community supported and not officially supported by the Dynmap team either here on Github or on the Dynmap Discord. All questions about installing, configuring, or debugging addons should be taken up with the respective addon author and maintainers. 
If you would like to get your plugin added to this list please follow the existing format or ping an Admin in the Discord.

*** 

This page is divided in to two parts: Active and Depreciated Addons. Active addons are those which get updated to support new versions of Dynmap/Minecraft and/or have active maintainers. If an addon still works but has not been updated in many years and no longer receives support from the developer it will be listed in the Depreciated category for historical record and legacy versions.

# Active Addons

## Web UI Modifications 
### [LiveAtlas](https://www.spigotmc.org/resources/86939/) 
![Visual of LiveAtlas UI Changes](https://camo.githubusercontent.com/a5ecae5bc415f008e427e3b80f7ebf743a511d8ce0fa15845390f891ac5ed2ef/68747470733a2f2f6d696e6563726166742e727467616d652e636f2e756b2f6c69766561746c61732f6c69766561746c6173342e706e67)
> LiveAtlas is an alternative frontend for Dynmap and Pl3xmap, which aims to provide a more modern interface and improved performance for busy maps. LiveAtlas is a drop-in drop-in replacement for Dynmap, and Pl3xmap maps are supported with some additional configuration.
* Developer: https://github.com/JLyne
* Source: https://github.com/JLyne/LiveAtlas
* Wiki: https://github.com/JLyne/LiveAtlas/wiki
* Where to get Support: https://github.com/JLyne/LiveAtlas/issues
* Where to support the Author: https://ko-fi.com/jlyne

### [Material-Dynmap](https://github.com/SNDST00M/material-dynmap) 
![Visual of Material Dynmap UI Changes](https://camo.githubusercontent.com/1c5f5a70f38845f5564233a4c560205d580dfad4eba9290046b595e31ce31f68/68747470733a2f2f63646e2e6a7364656c6976722e6e65742f67682f534e44535430304d2f6d6174657269616c2d64796e6d61704076302e392e322f6173736574732f7765737465726f7363726166742d6d61702e706e67)
> A modern, material and focused Webbukkit Dynmap theme. Designed for fluent and clear navigation with the Material Design language.
* Developer: https://github.com/SNDST00M/
* Source: https://github.com/SNDST00M/material-dynmap
* Wiki: https://github.com/SNDST00M/material-dynmap/wiki
* Where to get Support: https://github.com/SNDST00M/material-dynmap/issues
* Where to support the Author: https://www.patreon.com/dynmap/

## Renderer

### ChunkyMap

(ChunkyMap)[https://github.com/leMaik/ChunkyMap] is a map renderer that 'combines photorealistic rendering with the convenience and automatic updates of Dynmap.'

ChunkyMap is implemented as a drop-in replacement for the <code>HDMap</code> that comes with Dynmap.



## Plugin Bridges
### [Dynmap-Towny](https://github.com/TownyAdvanced/Dynmap-Towny)

* Developer: https://github.com/TownyAdvanced/
* Source: https://github.com/TownyAdvanced/Dynmap-Towny
* Wiki: https://github.com/hankjordan/Dynmap-Towny/wiki
* Where to get Support: https://discord.gg/gnpVs5m
* Where to support the Author: https://github.com/sponsors/LlmDl

Notes:
    - [SiegeWar's config includes "map_hiding"](https://github.com/TownyAdvanced/SiegeWar/wiki/Siege-War-FAQ) which will override Dynmap configs for hiding users in wilderness / underground / besieged-towns. This can feel like users 'randomly' not appearing on the map.

### [WorldBorder](https://dev.bukkit.org/projects/worldborder)

Common companion addon to Dynmap to provide commands to pregenerate and trim worlds. Dynmap only displays generated chunks so has obvious benefits.

Note:
    - WorldBorder will only generate chunks when commanded to. 
    - Dynmap will only display borders automatically. You need to configure Dynmap visibility region to be same as WB borders. 
    - You may need to use <code>dynmap purgemap</code> if you have already generated terrain beyond the borders.

### SkinsRestorer

SkinsRestorer is a plugin that restores skins for offline mode servers & networks that gives the players ability to change their skins by typing a single command.

Code is provided directly from the developers. Dynmap cannot support this directly - please refer back to the developers.

## Other

### EarthMC

[EarthMC](https://earth.motfe.net/) is a **map project** sometimes bundled with plugins. 

As at Dec-2021, this message is displayed in Discord when EarthMC is mentioned;

>The EarthMC map has many known issues with Dynmap such as, incomplete render, only rendering where players have visited, or not rendering leaves and other foliage.
>This is a result of how the map was made and is not an issue with Dynmap, luckily there is a fix.
>
>1. Download the WorldBorder plugin: https://www.spigotmc.org/resources/worldborder.60905/
>2. Pause Dynmap: <code>/dynmap pause all</code>
>3. Run worldborder with the force flag: <code>/wb [worldname] fill [freq] [pad] [force]</code>
>   - <code>[worldname]</code> is the name of your world folder
>   - <code>[freq]</code> is how many chunks a second are generated, 20 is the default. WARNING: setting this too high will cause server lag
>   - <code>[pad]</code> how many chunks beyond the border to generate, this makes sure that if a player visits the border, all chunks are already generated.  The default is 208, I recommend setting this to 0 for EarthMC
>   - <code>[force]</code> This must be set to true
>4. Wait for worldborder to finish
>5. Unpause Dynmap <code>/dynmap pause none</code>, you may have to restart the fullrender using <code>/dynmap fullrender [worldname]</code>

### Virtual Realty - Easy Plots and Advanced World Protection
Virtual Realty is an easy-to-use server plugin for the creation of plots of land for your players to lease or own, shareable with their own 'friends' list, to build their dream property, protected from griefers and even automatically switchable into a predefined game mode and back when they cross its boundaries!
![image](https://user-images.githubusercontent.com/45831568/201665102-4e487588-ecb4-4e8a-80b5-17275f53913a.png)

### Hybrid Platform

Cardboard, Magma, and other mods work to provide a platform for Forge and Fabric mods at the same time.

At this time, hybrid platforms are not supported. See this [issue marked 'Will Not Fix'](https://github.com/webbukkit/dynmap/issues/3482#issuecomment-986661674) for details (Dec-2021).

Similarly, Geyser attempted to provide logins for both Java and Bedrock users, but include usernames that Java doesn't understand. See [issue](https://github.com/webbukkit/dynmap/issues/3514). 


*** 

# Depreciated Addons

* Abandoned: The original <s>Webbukkit Dynmap-Towny addon</s> has not been updated since 2016. Please use the more recent 'TownyAdvanced' fork above.
* Abandoned: <s> [Dynmap Addon for Clans](https://www.spigotmc.org/resources/abandoned-clans-dynmap-addon-for-clans-free.87028) </s>
* Unknown: <s> [dynmap-PyLandmarks](https://dev.bukkit.org/projects/dynmap-pylandmarks) </s>
* ... And many others that are **not maintained** by Dynmap developers. 