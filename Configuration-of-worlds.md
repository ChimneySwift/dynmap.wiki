# Configuration of worlds #

There are two parts in `configuration.txt` that need to be checked when setting up Dynmap for multiple worlds. The first one is only for server-side rendering of the maps. Another part (under web-section) is about what and how the browser should show the map.

## Server-side section ##
```yaml
# The maptypes Dynmap will use to render.
worlds:
  - name: world
    maps:
      - class: org.dynmap.kzedmap.KzedMap
        renderers:
          - class: org.dynmap.kzedmap.DefaultTileRenderer
            prefix: t
            maximumheight: 127
          - class: org.dynmap.kzedmap.CaveTileRenderer
            prefix: ct
            maximumheight: 127
  - name: nether
    maps:
      - class: org.dynmap.kzedmap.KzedMap
        renderers:
          - class: org.dynmap.kzedmap.DefaultTileRenderer
            prefix: nt
            maximumheight: 64
```

## Web section ##
```yaml
web:
    defaultworld: world
    worlds:
      - title: World
        name: world
        maps:
          - type: KzedMapType
            title: Surface
            name: surface
            prefix: t
          - type: KzedMapType
            title: Cave
            name: cave
            prefix: ct
      - title: Nether
        name: nether
        maps:
          - type: KzedMapType
            title: Surface
            name: nether
            prefix: nt
```

## How to proceed ##
Make sure that:

* Your world directories are in the root of `minecraft_server`, for example `minecraft_server/world` and `minecraft_server/nether`.
* Your world directories do not contain weird characters and only letters, numbers and maybe `_`.
* The `name` of the world in both the server-side-section and the web-section correctly match the name of your world directory, for example `world` or `nether`. Please note that these names are _case-sensitive_!
* If you change the `prefix` variable, the prefix in both the server-side section AND the web-section matches.
* After you start the server, place and remove blocks and see whether the tile is visible. Your character should also be visible on the map. You can click your character to quickly go to the world where your character is located.