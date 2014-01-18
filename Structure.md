# Managing a game
[[install]]

# Developing a game (Using proposed structure, nicknamed 10 code)
## Folders in root directory
* [[dependencies]] - Contains all the JavaScript libraries needed for the game to function at all (included as git submodules, may use NPM in future)
* [[libs]] - Folder containing any jQuery plugins you want to use in your game, and any general Javascript libraries you want to use for graphical FX of any kind)
* [[components]] - Folder to store Crafty component files (Crafty extendable features not included with the core) either by third party developers, or build yourself
* [[scenes]] - Contains the logic of game modes (logic to structure an entire game subset, e.g Story mode, multiplayer mode) as either a single file or a directory containing multiple levels (tiered game mode progression)  
* [[modules]] Used to contain AMD modules which work as subsets of Systems, with HTML interfaces and API's that implements itself into one or more systems (Used as an interchangeable aspect of a system)
* [[gameobjects]] Folder which stores objects as javascript files with methods and instances binded to both the DOM and Canvas 
* [[multimedia]] Stores all the audio, images, and videos of game in subdirectories to this called "content packs", which are interchangeable and moddable
* [[stylesheets]] All CSS is stored here in subdirectories to this named "themes"
* [[packages]] Components of the game which ultimately form the game itself
* [[regeneration]] Contains core game mechanics files which dictate the core logic of the game, the "framework" to build your game on
* [[packages]] Contains regeneration packages which dictate what the game can actually do. Regeneration packages are based on RequireJS packages, with custom methods and loading syntax for conditionerJS.

## Files in root directory
* [[bootstrap.js]] (only on none compiled games) - Only JavaScript file contained in the initial HTML page. Uses RequireJS to configure, stage, arrange, and execute all JavaScript as AMD modules.
* [[game.js]] ([[game-compiled.js]] on compiled games) - Contains the core logic of launching the actual game (shabang code), different to the bootstrap in that it's loading procedure is based on the settings declared in the config.json file
* [[index.html]] ([[index-compiled.html]] on compiled games) - Contains the one page application as containers (hooks only), and includes one JavaScript file (bootstrap.js), and one css file (style.css)
* [[index.php]] - Main file called when primer is place on top of a PHP site (typically in a publically accessible folder) to make the client side scripting of the game easily mergable with a site supporting PHP.
* [[style.css]] ([[style-compiled.css]] on compiled games) - Main CSS file containing either all styling information of the entire application (as a compiled stylesheet) or links to all stylesheets contained in the stylesheets directory
* [[config.json]] or [[config.xml]] (only on none compiled games) - Contains all the setting regarding the entire environment the game is setup on. Click the link to find out more about what this entails and the available options. 
* [[README.md]] - The readme you see on the Repo page of this project
* [[README.txt]] - Flat-file format (more compatable) version of the README.md