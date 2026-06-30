**Zones** are cuboid areas within a level which hold their own properties inside that do not apply to the rest of the level.

## Capabilities
The properties which can be changed inside a zone are as follows:
* Build permissions inside the zone (`/zone perbuild [name] [rank]`)
* Opacity of bounding box (`/zone set [name] alpha [value]`) - value ranges from 0 (default) to 1
* Color of bounding box (`/zone set [name] color [hex color]`) - value is a hexadecimal color code (e.g. #ff0000)
* Any environment properties (`/zone set [name] [env property] [value]`)
* MOTD client rules (`/zone set [name] motd [value]`).

## Creating & deleting zones
Zones can be added with this command: `/zone add [name] <permissions>`, then, by selecting two blocks to serve as the corners of the zones (much like how you would use `/cuboid`).

The optional `<permissions>` field accepts a [rank](Ranks) which is given build permissions for the zone (all ranks higher are also included)

Zones can be deleted with `/zone del [name]`.