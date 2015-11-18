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

####radius

####size

####sizeX

####sizeZ

####radiusX

####radiusZ

####vertices

####offset

####rotation

####minY

####maxY

####X

####Z

####world