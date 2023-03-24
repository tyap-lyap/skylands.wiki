This is the config page listing all the Skylands mod config options and their description.

### readDocs
Dummy option advertising this documentation in the json config.  
Default: `https://github.com/tyap-lyap/skylands/wiki`

### configFormat
Config saving format, it can only be either `nbt` or `json`. When set to `nbt` saves config individually for each world.  
**(Warning: currently not implemented.)**  
Default: `json`

### defaultSpawnPos
Position of the home spawn on a newly created Island.  
Default: `0.5, 75.0, 0.5`

### defaultVisitsPos
Position of the visit spawn on a newly created Island.  
Default: `0.5, 75.0, 0.5`

### defaultHubPos
Position of the hub in a newly created world.  
Default: `0.5, 75.0, 0.5`

### hubProtectedByDefault
Toggles world protection of the hub in a newly created world.  
Default: `false`

### islandDeletionCooldown
Defines island deletion cooldown measured in seconds.  
Default: `86400` (24 hours)

### updateCheckerEnabled
Toggles update checker that notifies players with either [permission](https://github.com/tyap-lyap/skylands/wiki/Permissions#skylandsupdatecheckernotify) or operator level 4 when a new Skylands update drops.  
Default: `true`

### teleportAfterIslandCreation
Automatically teleports player to their newly created Island.  
Default: `false`

### createIslandOnPlayerJoin
Automatically creates a new Island for a player on their first join.  
**(Warning: Only implemented since 0.3.5+1.19.4 and above.)**  
Default: `false`

### rightClickHarvestEnabled
Toggles right-click harvest feature.  
Default: `true`