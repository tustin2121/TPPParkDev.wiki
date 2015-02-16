- Loading Screen Ajax animation
- Dorito Dungeon
- Chat simulation (see below)
- Pause Menu
    - Confirm Dialog as well
- Infodex
    - Saving / Loading
    - Index of Pages
    - Compiling the zip for it
    - Marking Seen / Found
- More sprites!
- Finish eSouthSurldab
    - Finish Modelling buildings
- iCrystalFlats
- Finish iChurchOfHelix
    - The Alter and the Alter Cloth need proper textures
    - Fill out the room with events
- The Following sprites need editing:
    - Need extra animations defined:
        - Agent006.pokemon (kissing anim)
        - Isaac.pokemon (tears)
    - Need rotation origin repositioned:
        - PrinceOmelette.pokemon (cape pushes sprite up)
        - BirdJesus.pokemon (tail pushes sprite up)
        - Katie.pokemon (tail pushes sprite high, but supposed to fly anyway)
    - Shadow adjusted due to size:
        - GMann.pokemon
        - FaithfulForce.leader (also flip him already...)
        - Zexxy.pokemon
        - PeterSparker.pokemon
        - Flaredoof.pokemon (also height adjust)
        
        
        


OLD LIST:
More specifically:
- Create main game engine
    - ~~Create a basic engine with THREE.js that emulates Pokemon Gen 4 and Gen 5 graphics.~~
        - ~~Basic ability to display a 3D world.~~
        - ~~Basic ability to walk around said 3D world without clipping through the ground.~~
        - ~~Basic ability to bump into walls in the 3D world.~~
    - Make the engine also handle Gen 3 2D graphics with an Orthographic camera setup.
- Create chat simulation
    - Code the basic constant chat stream.
        - Grab a few names from the chat and have them say basic things.
        - Implement user name selection, with proper 5 second timeout for users being able to speak.
        - Implement donger and Twitch Emote replacement
        - Implement the "chat leaders" which will give directions to major points of interest.
    - Implement the "Context System"
        - Implement the "Bohemian Rhapsody" meme, as a test of the system.
        - Implement the "Kappa = Grey Face (no spacerino)" meme, as a test of the system.
        - Implement the "Error Riot" system, so that the chat riots when there is a fatal error.
        - Implement the "Dance Riot" context.
        - Implement random <message deleted>, with "rip user" chat context.
    - Run through chat logs to grab lines and responses from the actual chat for various events
- Couple the game engine and chat system
    - Location in-game puts Chat Contexts into effect.
    - Talking to someone puts Chat Contexts into effect.
    - Lack of movement in-game causes chat-caused random movement and/or riots.
    - Ability to enter movement commands via the chat.

