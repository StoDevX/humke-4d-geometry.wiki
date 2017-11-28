Welcome to the developer docs! Here we will show the basic structure of our application.

# Overall Structure
The Humke 4D viewer is a single-page application (similar to Gmail) that moves between 4 different states. These states are a menu and 3 different graphing modes.

## Menu
This is the viewer's landing page and is housed in [index.html](https://github.com/StoDevX/humke-4d-geometry/blob/master/index.html). The user can choose between the 3 different graphing modes on this page.

Since the Humke 4D viewer is a single-page application, index.html is also what the rest of the project builds upon.

## Graphing Modes
Structure wise, the different graphing modes are all very similar. When a mode is selected, a mode specific dat.GUI instance is created and the mode's init function is called. This function sets up the two different scenes (left for the graphed object and right for its slices) and draws the initial built in example of a cartesian equation shape.

After the initial setup, everything else is handled via callbacks linked to changes in dat.GUI options. A change to gui parameters will call multiple functions to recalculate and render the shape and its slices.

### [2D Mode](https://github.com/StoDevX/humke-4d-geometry/blob/master/src/2d.js)
This file defines all of the logic for the 2D graphing mode, including cartesian, parametric, and convex hull graphing options.

### [3D Mode](https://github.com/StoDevX/humke-4d-geometry/blob/master/src/3d.js)
This file defines all of the logic for the 3D graphing mode, including cartesian, parametric, and convex hull graphing options.

### [4D Mode](https://github.com/StoDevX/humke-4d-geometry/blob/master/src/4d.js)
This file defines all of the logic for the 4D graphing mode, including cartesian and convex hull graphing options.

# Utilities and Libraries
The Humke 4D viewer also uses several utility functions and opensource libraries.

## Utility functions
These have been written for the project. Found in src/lib.

### [4dconvexhull.js](https://github.com/StoDevX/humke-4d-geometry/blob/master/src/util/4dconvexhull.js)
This is the 4D convex hull algorithm.

### [HyperGeometry.js](https://github.com/StoDevX/humke-4d-geometry/blob/master/src/util/HyperGeometry.js)
Just like the normal geometry, but its vertices are 4 dimensional.

### [grid.js](https://github.com/StoDevX/humke-4d-geometry/blob/master/src/util/grid.js)
For creating a catersian grid based on the requested number of dimensions.

### [gui.js](https://github.com/StoDevX/humke-4d-geometry/blob/master/src/util/gui.js)
Initializes the dat.GUI parameters.

### [polygonize.js](https://github.com/StoDevX/humke-4d-geometry/blob/master/src/util/polygonize.js)
Implementation of the marching squares/cubes algorithm.

### [util.js](https://github.com/StoDevX/humke-4d-geometry/blob/master/src/util/util.js)
Contains useful functions that did not fit anywhere else.

## Libraries
Found in src/lib.

### [threejs](https://github.com/StoDevX/humke-4d-geometry/blob/master/src/lib/threejs)
This folder contains all that is relate to our use of the Three.js library, including a version of Three.js and an alternative to the built in Three.js lines.

### [dat.gui.js](https://github.com/StoDevX/humke-4d-geometry/blob/master/src/lib/dat.gui.js)
The libraries for the graph controls.

### [earcut.min.js](https://github.com/StoDevX/humke-4d-geometry/blob/master/src/lib/earcut.min.js)
A polygon triangulation library.

### [parser.js](https://github.com/StoDevX/humke-4d-geometry/blob/master/src/lib/parser.js)
Mathematical expression evaluator in JavaScript.

### [glsl_parser.js](https://github.com/StoDevX/humke-4d-geometry/blob/master/src/lib/glsl_parser.js)
Modification of parser.js that produces glsl code.

