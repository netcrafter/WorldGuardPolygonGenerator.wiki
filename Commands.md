##Command List
All commands follow format /wgpg \<command|commandAlias> \<args...>.
\<> = required argument. [] = optional argument. Optional arguments must be specified when running WGPG commands from the console.
- **/wgpg polygon \<regionName> \<radius> \<vertices> \<offset> \<minY> \<maxY> [X] [Z] [world]**
  - Generate polygonal shapes using Worldguard polygonal regions.
  - Alias: p
  - Permission: wgpg.polygon
- **/wgpg ellipse \<regionName> \<radiusX> \<radiusZ> \<vertices> \<offset> \<rotation> \<minY> \<maxY> [X] [Z] [world]**
  - Generate elliptic shapes using Worldguard polygonal regions.
  - Alias: e
  - Permission: wgpg.ellipse
- **/wgpg circle \<regionName> \<radius> \<minY> \<maxY> [X] [Z] [world]**
  - Generate circles using Worldguard polygonal regions. A shorted version of the polygon command for creating circles.
  - Alias: c
  - Permission: wgpg.circle
- **/wgpg square \<regionName> \<size> \<minY> \<maxY> [rotation] [X] [Z] [world]**
  - Generate squares using Worldguard cuboid regions or polygonal regions if rotation specified.
  - Alias: s
  - Permission: wgpg.square
- **/wgpg rectangle \<regionName> \<sizeX> \<sizeZ> \<minY> \<maxY> [rotation] [X] [Z] [world]**
  - Generate rectangles using Worldguard cuboid regions or polygonal regions if rotation specified.
  - Alias: r
  - Permission: wgpg.rectangle
- **/wgpg help**
  - Displays a list of WGPG commands.
  - Alias: /wgpg
  - Permission: wgpg.help
- **/wgpg reload**
  - Reloads the configuration file.
  - Permission: wgpg.reload

##Command Arguments

####regionName
The name you wish to give to the region and the name used by WorldGuard to reference the region. By default you can't create a regions with the name of an existing region. To allow override existing regions enable the `override-existing-region` option in the config or give the player the permission node `wgpg.override`. When running commands from the console it will override existing regions, so be careful.

*Validation rules:*   
- Alphanumeric and underscores. 
- Between 1 and 255 character long.
- Can't be "\__global\__".

####radius
The radius is the distance between the center of the polygon set by the X and Y parameters and the vertices of the polygon.

*Validation rules:*   
- Decimal (double)
- Greater than or equal to 1

####size
The size is the distance from the center of the square set by the X and Z parameters and the edge which intersects the axis centered at X and Z coordinates of the center.

*Validation rules:*   
- Decimal (double)
- Greater than or equal to 1

####sizeX
Similar to size, it's the distance between the center the rectangle set by the X and Y parameters and the edge on the X axis centered at X and Z coordinates of the center.

*Validation rules:*   
- Decimal (double)
- Greater than or equal to 1

####sizeZ
Similar to size, it's the distance between the center the rectangle set by the X and Y parameters and the edge on the Z axis centered at X and Z coordinates of the center.

*Validation rules:*   
- Decimal (double)
- Greater than or equal to 1

####radiusX
The distance from the center set by the X and Z parameters and the intersection of the ellipse on the X axis centered at the center.

*Validation rules:*   
- Decimal (double)
- Greater than or equal to 1

####radiusZ
The distance from the center set by the X and Z parameters and the intersection of the ellipse on the Z axis centered at the center.

*Validation rules:*   
- Decimal (double)
- Greater than or equal to 1

####vertices
The number of vertices in the polygon/ellipse. This is also equal to the number of sides. 

*Validation rules:*   
- Integer
- Between 2 and 360

####offset
The offset of the first coordinate in degrees.

*Validation rules:*   
- Decimal (double)
- Between 0 and 360

####rotation
The number of degrees to rotate the axis.

*Validation rules:*   
- Decimal (double)
- Between 0 and 360

####minY
The minimum Y coordinate for all the coordinates of the WorldGuard region.

*Validation rules:*   
- Integer
- Between 0 and 255
- Less than or equal to maxY value

####maxY
The maximum Y coordinate for all the coordinates of the WorldGuard region.

*Validation rules:*   
- Integer
- Between 0 and 255
- Greater than or equal to minY value

####X
The X coordinate at the center of the polygon/ellipse/square. This is an optional argument if the command is being run by a player. If not specified then the players current location is used.

*Validation rules:*   
- Decimal (double)

####Z
The X coordinate at the center of the polygon/ellipse/square. This is an optional argument if the command is being run by a player. If not specified then the players current location is used.

*Validation rules:*   
- Decimal (double)

####world
The world to create the region in. This is an optional argument if the command is being run by a player. If not specified then the players current world will be used.

*Validation rules:*   
- Valid world name