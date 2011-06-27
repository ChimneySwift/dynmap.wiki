# Commands #
## Hiding and showing players ##

* `/dynmap hide`: Hides the player from the map.
* `/dynmap hide thedude`: Hides the player _thedude_ from the map.
* `/dynmap show`: Shows the player on the map again.
* `/dynmap show thedude`: Shows the player _thedude_ on the map again.

## Rendering ##

* `/dynmap render`: renders one tile of the map where you are standing.
* `/dynmap fullrender`: (attempts) to render the entire world from your location. For many servers this command will result in OutOfMemory-errors, since unloading parts of the world will not correctly work with Minecraft/CraftBukkit. Restart your server and try from somewhere else. (only available for ops)

## Statistics ##

* `/dynmap stats`: shows rendering statistics for all maps on all worlds.
* `/dynmap stats world` : shows rendering statistics for maps on world _world_.
* `/dynmap resetstats` : resets rendering statistics for all maps on all worlds.
* `/dynmap resetstats world` : resets rendering statistics for maps on world _world_.

## Permissions ##

Permissions-based access control is currently supported, and the following nodes are defined:

* `dynmap.render` - allows /dynmap render command
* `dynmap.show.self` - allows /dynmap show (on self)
* `dynmap.show.others` - allows /dynmap show <player>
* `dynmap.hide.self` - allows /dynmap hide (on self)
* `dynmap.hide.others` - allows /dynmap hide <player>
* `dynmap.fullrender` - allows /dynmap fullrender or /dynmap fullrender <world>
* `dynmap.reload` - allows /dynmap reload
* `dynmap.stats` - allows /dynmap stats or /dynmap stats <world>
* `dynmap.resetstats` - allows /dynmap resetstats or /dynmap resetstats <world>

