Camera Types
============

Since the park in Version 2 is in full 3D now, there can be several types of camera defined for a map. This document will list off the types of the cameras, as well as several assumptions made about the maps these cameras are for.

Orthographic Camera
-------------------
This type of camera is used to emulate the style of map used in Generation 3. It is above the map, looking directly down on it using the orthographic projection. Maps that use this type of camera should be designed simply as planes perpendicular to the camera. The baseline layer of the map should be hovering at y = 0, and any tiles that go above or below should be above or below those layers.

Actors will be rendered as diagonal planes on this map, where the sprite is physically stretched along the Y-axis, but the texture will look unscaled from the perspective of the camera. This is to allow things such as tall grass to clip through the center of the actors' sprites. Actors should be rendered 1 unit tall. Gen 3 sprites are assumed on this kind of map.

The camera in this mode cannot be controlled by the map at all.

```json
"camera" : {
	"type" : "ortho"
}
```

Generation 4 Camera
-------------------
Type: `gen4`

This type of camera is used to emulate the style of map seen in Generation 4 games. It looks down on the map at a fixed angle, usually 45 degrees or so, with a perspective projection. The player remains at the center of the camera. 

The camera is allowed to shift at discrete points on the map ~~indicated by a collision layer shift (that is, a special camera angle can be defined for each collision layer), but this camera always looks at the player character, and the only things that can be defined are distances in X, Y, and Z from the player.~~ The camera will cut from one angle to the other (or rather, rendering will switch to another camera which is placed at the defined angle for the given layer) when the player character switches to another ~~collision layer~~.

UPDATE: The cameras will be event controlled: when stepping onto a special "camera switch" event, the rendering will cut to another camera.

Maps with this kind of camera should be set up to accommodated all the defined angles for the cameras. Gen 4 maps do not need to screen with black the background around the model's edges unless there are undesired angles the camera sees. As with all models, only the front face is rendered, so planes with minimal modeled detail can be used as fourth walls when needed, but more often than not, should not be modeled.

~~Keep in mind also that the Actor engine in this mode will not take into account the camera angle when rendering the direction actors are facing, so the camera should not deviate very far from pointing along +z.~~

```json
"camera" : {
	"type" : "gen4",
	"cameras": {
		0: {
			"position": [0, 6, 6],
			"fixedCamera" : false,
			"behavior": "followPlayer"
		}
	},
	"layers" : {
		1 : 0,
		2 : [-5, 10, -8],
	}
}
```

Generation 5 Camera
-------------------
Type: `gen5`

This type of camera is used to emulate the style of map seen in Generation 5 games. This camera is more "cinematic" and can be told to move and point in various directions based on the player's location. There is a single modeled camera in this mode that will lerp between defined locations and angles based on what tile the player character is currently stand on / walking over. The designer is entirely responsible for making sure the player character can still be seen in frame.

This mode gives the most freedom but is also the most complicated to setup. A number of "areas" can be set up, which can all overlap with one another. Each area can define a number of camera properties to influence based on either the player character's x (left-right) or z (forward-back) location within the area defined. The following are properties of a defined area:
* `area` = an object containing the properties "top", "bottom", "left", and "right". These are in collision map coordinate system, and correspond to the topmost, bottommost, leftmost, and rightmost tiles (respectfully) that this area includes. Numbers are inclusive. This definition will affect the space within this area. 
	* This can also be the string "map", which is the same as an area that covers the entire map.
* `layer` = a number corresponding to one of the seven collision layers. If omitted, this area applies to all layers.
* `influence` = A float value [0, 1] indicating how much influence this has on the final computed value. This number is taken into account during averaging, and can be lerped using the property name "influence". If omitted, this defaults to 1.0.
* `x-lerp`, `z-lerp` = An object containing a list of properties to lerp as keys, with the values containing an array of values to lerp through. The list of lerpable properties is below. If the same property is listed in both x-lerp and z-lerp, they are averaged between themselves before being averaged between competing areas; listing the same property in both is discouraged. Each value must be an array of numbers:
	* If the array contains one number, that number is constant.
	* If the array contains two numbers, those numbers are end points, with the first number indicating the value of the property on the left or topmost tile, and the second indicating the value of the property on the right or bottommost tile.
	* If the array contains three numbers, the second number becomes the middle point, and the third becomes the end point.
	* More than 3 numbers is not supported at this time, and will throw exceptions during build checking.

The following properties can be lerped over:
* `position.x`, `position.y`, `position.z` = Camera position in the global map space. Values from competing areas are averaged based on influence.
* `rotation.x`, `rotation.y`, `rotation.z` = Camera rotation in the global map space. Rotation properties are assumed to be in degrees, and will be converted to radians in-engine. Values from competing areas are averaged based on influence. Rotation around the z-axis (camera roll) is discouraged but available for use.
* `fov` = The field of view of the camera. Values from competing areas are averaged based on influence. Changing this property is discouraged, but available for use.
* `influence` = The influence the current area has over the camera. Lerping influence can be used to transition from one camera to another.

```json
"camera" : {
	"type" : "gen5",
	"areas" : [
		{
			"area": {
				"top" : 10,
				"bottom": 16,
				"left": 30,
				"right": 40,
			},
			"influence" : 0.30,
			"x-lerp": {
				"position.x" : [0, 1],
				"position.y": [1, 10],
				"rotation.x": [0.5],
			},
		}
	],
}
```
