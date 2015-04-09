TwitchPlaysPokemon Park Wiki
============================

First of all, if you are viewing this wiki over on the "TPPPark" repository, stop and go over to [the development repository instead](https://github.com/tustin2121/TPPParkDev/). The development repo will have more up-to-date information and is the only place I will accept pull requests (making untested changes on the live production repo is *not* a good thing). 

To set up a development environment:

1. Clone the repo
2. Get node.js v10
3. Run `npm install` from the repo's directory to get all the development modules.
4. Run `npm run start` to set up the local node webserver, which will serve your local copy of the repo to http://localhost:8021/

To build your latest changes, run `npm run build`. This will check syntax, compile `less` files, package up the maps into zips, bundle and minifiy the sources, a whole bunch of other stuff, and once its done, the game can then be immediately served from the localhost server.

Links and Things
----------------

[TODO: Add links to things here.]

[Or see the sidebar]