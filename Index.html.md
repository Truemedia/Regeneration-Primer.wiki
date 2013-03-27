# How to structure index.html

## Body
The body contains only contains one script tag pointing to bootstrap.js file (or game-compiled.js file if game is compiled).

The rest of the body simply contains div tags, with ids referencing what it is the div tag is implementing.
Div tag ids in this application can reference:
* The name of a system (e.g scores)
* The name of a dependency (e.g cr for CraftyJS)

Depending on the nature of the div, you then need to add a suffix, like "-suffix".
* [[-window]] If the div has it owns HTML and data stored locally in the **windows** folder of the game use this suffix (e.g **<div id="scores-window"></div>**. All systems rely on windows. For developing your own systems see here (adding link later).
* [[-stage]] If the div is containing a medium which is an interactive API which doesn't rely on the DOM and exists as singleton use **-stage** as the suffix (e.g **<div id="cr-stage"></div>** to create a Crafty specific instance of a Canvas)
  