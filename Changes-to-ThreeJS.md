In order to make things work to my needs, I had to make some minor changes to how Three.js operates. Most of the time, I could polyfill the way it worked, but in a couple instances, that was not possible.

SpritePlugin
------------
In order to make Sprites stand up properly, I had to make changes to the SpritePlugin directly in the compiled and the minified libraries of ThreeJS. I had to change the vertices array so that the verticies were NOT centered, but sitting on the origin.

Specifically:

```javascript
THREE.SpritePlugin = function ( renderer, sprites ) {

[...]

var init = function () {

		var vertices = new Float32Array( [
			- 0.5, - 0.0,  0, 0, // - 0.5, - 0.5,  0, 0,
			  0.5, - 0.0,  1, 0, //   0.5, - 0.5,  1, 0,
			  0.5,   1.0,  1, 1, //   0.5,   0.5,  1, 1,
			- 0.5,   1.0,  0, 1  // - 0.5,   0.5,  0, 1
		] );

```

And in the minified:

```
THREE.SpritePlugin=function(a,b){var c,d,e,f,g,h,k,n,p,q,m,r,t,s,u,v,y;function G(a,b){return a.z!==b.z?b.z-a.z:b.id-a.id}var w=a.context,L,x,D,E;this.render=function(A,B){if(0!==b.length){if(void 0===D){var F=new Float32Array([-.5,0,0,0,.5,0,1,0,.5,1,1,1,-.5,1,0,1])
```

In theory, the CanvasRenderer will have to be changed too, in the `renderSprite()` function, but unless Canvas rendering is deemed nessicary, I won't try and fix it. But If I were, I imagine this would be what to change:

```javascript
function renderSprite( v1, element, material ) {

[...]

	var dist = 0.5 * Math.sqrt( scaleX * scaleX + scaleY * scaleY ); // allow for rotated sprite
		_elemBox.min.set( v1.x - dist, v1.y - dist*2 ); //- dist );
		_elemBox.max.set( v1.x + dist, v1.y ); //+ dist );

```
