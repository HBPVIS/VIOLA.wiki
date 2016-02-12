The purpose of this guide is to give a quick idea of the way the program works, and hopefully help if anyone were to work on it.

# Dependencies
THREE.js - a JavaScript-based library for web-based interactive 3D rendering. More information under on three.js can be found [here](http://threejs.org/). It can be here [downloaded](https://github.com/mrdoob/three.js/archive/master.zip).

# Architecture
The program consists of various HTML, CSS, and JavaScript files.

## Index.html
This is the main file, the one that the user launches in a web browser to start the program. It contains the basic DOM tree, and the calls to the various JavaScript scripts used by the program.

## JScolor folder
This folder contains a JavaScript color picker I found on the internet when I searched for an easy way to let the user chose a color. A default “color” type of input is now almost working on every existing web browser, but when I first needed one, it wasn’t perfectly working on every plateform so I had to use JSColor.

## CSS folder
This folder contains two CSS files. The “visu.css” file is the file that deals with all the styling for almost everything in the program. The “menu.css” file is responsible for dealing with the menu bar.

## JS folder
This folder contains all the JavaScript files, and one folders. The “libs” folder contains the THREE.js library, used for the 3D rendering.

Here is a quick explanation of all the JavaScript files:
* Main.js: Contains the core code of the program, and basic functions for the user interface
* MarchingCubes.js: Contains an implementation of the Marching Cubes in JavaScript used to display the 3D timeline.
* Visu2D.js: Contains the code related to the 2D panel
* Visu3D.js: Contains the code related to the 3D panel
* VisuCorrelation.js: Contains the code related to the cross correlation panel, only available in the Neuron (not Binned) mode of the program.
* VisuData.js: Contains the code responsible to the import of the data files, and storing the data to make it available for all the representations. It also provides some functions to shape the data.
* VisuGraph.js: Contains the code of the graph panel.

Except for the Main.js file, the others are organized in a form of a JavaScript class.

## Config.json
This file is an example configuration file that the user can import during the configuration process in order not to have to setup everything manually.

## How the programs works
Launching the program
The first step is launching the index.html file in a web browser. The page then loads all the JavaScript files and execute their code, however, only the file Main.js contains code that is executed on loading, the other scrip files are called by the code in the index.html and Main.js files. 

## Setup
Once the configuration is validated, the init() function is called. Its role is to setup all the elements needed to run the visualization. It creates the HTML elements in the DOM tree according to the parameters the user specified, creates the listeners and callbacks for importing the data files, creates the objects to handle the different representations and then launches the main rendering loop.

## Main loop
The main loop is represented by the render() function. Its role is to call the requestAnimationFrame() function with itself as a parameter so that the render() function will be called again the next time the browser is ready to draw a new frame.
The update() function is used to tell the 3D panel to update its state according to the new states of keys (pressed or not). The purpose of this is to have smooth animation when moving the camera around, while all the others animation only change when the time steps (and thus the data to be displayed) changes.
If the updated Boolean is set to true, then we draw again all the panels. The updated Boolean is used to know if anything changed that needs the program to draw again. The events setting updated to true can be the following: the camera moved, the time step changed, some parameters where changed (color, size of elements).