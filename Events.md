Events
======

Events are the breath of life into the game. They are everything that can be interacted with.

Events can be defined for a map in two places:
- In the map's `events.js` file.
- In the `/src/events` directory, as part of an Event Package.

An "Event Package" is a directory containing many small files that define events
in several places. An example structure looks like this:

````
Kenya.pokemon/
	base.js - defines common object keys used in his events
	base.png - his base sprite sheet, included in the compiled map unless overridden
	infodex.js - defines his infodex entry
	centralcity.js - defines his event for the map "centralcity" (internal name)
	safarizone.js - his event for "safarizone" (internal map name)
	ipostoffice.js - his event for "ipostoffice" map
	ipostoffice.png - an override sprite sheet for use in the "ipostoffice" map
````

