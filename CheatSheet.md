# Nervi Architecture Openscad Library Cheat Sheet

## LibFile: space.scad

### Section: 

Constants: [`WALL_DEFAULT`](./space.scad#constant-wall_default)

## LibFile: constants.scad

### Section: 

Constants: [`X`](./_core/constants.scad#constant-x) [`Y`](./_core/constants.scad#constant-y) [`Z`](./_core/constants.scad#constant-z) [`SIDES`](./_core/constants.scad#constant-sides) [`INCH`](./_core/constants.scad#constant-inch) [`OFFSET`](./_core/constants.scad#constant-offset) [`CLEARANCE`](./_core/constants.scad#constant-clearance) [`EPSILON`](./_core/constants.scad#constant-epsilon) [`RENDER_SIMPLIFIED`](./_core/constants.scad#constant-render_simplified) [`RENDER_STANDARD`](./_core/constants.scad#constant-render_standard) [`RENDER_DETAILED`](./_core/constants.scad#constant-render_detailed) [`VIEW_3D`](./_core/constants.scad#constant-view_3d) [`VIEW_PLAN`](./_core/constants.scad#constant-view_plan) [`VIEW_ELEVATION`](./_core/constants.scad#constant-view_elevation)
><code>level = [rendering](./_core/constants.scad#function-rendering)(); // Get current [rendering](./_core/constants.scad#function-rendering) level</code>  


## LibFile: geometry.scad

### Section: 

><code>centered\_path = [centerPath](./_core/geometry.scad#function-centerpath)([[0, 0], [10, 0], [10, 10]]);  // Centers a 2D triangle</code>  

><code>size = [boundingSize](./_core/geometry.scad#function-boundingsize)(path,z); // Total size</code>  


## LibFile: math.scad

### Section: 

><code>sign = [evenOddSign](./_core/math.scad#function-evenoddsign)(5); // Returns -1 (odd)</code>  
><code>sign = [evenOddSign](./_core/math.scad#function-evenoddsign)(4); // Returns +1 (even)</code>  


## LibFile: strings.scad

### Section: 

Constants: [`CR`](./_core/strings.scad#constant-cr)

