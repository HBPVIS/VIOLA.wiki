# VIOLA User Manual
This a manual guiding you through VIOLA - a tool to visualize activity in multiple 2D layers in an interactive and efficient way. It gives an insight into spatially resolved time series such as simulation results of neural networks with 2D geometry. VIOLA is composed of various types of visualization components, which offer different perspectives on the analysed data. 

## Starting VIOLA
VIOLA is a web-based visualization tool, which is based solely on JavaScript and HTML 5 technologies. After checking out the code from GitHub, VIOLA can started by open the `index.html` in a WebBrowser. Your find the `index.html` in the top level folder of VIOLA. Google Chrome is the preferred browser for running VIOLA. Testing and adapting of VIOLA to other browsers is subject to future work. Doing so will open VIOLA's setup panel.

### **Quick Guide**

1. Clone VIOLA from GitHub 
2. Open the `index.html` file in the top level folder in a web browser, preferably _Google Chrome_
3. The setup panel will show up

## Configuration of VIOLA - The setup panel
![Setup Panel](https://github.com/HBPVIS/VIOLA/wiki/setup_panel.png)

The setup panel offers input fields for the specification of meta information regarding the data to be analyzed. The panel separated into four major segments. 

1. Configuration File Selection

2. **Simulation** - Specification of metadata

3. **LFP** - Specification of metadata for LFP data

4. **Display** - Configuration options for the visual representation

### **Quick Guide**

TODO Add quick guide here

## Steering of VIOLA - The Menu Bar

* Display

* Parameters

* 3D View

* Data

## Steering of VIOLA - The Control Bar
![Setup Panel](https://github.com/HBPVIS/VIOLA/wiki/control_bar.png)
Here you can drag the blue cursor to navigate through time, use the buttons to play, pause, move step by step, and reverse the animation. Pressing the “Reset” button resets the position of the camera, and goes back to the beginning of the simulation.

## File Loader Panel
![Setup Panel](https://github.com/HBPVIS/VIOLA/wiki/file_loader_panel.png)
This is where you import the data files to be used for the visualization.
There are 3 methods to import the files:
* Drag and drop a single file into one of the boxes in order to load the data for a specific population
* Drag and drop multiple files into the blue box. The program will auto-detect which files correspond to what data, if the naming conventions are respected, or if you previously specified the files name in the configuration process.
* Use the button at the bottom of the panel to load one or more files with a file explorer. The same naming rules as for the blue box apply.

The boxes with the population names turn green when a file is successfully loaded, and the name of the file is shown below the name of the population. 

# VIOLA's visualization modules
VIOLA offers various views on layer activity data. This section presents the various visualizations and their configuration options step by step. 

## 2D Panel
![Setup Panel](https://github.com/HBPVIS/VIOLA/wiki/2D_panel.png)

This panel represents the spikes for each layer in a really simple way.  Each squares represents a population, and each pixel in the squares represents a bin defined by coordinates in the data files.

## 3D Layer Panel
![Setup Panel](https://github.com/HBPVIS/VIOLA/wiki/3D_layer_panel.png)

In this representation, cubes represent the bins in the population. The default setting links the scale of the cubes to the amount of spikes that occurred in the bin during one time step. It is also possible to set the opacity to be also related to the amount of spikes, as well as a vertical offset. Those settings can be changed using the menu bar. The graphs on the grey panels represent the amount of spikes on a row or column. It is possible, using the parameters at the bottom of the panel and the menu bar, to hide elements, change colors, scales, and dimensions of many things in this view.

## 3D Timeline Panel
![Setup Panel](https://github.com/HBPVIS/VIOLA/wiki/3D_timeline_panel.png)

In this representation, volumes represent the evolution of the amount of spikes during time using the Marching Cubes algorithm.
The isolation parameter represent the value to which is compared a spike amount of a bin at a specific timestamp to decide if it is inside or outside of the volume and thus generate the shape of the volume. You can use the delay sliders when displaying two populations in order to get an insight of the delay between spikes in different layers.

## Graph Panel
![Setup Panel](https://github.com/HBPVIS/VIOLA/wiki/graph_panel.png)

This panel shows the mean relative firing rates of the populations, and the global mean firing rate of all populations during time.

# Keyboard shortcuts
## Global shortcuts
[Space]: Play/pause the simulation.

## 3D View
[Shift] + [S]: Switch between 3D Timeline and Layer scenes

[Shift] + [C]: Switch between fixed and free camera

[Shift] + [L]: Switch between AZERTY and QWERTZ/QWERTY layouts

[Shift] + [M]: Switch camera mode between Orthographic and Perspective

## Camera
### Fixed
Use W, A, S, D (resp. Z, Q, S, D in AZERTY layout) to rotate the camera around the center.

Use Q (resp. A) and E to zoom in/out.

Use [Up] and [Down] arrows to decrease/increase the distance between the center and the camera.

### Free
Use W, A, S, D, R, F (resp. Z, Q, S, D, R, F) to move the camera.

Use Q (resp. A) and E to zoom in/out.

Use [Up], [Down], [Left] and [Right] arrow to rotate the camera.
