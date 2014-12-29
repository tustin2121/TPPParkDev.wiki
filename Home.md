TwitchPlaysPokemon Park Wiki
============================

First of all, if you are viewing this wiki over on the "TPPPark" repository, stop and go over to [the development repository instead](https://github.com/tustin2121/TPPParkDev/). The development repo will have more up-to-date information and is the only place I will accept pull requests (making untested changes on the live production repo is *not* a good thing). 

To set up a development environment:
1. Clone the repo
2. Get node.js v10
3. Run `npm install` from the repo's directory to get all the development modules.
4. Run `npm run start` to set up the local node webserver, which will serve your local copy of the repo to http://localhost:8021/

The files you edit should be in the `src` or `_workfiles` directory, as files in other directories must be built. To build your latest changes, run `npm run build`. This will check syntax, compile `less` files, package up the maps into zips, and bundle and minifiy the sources, which can then be immediately served from the localhost server.

Links and Things
----------------

[TODO: Add links to things here.]

Current TODO list:
- Everything.
