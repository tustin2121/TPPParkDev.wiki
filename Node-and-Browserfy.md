This is my first dalliance into using Browserify so this is where I'm putting some explanations as to what's going on with the package setup and the package.json file (since, you know, it doesn't like comments).

~~I'm developing this with node-webkit first, so I can quickly iterate during development and hopefully not have to deal with all the crap Chrome imposes upon us during running local files. Hopefully. I fully expect this will bite me in the ass when I go to put it up on the web.~~

The `src` directory is where all of the uncompiled, node-compliant files go, all in their own folders and nicely commented. When I run the build script `npm run build`, it compiles all the various files in the `src` directory into minified scripts in the js directory, where the live webpage expects to load them from. 

UPDATE: Running via node-webkit was too much of a hassle, and the `file://` protocol collapsed in when I *thought about* opening a zip file. I now use a local web server which should be perfectly sufficent and sustainable to develop locally.
