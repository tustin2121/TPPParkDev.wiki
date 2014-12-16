Tilemaps
========

Movement
--------
````
Bit 1 = Right side of tile
Bit 2 = Left side of tile
Bit 3 = Top side of tile
Bit 4 = Bottom side of tile
...
5 Bits = height (0 - 24)
````

Grid Translation
----------------
To support the ability for 3D models to be in, well, 3d, with passovers and 
overlapping geometry, a tile can be marked as a "transition" tile. When the
player character has determined that he is going to move into a transition
tile, the character will, instead, be internally translated to a different
part of the internal hit-detection map. Nothing will seem to happen on screen
(if done properly; if done improperly, the character may jump rapidly to a
different location in 3d space).

These parts of the internal hit-detection map will be called "Layers", though
no layering happens on the internal grid. A warp point can be defined to be on
a particular layer. There are 7 possible layers, though most maps will only use
1 or 2. Each layer has a defined origin on both the 2d internal map (x, y, 
rotation in 90 degree increments) and in 3d space (4d matrix).

When a character steps on a transition tile to another layer:
- The offset of the character from the current layer's origin is determined.
- The offset is applied to the destination layer's origin to find the location of the player in the destination layer's space.
- The normal movement calculations are applied again, to retrieve the location in 3D space that the character needs to move to, and the character then goes through its normal translation procedures.

Because layers can be defined at angles to each other, and because a more than 
1-tile wide transition from, say Layer 0 (at 0 degrees Y) to Layer 1 (at 45 degrees Y) won't be very smooth, "Walking Warp" events may have to be used to smooth the transition out.
