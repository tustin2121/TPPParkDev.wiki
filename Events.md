Events
======

Events are the breath of life into the game. They are everything that can be interacted with.

Events for a given map can be defined in two places:
- In the map's `events.js` file.
- In the `/src/events` directory, as part of an Event Package.



Global Event Packages
=====================

Global events are defined in a subfolder in `/src/events`. The build script has a specific list of folders to look through to find events, and this list defines the subfolders as a way to divide up the global events by game. Each of these subfolders has several Event Packages.

An "Event Package" is a directory containing many small files that define events on many maps at once. The purpose of an Event Package is to keep all files associated with a single common event in one place, even though, upon building, those files will be spread across every built map.

Even though there are several folders each of these events is placed in (based on the game or category the event is associated with), every Event Package must have a unique name. Usually this name follows the format `PopularName.descriptor`, but for uniqueness, the name may need to have additional information, such as `.s1` or `.red`. 

An example Event Package structure looks like this:

```
Kenya.pokemon/
	base.js - defines common object keys used in his events
	base.png - his base sprite sheet
	infodex.js - defines his infodex entry
	centralcity.js - defines his event for the map "centralcity" (internal name)
	safarizone.js - his event for "safarizone" (internal map name)
	ipostoffice.js - his event for "ipostoffice" map
	ipostoffice.png - a sprite sheet for use in the "ipostoffice" map
```

Note that the names of the .js files are required to match certain strings ("base" for the base event definition, exact names for map files), but the names of the png files and other resources are not. 

For those, use of a "PackConfig" is required. This is a separated section of the .js files to define to the bundler what additional resources need to be included in the map file. The format is as such:

```javascript
//$ PackConfig
{ "sprites" : [ "base.png" ] }
//$!
```

The `//$ PackConfig` and `//$!` comment lines are required exactly as such starting a line (though text can be put after in the same line.) The lines in-between those special comments are parsed as if they were a JSON file (and therefore cannot contain comments). This config json gives the bundler information on what else needs to be included with the files. File paths are expected to be in relation to the Event Package (and preferably included *inside* said Event Package). When packed, the files will be in a sub-folder with the Event Package name. The compiled script itself will be in a bundle with other global events on the root directory of the compiled map.
