# Commands #
## Hiding and showing players ##

* `/dynmap hide`: Hides the player from the map.
* `/dynmap hide thedude`: Hides the player _thedude_ from the map.
* `/dynmap show`: Shows the player on the map again.
* `/dynmap hide thedude`: Shows the player _thedude_ from the map again.

## Rendering ##

* `/dynmap render`: renders one tile of the map where you are standing.
* `/dynmap fullrender`: (attempts) to render the entire world from your location. For many servers this command will result in OutOfMemory-errors, since unloading parts of the world will not correctly work with Minecraft/CraftBukkit. Restart your server and try from somewhere else. (only available for ops)