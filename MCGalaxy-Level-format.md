The level format is entirely compressed with GZip, so you must first decompress the file.

_Note: As the uncompressed data can be very large, it is recommended you decompress via a streaming approach instead of entirely at once._

##### Header
```
2  | Identifier of decimal 1874 (if not 1874, treat as width)
2  | Width of the map (do not read if identifier is not 1874)
2  | Height of the map (vertical)
2  | Length of the map
2  | Spawn X coordinate
2  | Spawn Z coordinate
2  | Spawn Y coordinate (vertical)
1  | Spawn horizontal orientation (yaw)
1  | Spawn vertical orientation (pitch)
1  | Min access permission, ignored (do not read if identifier is not 1874)
1  | Min build permission, ignored  (do not read if identifier is not 1874)
```