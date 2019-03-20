Words to use:
Idea
Design
Implement
Test
Incremental Change
Iterative Change


* My idea for the AP CompSci Create Performance Task will be a simple game. 
* My concept will take the basic concepts of automated crafting and process engineering from Factorio and similar games. 
* I’ll need to create a basic 2D game engine in an HTML5 Canvas. 
~~* I will call it “Sound Factory,” as I’d like to introduce a unique element to my game; The player will output notes based on resources gathered from the environment.~~ EDIT: Maybe just stick to a basic automation game about mining minerals and such. Game engine first, the unique concept later.

* As there isn’t enough time to develop a GUI system within the canvas itself, GUI data will be handed up to the HTML5 and CSS elements of the page.
* The canvas will need to occupy all available screen space and adjust based on which elements of the HTML5-based menus are visible.
* The canvas will act as a viewport into the game’s internal structure.
* In order to not impede the player’s view of the game area, the GUI elements will collapse onto the sides of the screen, and only appear once the player requests them to appear.
* The Inventory Menu will be accessed by a key bind, or via clicking an icon that would slide the inventory menu up from the bottom of the screen.
* The Inventory Menu will be a thin, long pop-up menu on the bottom of the screen.
* “Pop-up” in the sense that the canvas viewport will retract itself from the bottom of the screen to make way for an HTML DOM box containing all of the GUI aspects
* The menu to control the game (the Escape Menu) will be accessed via an icon within the inventory menu, as to further not impede the player’s view of the screen. This menu could also be directly accessed via the Escape key, as is standard with most games.
* The Escape Menu will slide over the canvas viewport and inventory menu in a left-handed sidebar. A transparent black box will cover the screen under the Escape menu to prevent accidental clicks. The internal game timer will be paused when the Escape Menu is open IF the session is single-player (no multiplayer HTTP Requests or Posts present in the session)
* It will involve a large grid system that will be stored as an array of arrays (a matrix) in memory, and presented as a top-down game. 
* The limited view of the user’s computer compared to the large area stored in memory will warrant for a camera system to pan and zoom around the map.
* There will have to be a system that defines the functionality of the machines on the map. (A directory of items, of sorts)
* There will have to be a system that communicates all possible data between individual grid squares and the components on them
* There will have to be an inventory system that stores components available to use by the player
* There will have to be a crafting system so players can create new components
* There will have to be an item system that gives players the resources to create components
* There will have to be an automation system that allows new items to be crafted without player input (Based on amounts of items, not an arbitrary grid)
* There will need to be inputs (things to collect resources from), throughputs (things to process resources) and outputs (things to collect resources for some sort of score, or deposited into the player’s inventory)
* There will need to be a basic method of control that allows the player to interact with the game and its many elements, either via the keyboard or mouse (or both)
* In the Escape Menu, there will be an option to configure keybinds for the game.
* The keys that trigger each event will be stored in variables (or a single variable with an array of all keybinds, depending on which algorithm would be more efficient)
* The keys will be reassignable by the following algorithm:
* A button to reassign the key will be clicked.
* The button will remain in a “pressed” state until the following occurs:
* An event listener will listen to all keyboard/mouse events when the button to reassign is clicked
* When an event happens, the listener will assign the first received keypress to that action
* The button will “un-press” to signify completion of the task of reassigning a key, and the process will repeat for any other keybind.
* In the Escape Menu, there will be an option to save your game data.
* Every variable stored in memory (including keybinds, events, map size, and item placement) will be written to a simple JSON file when the “Save” button is clicked.
* Writing to a formatted JSON file will allow for the exporting and importing of game data across sessions.
* Exporting will save the JSON file to the user’s computer.
* Importing will load a JSON file identified as a save file into the session.
* A JSON file will be identified as a save file through a “metadata” object at the top of the file.
