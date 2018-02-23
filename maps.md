Sometimes there are more than one versions of a given map. You should use the latest; the one with the greatest version number. Older ones most likely have a bug or a misfeature that has educed the necessity for a new version.

## Setting the map and using spawn boxes with Autohosts

Typing in full map names when using Autmatic hosts on Internet play can be tricky. Thus it is easier to go with the maps’ numerical id, because it is shorter, has no spaces/underscores in it nor is it case-sensitive. Line under every map name is an Autohost command to type or paste into the Battleroom window.

Only the game host can make and modify the spawn boxes, which is the recommended way for start positions (Game option: Start position type: choose-in-game). Thus when using an Autohost, one must provide the correct commands for the Autohost to set the startboxes up accordingly.

The following is the most prevalent setup.
Define two definite sides, for use with 1vs1, 2vs2, 3vs3, 4vs4, etc:

`!split v 20` (Vertical, with areas on the west and east sides of the map)

`!split h 20` (Horizontal, with areas on the north and south sides of the map)

The number '20' above is the width of the corresponding box areas in percentages of the whole map.

For 4-way FFA, this is usually the best:

`!corners a 20`

For 3-way FFA, it’s a bit tricky, since all of the 3 boxes must be manually defined one by one. For this reason there are good defaults noted down on 3-way FFA capable maps below. Before using any of the `!addbox` commands, run a `!clearbox`

## Downloading the maps

Maps are ".sd7" or ".sdz" files. To install those files, move them into (Unix) "˜/.spring/maps" or (Windows) "My Documents\My Games\Spring\Maps". Use the "Reload maps/games" option from the "Tools" menu in SpringLobby.

## Maps that have been made or customised for Spring:1944

Spring:1944 can be played in the same maps than the other Spring games, like Balanced-Annihilation. However, the following maps have demonstrated to can give hours of fun.

### [1944 Titan V1 (2v2 or 3v3)](map/1944_titan)

[ [[/images/maps/000.png]] ](map/1944_titan)

### [1944_Road_To_Rome_V3 (2v2)](map/1944_road_to_rome)

[![[/images/maps/1944_titan/000.png)]]](map/1944_road_to_rome)

### [1944 Hill 128 (2v2)](map/1944_hill_128)

[![[/images/maps/1944_hill_128/000.png)]]](map/1944_hill_128)

### [1944_Terra_Firma (2v2 or 3v3)](map/1944_terra_firma)

[![[/images/maps/1944_terra_firma/000.png)]]](map/1944_terra_firma)

### [1944_Kiev_V4 (2v2, 3v3 or even 4v4)](map/1944_kiev)

[![[/images/maps/1944_kiev/000.png)]]](map/1944_kiev)

### [1944_1944_Moro_River_V1 (1v1 or 2v2)](map/1944_moro_river)

[![[/images/maps/1944_moro_river/000.png)]]](map/moro_river)

### [1944 Liege V2 (1v1 or 2v2)](map/1944_liege)

[![[/images/maps/1944_liege/000.png)]]](map/1944_liege)

### [1944_River_Valley_V4 (1v1, 2v2 or even 3v3)](map/1944_river_valley)

[![[/images/maps/1944_river_valley/000.png)]]](map/1944_river_valley)

### [1944 Cooper Hill v3 (1v1)](map/1944_cooper_hill)

[![[/images/maps/1944_cooper_hill/000.png)]]](map/1944_cooper_hill)

### [1944_BocageSkirmish (1v1 or 2v2)](map/1944_bocage)

[![[/images/maps/1944_bocage/000.png)]]](map/1944_bocage)

### [1944_plateau (1v1 or 2v2)](map/1944_plateau)

[![[/images/maps/1944_plateau/000.png)]]](map/1944_plateau)

### [1944_Village_Crossing_V2 (2v2)](map/1944_village_crossing)

[![[/images/maps/1944_village_crossing/000.png)]]](map/1944_village_crossing)
