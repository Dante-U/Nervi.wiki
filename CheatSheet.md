# Nervi Architecture Openscad Library Cheat Sheet

## LibFile: electronic.scad

### Section: 

><code>[television](./electronic.scad#module-television)(size, height, anchor, spin, orient, info, ifc\_guid);</code>  


## LibFile: furniture.scad

### Section: 

><code>shifts = [placeFurniture](./furniture.scad#functionmodule-placefurniture)(anchors, inset, vAlign);</code>  
><code>[placeFurniture](./furniture.scad#functionmodule-placefurniture)(anchors, inset, debug, info ) { children(); }</code>  


## LibFile: space.scad

### Section: 

Constants: [`WALL_DEFAULT`](./space.scad#constant-wall_default)
><code>[slab](./space.scad#module-slab)(length, width, wall, thickness, material, unit\_price, anchor, spin, info, ifc\_guid);</code>  


## LibFile: wood-structure.scad

### Section: 

><code>[joist](./wood-structure.scad#module-joist)(l=2, w=1, spacing=400, dir=BACK);</code>  

><code>[deck](./wood-structure.scad#module-deck)(l=1, w=1.5, section=[100, 10], gap=10, dir=BACK);</code>  


## LibFile: constants.scad

### Section: 

Constants: [`X`](./_core/constants.scad#constant-x) [`Y`](./_core/constants.scad#constant-y) [`Z`](./_core/constants.scad#constant-z) [`SIDES`](./_core/constants.scad#constant-sides) [`INCH`](./_core/constants.scad#constant-inch) [`OFFSET`](./_core/constants.scad#constant-offset) [`CLEARANCE`](./_core/constants.scad#constant-clearance) [`EPSILON`](./_core/constants.scad#constant-epsilon) [`RENDER_SIMPLIFIED`](./_core/constants.scad#constant-render_simplified) [`RENDER_STANDARD`](./_core/constants.scad#constant-render_standard) [`RENDER_DETAILED`](./_core/constants.scad#constant-render_detailed) [`VIEW_3D`](./_core/constants.scad#constant-view_3d) [`VIEW_PLAN`](./_core/constants.scad#constant-view_plan) [`VIEW_ELEVATION`](./_core/constants.scad#constant-view_elevation)
><code>volume\_m3 = [mm3\_to\_m3](./_core/constants.scad#function-mm3_to_m3)(volume\_mm3);</code>  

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
><code>weight\_str = [formatWeight](./_core/strings.scad#function-formatweight)(value);</code>  


## LibFile: utils.scad

### Section: 

><code>[unMutable](./_core/utils.scad#functionmodule-unmutable)() { ...  };</code>  &nbsp; &nbsp; <code>if ([unMutable](./_core/utils.scad#functionmodule-unmutable)) { ...};</code>  

><code>parent\_geometry() [stack](./_core/utils.scad#module-stack)() child\_geometry();</code>  


## LibFile: \_common.scad

### Section: 

Constants: [`MATERIAL_DENSITY`](./_materials/_common.scad#constant-material_density) [`MATERIAL_COMPRESSIVE_STRENGTH`](./_materials/_common.scad#constant-material_compressive_strength) [`MATERIAL_ELASTICITY`](./_materials/_common.scad#constant-material_elasticity) [`MATERIAL_STRENGTH_CLASS`](./_materials/_common.scad#constant-material_strength_class) [`MATERIAL_APPLICATION`](./_materials/_common.scad#constant-material_application) [`MATERIAL_DESCRIPTION`](./_materials/_common.scad#constant-material_description)

## LibFile: masonry.scad

### Section: 

><code>specs = [masonrySpecs](./_materials/masonry.scad#function-masonryspecs)(material\_name, property);</code>  


## LibFile: wood.scad

### Section: 

><code>specs = [woodSpecs](./_materials/wood.scad#function-woodspecs)(wood\_name, property);</code>  


