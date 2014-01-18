This file is the only script which should get called by the HTML page directly, as it contains the configuration of RequireJS and using Javascript in the AMD pattern which is the way this game engine is structured.

The configuration covers:
* Paths to JavaScript files used in the game
* Dependency management
* Templating engine settings
* Language settings
* Execute package load methods (Autoloader)