Dynmap supports mechanisms for adding content to maps, above what is rendered by the maps.  This content is collectively referred to as **Markers**, and consist of markers (marker icons), marker areas, and marker poly-lines.

### Marker Sets

Markers are collected and organized as collections, referred to as **Marker Sets**.  Each Marker Set is a labelled layer, selectable using the web UIs layer selector.  Every marker is contained within a specific marker set.  By default, there is always at least one marker set, labelled _Markers_, that will be used to contain any markers that are not specifically assigned to another marker set.  Deleting a marker set will delete all markers within the set.

New marker sets can be created using the `/dmarker addset _markerset-label_` or `/dmarker addset id:_markerset-id_` commands.  Additional parameters can be used to refine the set's behavior: `prio:_N_` is used to control the order of the layer in the layer control, relative to other sets; `hide:_true|false_` is used to control whether the set is visible (checked) or hidden (unchedked) by default.

Settings on existing marker sets can be altered using the `/dmarker updateset _markerset-label_` or `/dmarker updateset id:_markerset-id_` commands, with `prio:_N_`, `hide:_true|false_` or `newlabel:_new-label` as parameters.  

As of 0.32, the setting 'showlabels:_true|false|null_ is supported.  This setting, when _true_ or _false_, enables or disables the visibility of marker labels (disabled visibility causes labels to only show when the mouse cursor is hovering over the marker).  The value 'null' uses the global default behavior (defined by the _showlabels_ setting in the _markers_ component in _configuration.txt_.

Marker sets (except for the default marker set, _Markers_) can be deleted using the `/dmarker deleteset _markerset-label_` or `/dmarker deleteset id:_markerset-id_` commands.

### Marker

Markers are the most common map markers - simple icons with an associated label and/or an associated description popup.  Each marker has a defined location in world coordinates (X, Y, Z and a world ID), a marker icon ID, a label, and an optional description.  The marker icon ID can be one of the standard marker IDs (shown at the bottom of this page), or can correspond to an installed icon (see _Marker Icons_ section, below).

Markers can be added one of a couple of ways:

* `/dmarker add _marker-label_ icon:_icon-id_ set:_markerset-id_` - this must be issued by a logged-in player, and will cause a marker to be defined at the player's current location.  If _set_ is not provided, the marker will be created in the default marker set, _Markers_.  If _icon_ is not defined, the default marker icon is used (_default_, a house).

* `/dmarker add id:_marker-id_ _marker-label_ icon:_icon-id_ set:_markerset-id_` - Same as above, except that the unique ID of the marker is specified.

* `Using a sign`: If the _enablesigns_ setting on the _markers_ component is _true_, users with the appropriate privilege (`dynmap.marker.sign`) can create markers using specially labelled signs.  To use these, the first line of the sign MUST be **[dynmap]**.  After that, any non-blank line will be included in the label of the marker, except for lines formatted as `set:_markerset-id_` (which allows the marker to be added to a specific marker set) or `icon:_icon-id_` (which allows the marker to be set to use a specific icon - if not specified, the icon _sign_ is used).  If the marker is successfully created, the sign's text will erase the **[dynmap]**, **set:** and **icon:** lines.  If the sign is later deleted, the corresponding map marker is deleted.

Once created, markers can be edited using one of a couple of commands:

* `/dmarker movehere _marker-label_ set:_markerset-id_` or `/dmarker movehere id:_marker-id_ set:_markerset-id_`: This will move the existing marker to the player's current location.  Note: the _markerset-id_ is required to select a marker not in the default marker set (markers).

* `/dmarker update _marker-label_ set:_markerset-id_ icon:_icon-id_ newlabel:_new-label_` or `/dmarker update id:_marker-id_ set:_markerset-id_ icon:_icon-id_ newlabel:_new-label_`.  Note: the _markerset-id_ is required to select a marker not in the default marker set (markers) - the marker set ID is not editable.

Markers can be deleted using the `/dmarker delete _marker-label_ set:_markerset-id_` or `/dmarker delete id:_marker-id_ set:_markerset-id` command.








![Standard Marker Icons, courtesy of Blankplanet!](http://dev.bukkit.org/media/images/34/116/Markers.png)