# Table of Contents

## List of Files

**Superstructure:** 

- [space.scad](#1-spacescad) ([docs](space.scad))
Architecture space definitions
- [roof.scad](#2-roofscad) ([docs](roof.scad))
Architecture, Roofs
- [stairs.scad](#3-stairsscad) ([docs](stairs.scad))
Parametric staircase with handrails
- [masonry-structure.scad](#4-masonry-structurescad) ([docs](masonry-structure.scad))
Masonry, Foundation,Slabs
- [structure.scad](#5-structurescad) ([docs](structure.scad))
Architecture structure agnostic in term of material
- [wood-structure.scad](#6-wood-structurescad) ([docs](wood-structure.scad))
Architecture, Building, Project, Wood
- [metal-structure.scad](#7-metal-structurescad) ([docs](metal-structure.scad))
Architecture, Building, Project, Metal

**Interior Equipment:** 

- [furniture.scad](#8-furniturescad) ([docs](furniture.scad))
Architecture, Building, Furniture, BIM, Furniture, IfcFurniture
- [electronic.scad](#9-electronicscad) ([docs](electronic.scad))
Architecture, Building, Furniture, BIM, Electronic, IfcElectricAppliance
- [lighting.scad](#11-lightingscad) ([docs](lighting.scad))
Architecture space definitions

**Equipment:** 

- [equipment.scad](#10-equipmentscad) ([docs](equipment.scad))
Architecture, Building, Equipment

**Geometry:** 

- [2D.scad](#13-2dscad) ([docs](2D.scad))
2D, Geometry
- [curves.scad](#18-curvesscad) ([docs](curves.scad))
Curves
- [geometry.scad](#20-geometryscad) ([docs](geometry.scad))
Geometry,3D,2D

**Core:** 

- [assert.scad](#14-assertscad) ([docs](assert.scad))
Assertion, tests, validation
- [colors.scad](#15-colorsscad) ([docs](colors.scad))
Colors, Material
- [constants.scad](#16-constantsscad) ([docs](constants.scad))
Constants and utilities for units, physics, rendering, and materials
- [utils.scad](#24-utilsscad) ([docs](utils.scad))
Architecture, Clearing zone

**Currency:** 

- [currency.scad](#17-currencyscad) ([docs](currency.scad))
Currency utilities

**Utils:** 

- [distribute.scad](#19-distributescad) ([docs](distribute.scad))
Geometry distribution helpers
- [math.scad](#21-mathscad) ([docs](math.scad))
Math library
- [strings.scad](#23-stringsscad) ([docs](strings.scad))
String utilities

**Metadata:** 

- [metadata.scad](#22-metadatascad) ([docs](metadata.scad))
Architecture, Metadata

**Materials:** 

- [masonry.scad](#25-masonryscad) ([docs](masonry.scad))
Atchitecture, Material, Masonry
- [metal.scad](#26-metalscad) ([docs](metal.scad))
Architecture, Metal
- [multi\_material.scad](#27-multi_materialscad) ([docs](multi_material.scad))
Multi material specs
- [wood.scad](#28-woodscad) ([docs](wood.scad))
Material specs

**Miscellaneous:** 

- [test.scad](#12-testscad) ([docs](test.scad))


## 1. [space.scad](./space.scad)

Architecture space definitions  
    - [`WALL_DEFAULT`](./space.scad#constant-wall_default) Const
    - [`space()`](./space.scad#module-space) Mod – Creates a 3D architectural space with walls and optional metadata. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
    - [`divider()`](./space.scad#module-divider) Mod – Creates a divider wall within a space.
    - [`attachWalls()`](./space.scad#module-attachwalls) Mod – Attaches geometry to walls of a space defined by the space module.
    - [`spaceWrapper()`](./space.scad#module-spacewrapper) Mod – Wraps a space with attachment capabilities.
    - [`placeOpening()`](./space.scad#module-placeopening) Mod – Places openings (e.g., doors, windows) on space walls.
    - [`hasSpaceParent()`](./space.scad#function-hasspaceparent) Func – Checks if the space module is a direct parent in the call stack.
    - [`roomBound()`](./space.scad#function-roombound) Func – Calculates the bounding box of a room including wall thickness.
    - [`graduatedWall()`](./space.scad#module-graduatedwall) Mod – Creates a wall with alternating colored segments.
    - [`wallAnchor()`](./space.scad#function-wallanchor) Func – Generates a wall anchor name.
    - [`wallGeometry()`](./space.scad#function-wallgeometry) Func – Generates 2D points for a wall's surface in a space.
    

## 2. [roof.scad](./roof.scad)

Architecture, Roofs  
    - [`gableRoof()`](./roof.scad#module-gableroof) Mod – Creates a gabled roof structure with adjustable pitch and dimensions.
    - [`roofCut()`](./roof.scad#module-roofcut) Mod – Creates a slanted roof cutout with configurable rotation and dimensions.
    - [`hippedRoof()`](./roof.scad#module-hippedroof) Mod – Creates a hipped roof structure with adjustable dimensions and pitch.
    - [`ridgeBeam()`](./roof.scad#module-ridgebeam) Mod – Places a rafter along the ridge line of a roof structure.
    - [`hipsBeam()`](./roof.scad#module-hipsbeam) Mod – Places rafters along hip edges of a roof structure.
    - [`roofFrame()`](./roof.scad#module-roofframe) Mod – Generates a roof frame with rafters along a 2D mask.
    - [`rafter()`](./roof.scad#module-rafter) Mod – Creates a 3D rafter with optional pitched ends.
    

## 3. [stairs.scad](./stairs.scad)

Parametric staircase with handrails  
    - [`STANDARD_MOUNT`](./stairs.scad#constant-standard_mount) Const
    - [`FLUSH_MOUNT`](./stairs.scad#constant-flush_mount) Const
    - [`STRAIGHT`](./stairs.scad#constant-straight) Const
    - [`L_SHAPED`](./stairs.scad#constant-l_shaped) Const
    - [`U_SHAPED`](./stairs.scad#constant-u_shaped) Const
    - [`stairs()`](./stairs.scad#module-stairs) Mod – Creates a parametric staircase with customizable dimensions.
    - [`spiralStairs()`](./stairs.scad#module-spiralstairs) Mod – Creates a parametric spiral staircase.
    - [`handrail()`](./stairs.scad#module-handrail) Mod – Creates a parametric handrail for staircases.
    

## 4. [masonry-structure.scad](./masonry-structure.scad)

Masonry, Foundation,Slabs  
    - [`slab()`](./masonry-structure.scad#module-slab) Mod – Creates a parametric slab with customizable dimensions
    - [`wallFooting()`](./masonry-structure.scad#module-wallfooting) Mod – Creates a parametric strip footing for walls.
    - [`footingPad()`](./masonry-structure.scad#module-footingpad) Mod – Creates a parametric pad footing for columns.
    - [`footingPileCap()`](./masonry-structure.scad#module-footingpilecap) Mod – Creates a parametric pile cap for connecting piles to columns.
    - [`footingCaisson()`](./masonry-structure.scad#module-footingcaisson) Mod – Creates a parametric caisson foundation.
    - [`pile()`](./masonry-structure.scad#module-pile) Mod – Creates a parametric pile (driven or bored).
    

## 5. [structure.scad](./structure.scad)

Architecture structure agnostic in term of material  
    - [`beam()`](./structure.scad#module-beam) Mod – Creates a parametric beam with configurable material (wood, metal, or concrete) and optional indexed text. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
    - [`pillar()`](./structure.scad#module-pillar) Mod – Creates a parametric pillar with rectangular or circular cross-section and configurable material. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
    - [`rectangularFrame`](./structure.scad#module-rectangularframe) Mod – Creates a rectangular frame of beams for structural applications <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
    

## 6. [wood-structure.scad](./wood-structure.scad)

Architecture, Building, Project, Wood  
    - [`studWallFrame()`](./wood-structure.scad#module-studwallframe) Mod – Generates a wood-framed wall with vertical studs.
    - [`trunkPlatform()`](./wood-structure.scad#module-trunkplatform) Mod – Creates a foundational platform supported by vertical and horizontal logs.
    - [`joist()`](./wood-structure.scad#module-joist) Mod – Creates a floor joist system with rim boards in a specified direction.
    - [`deck()`](./wood-structure.scad#module-deck) Mod – Creates a deck with evenly spaced planks in a specified direction.
    - [`cladding()`](./wood-structure.scad#module-cladding) Mod – Generates a cladding structure with battens and blades.
    - [`vPanels()`](./wood-structure.scad#module-vpanels) Mod – Creates a grid of V-shaped panels between horizontal beams.
    - [`woodSheathing()`](./wood-structure.scad#module-woodsheathing) Mod – Creates a wall sheathing with oriented panels and optional metadata. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
    - [`plank()`](./wood-structure.scad#module-plank) Mod – Creates a rounded cuboid plank with optional indexed text. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
    - [`rectPillar()`](./wood-structure.scad#module-rectpillar) Mod – Creates a rectangular pillar with customizable section and material. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
    - [`obliquePillar()`](./wood-structure.scad#module-obliquepillar) Mod – Creates an oblique pillar with customizable sections and tilt. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
    

## 7. [metal-structure.scad](./metal-structure.scad)

Architecture, Building, Project, Metal  
    - [`extrudeMetalProfile()`](./metal-structure.scad#module-extrudemetalprofile) Mod – Extrudes a named metal profile to a specified length
    

## 8. [furniture.scad](./furniture.scad)

Architecture, Building, Furniture, BIM, Furniture, IfcFurniture  
    - [`placeFurniture()`](./furniture.scad#functionmodule-placefurniture) Func/Mod – Positions furniture at specified anchor points within a space
    - [`bed()`](./furniture.scad#module-bed) Mod – Creates a parametric bed with adjustable size and features.
    - [`squareTable()`](./furniture.scad#module-squaretable) Mod – Creates a square table with customizable size and height based on the number of seats.
    - [`stool()`](./furniture.scad#module-stool) Mod – Creates a customizable stool with a seat and four legs.
    - [`diningChair()`](./furniture.scad#module-diningchair) Mod – Creates a customizable dining chair with specified seat dimensions, backrest, and height.
    - [`dresser()`](./furniture.scad#module-dresser) Mod – Creates a dresser
    - [`curtain()`](./furniture.scad#module-curtain) Mod – Creates a 3D curtain with configurable draping and folds
    - [`desk()`](./furniture.scad#module-desk) Mod – Creates a desk
    - [`shelf()`](./furniture.scad#module-shelf) Mod – Creates a parametric furniture
    

## 9. [electronic.scad](./electronic.scad)

Architecture, Building, Furniture, BIM, Electronic, IfcElectricAppliance  
    - [`television()`](./electronic.scad#module-television) Mod – Creates a parametric television with customizable size and height.
    

## 10. [equipment.scad](./equipment.scad)

Architecture, Building, Equipment  
    - [`waterTank()`](./equipment.scad#module-watertank) Mod – Creates a cylindrical water tank with inspection tap and reinforcements. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
    

## 11. [lighting.scad](./lighting.scad)

Architecture space definitions  
    - [`spotTypes()`](./lighting.scad#function-spottypes) Func – Returns a structure of predefined spotlight profiles.
    - [`spotSpecs()`](./lighting.scad#function-spotspecs) Func – Retrieves specifications for a spotlight type.
    - [`lightColor()`](./lighting.scad#module-lightcolor) Mod – Applies a color to children based on a specified color temperature.
    - [`spots()`](./lighting.scad#module-spots) Mod – Creates a series of conical spotlights with customizable dimensions.
    - [`ledStrip()`](./lighting.scad#module-ledstrip) Mod – Creates a cylindrical LED strip for interior lighting with customizable lighting properties.
    - [`pendantLight()`](./lighting.scad#module-pendantlight) Mod – Creates a pendant light with a cord and light-emitting shade for interior lighting.
    

## 12. [test.scad](./test.scad)

    - [`test_color_scheme()`](./test.scad#module-test_color_scheme) Mod
    

## 13. [2D.scad](./_core/2D.scad)

2D, Geometry  
    - [`radius()`](./_core/2D.scad#function-radius) Func – Calculates radius of golden spiral at a given angle
    - [`phi()`](./_core/2D.scad#function-phi) Func – Returns the golden ratio (φ or phi)
    - [`arc()`](./_core/2D.scad#module-arc) Mod – Creates a 2D arc with specified radius, thickness, and angle range.
    - [`vesicaPiscis()`](./_core/2D.scad#module-vesicapiscis) Mod – Creates a 2D Vesica Piscis shape.
    - [`parallelogram()`](./_core/2D.scad#function-parallelogram) Func – Generates a 2D parallelogram path with optional skew and rounded corners.
    - [`boundingRect()`](./_core/2D.scad#function-boundingrect) Func – Converts bounding box corners to a rectangle's 4 corner points
    - [`radiusFromChord()`](./_core/2D.scad#function-radiusfromchord) Func – Calculates the radius of a circle from a chord length and y-coordinate.
    - [`radiusFromLineDistance()`](./_core/2D.scad#function-radiusfromlinedistance) Func – Computes the radius of a circle from a chord length and the sagitta (distance to the circle's perimeter).
    - [`sheetCount()`](./_core/2D.scad#function-sheetcount) Func – Calculates the number of sheets needed to cover an area.
    - [`sheetWasteAreaByAxis()`](./_core/2D.scad#function-sheetwasteareabyaxis) Func – Calculates the effective edge waste when covering an area with sheets.
    - [`isSheetOrientedBest()`](./_core/2D.scad#function-issheetorientedbest) Func – Determines if the sheet orientation minimizes waste.
    - [`yMirrorPath()`](./_core/2D.scad#function-ymirrorpath) Func – Mirrors a 2D path across the Y-axis.
    

## 14. [assert.scad](./_core/assert.scad)

Assertion, tests, validation  
    - [`is_num_positive()`](./_core/assert.scad#function-is_num_positive) Func – Checks if a value is a positive number.
    - [`is_meters()`](./_core/assert.scad#function-is_meters) Func – Checks if a value is a positive number representing a plausible length in meters.
    - [`is_between()`](./_core/assert.scad#function-is_between) Func – Checks if a value is within a specified range.
    - [`is_greater_than()`](./_core/assert.scad#function-is_greater_than) Func – Checks if a value is greater than a threshold.
    - [`is_less_than()`](./_core/assert.scad#function-is_less_than) Func – Checks if a value is less than a threshold.
    - [`is_dim_pair()`](./_core/assert.scad#function-is_dim_pair) Func – Checks if an array represents a valid pair of dimensions.
    - [`isLine()`](./_core/assert.scad#function-isline) Func – Checks if a list represents a valid 2D line segment.
    - [`isPoint()`](./_core/assert.scad#function-ispoint) Func – Checks if a value is a valid 2D or 3D point.
    

## 15. [colors.scad](./_core/colors.scad)

Colors, Material  
    - [`material()`](./_core/colors.scad#module-material) Mod – Applies the corresponding color to a given material.
    - [`matColor()`](./_core/colors.scad#function-matcolor) Func – Returns the color corresponding to a given material.
    - [`matColorSpec()`](./_core/colors.scad#function-matcolorspec) Func – Returns the color specification for a given material.
    - [`applyColor()`](./_core/colors.scad#module-applycolor) Mod – Applies the $color special variable to geometry if defined.
    

## 16. [constants.scad](./_core/constants.scad)

Constants and utilities for units, physics, rendering, and materials  
    - [`X`](./_core/constants.scad#constant-x) Const – X index for vectors
    - [`Y`](./_core/constants.scad#constant-y) Const – Y index for vectors
    - [`Z`](./_core/constants.scad#constant-z) Const – Z index for vectors
    - [`HORIZONTAL`](./_core/constants.scad#constant-horizontal) Const – Define a horizontal orientation
    - [`VERTICAL`](./_core/constants.scad#constant-vertical) Const – Define a vertical orientation
    - [`SIDES`](./_core/constants.scad#constant-sides) Const – All cardinals directions
    - [`INCH`](./_core/constants.scad#constant-inch) Const – A constant containing the  number of millimeters in an inch. `25.4`
    - [`FEET`](./_core/constants.scad#constant-feet) Const – Defines the length of one foot in millimeters.
    - [`MM2_TO_M2`](./_core/constants.scad#constant-mm2_to_m2) Const – Conversion factor from square millimeters to square meters.
    - [`MM3_TO_M3`](./_core/constants.scad#constant-mm3_to_m3) Const – Conversion factor from cubic millimeters to cubic meters.
    - [`OFFSET`](./_core/constants.scad#constant-offset) Const – Minimum offset
    - [`CLEARANCE`](./_core/constants.scad#constant-clearance) Const – Boolean operation clearance
    - [`CR`](./_core/constants.scad#constant-cr) Const – Carriage return
    - [`EPSILON`](./_core/constants.scad#constant-epsilon) Const – A tiny value to compare floating point values.  `1e-9`
    - [`meters()`](./_core/constants.scad#function-meters) Func – Converts lengths from meters to millimeters.
    - [`asMeters()`](./_core/constants.scad#function-asmeters) Func – Converts lengths from meters to millimeters.
    - [`mm2_to_m2()`](./_core/constants.scad#function-mm2_to_m2) Func – Converts an area from square millimeters to square meters.
    - [`mm3_to_m3()`](./_core/constants.scad#function-mm3_to_m3) Func – Converts volume from cubic millimeters to cubic meters.
    - [`GRAVITY`](./_core/constants.scad#constant-gravity) Const – Standard gravitational acceleration in meters per second squared.
    - [`RENDER_SIMPLIFIED`](./_core/constants.scad#constant-render_simplified) Const – Rendering detail simplified
    - [`RENDER_STANDARD`](./_core/constants.scad#constant-render_standard) Const – Rendering standard
    - [`RENDER_DETAILED`](./_core/constants.scad#constant-render_detailed) Const – Rendering detailed
    - [`VIEW_3D`](./_core/constants.scad#constant-view_3d) Const – Rendering view in 3D
    - [`VIEW_PLAN`](./_core/constants.scad#constant-view_plan) Const – Rendering view in plan
    - [`VIEW_ELEVATION`](./_core/constants.scad#constant-view_elevation) Const – Rendering view in elevation
    - [`isViewPlan()`](./_core/constants.scad#function-isviewplan) Func – Checks if the current view is a plan view.
    - [`isViewElevation()`](./_core/constants.scad#function-isviewelevation) Func – Checks if the current view is an elevation view.
    - [`isView3D()`](./_core/constants.scad#function-isview3d) Func – Checks if the current view is a 3D view.
    - [`isHorizontal()`](./_core/constants.scad#function-ishorizontal) Func – Checks if a direction vector is horizontal.
    - [`isVertical()`](./_core/constants.scad#function-isvertical) Func – Checks if a direction vector is vertical.
    - [`rendering()`](./_core/constants.scad#function-rendering) Func – Returns the current rendering detail level.
    - [`valueByRendering()`](./_core/constants.scad#function-valuebyrendering) Func – Returns a value based on the current rendering level.
    - [`corners()`](./_core/constants.scad#function-corners) Func – Returns the four corner anchors of a specified face.
    - [`MATERIAL_DENSITY`](./_core/constants.scad#constant-material_density) Const – Index for material density value (kg/m³)
    - [`MATERIAL_COMPRESSIVE_STRENGTH`](./_core/constants.scad#constant-material_compressive_strength) Const – Index for material compressive strength (MPa)
    - [`MATERIAL_ELASTICITY`](./_core/constants.scad#constant-material_elasticity) Const – Index for material elasticity/modulus of elasticity (GPa)
    - [`MATERIAL_STRENGTH_CLASS`](./_core/constants.scad#constant-material_strength_class) Const – Index for material strength classification
    - [`MATERIAL_APPLICATION`](./_core/constants.scad#constant-material_application) Const – Index for recommended applications
    - [`MATERIAL_DESCRIPTION`](./_core/constants.scad#constant-material_description) Const – Index for general description of the material
    - [`WOOD`](./_core/constants.scad#constant-wood) Const – Material type identifier for wood.
    - [`METAL`](./_core/constants.scad#constant-metal) Const – Material type identifier for metal.
    - [`MASONRY`](./_core/constants.scad#constant-masonry) Const – Material type identifier for masonry.
    - [`STRUCTURE_MATERIAL_FAMILIES`](./_core/constants.scad#constant-structure_material_families) Const – Defines the list of valid material families for staircase components.
    - [`isValidMaterialFamilies()`](./_core/constants.scad#function-isvalidmaterialfamilies) Func – Validates if a material family is defined and supported.
    - [`materialFamilyToMaterial()`](./_core/constants.scad#function-materialfamilytomaterial) Func – Maps a material family to a default material name.
    

## 17. [currency.scad](./_core/currency.scad)

Currency utilities  
    - [`add_thousands_separators()`](./_core/currency.scad#function-add_thousands_separators) Func – Adds thousands separators to an integer string.
    - [`split_by_decimal()`](./_core/currency.scad#function-split_by_decimal) Func – Splits a string into integer and decimal parts.
    

## 18. [curves.scad](./_core/curves.scad)

Curves  
    - [`sineWave()`](./_core/curves.scad#function-sinewave) Func – Generates a 2D path for a sinusoidal wave.
    - [`sine_formula()`](./_core/curves.scad#function-sine_formula) Func – Calculates the y-value for a specific sine curve formula.
    - [`sawtoothWave()`](./_core/curves.scad#function-sawtoothwave) Func – Generates a sawtooth wave path with specified parameters.
    - [`fibonacciSpiral()`](./_core/curves.scad#function-fibonaccispiral) Func – Generates a Fibonacci (golden) spiral path with optional bounds and centering.
    - [`dropletWave()`](./_core/curves.scad#function-dropletwave) Func – Calculates the height of a damped sinusoidal wave emanating from a point.
    - [`clothoid()`](./_core/curves.scad#function-clothoid) Func – Generates a point on a clothoid (Euler spiral) curve.
    - [`generalizedClothoid()`](./_core/curves.scad#function-generalizedclothoid) Func – Generates a 2D path for a generalized clothoid curve.
    - [`goldenRectangle()`](./_core/curves.scad#module-goldenrectangle) Mod – Creates a golden rectangle with an inscribed Fibonacci spiral.
    

## 19. [distribute.scad](./_core/distribute.scad)

Geometry distribution helpers  
    - [`segmentsCrossing`](./_core/distribute.scad#function-segmentscrossing) Func – Generates line segments intersecting a 2D polygon at regular intervals.
    

## 20. [geometry.scad](./_core/geometry.scad)

Geometry,3D,2D  
    - [`centerPath()`](./_core/geometry.scad#function-centerpath) Func – Centers a 2D or 3D path around the origin.
    - [`midpoint()`](./_core/geometry.scad#function-midpoint) Func – Calculates the midpoint between two points.
    - [`boundingSize()`](./_core/geometry.scad#function-boundingsize) Func – Computes the total bounding size of a given path in 3D space.
    - [`circleArea()`](./_core/geometry.scad#function-circlearea) Func – Computes circle area using  radius or diameter
    - [`line()`](./_core/geometry.scad#function-line) Func – Creates a line segment from two points.
    - [`xLine()`](./_core/geometry.scad#function-xline) Func – Generates a 2D path for a horizontal line segment.
    - [`yLine()`](./_core/geometry.scad#function-yline) Func – Generates a 2D path for a vertical line segment.
    - [`lineLength()`](./_core/geometry.scad#function-linelength) Func – Computes the length of a line segment.
    - [`lineIntersection()`](./_core/geometry.scad#function-lineintersection) Func – Computes the intersection point of two 2D line segments.
    - [`linePolygonIntersection()`](./_core/geometry.scad#function-linepolygonintersection) Func – Finds all intersection points between a 2D line segment and a polygon.
    - [`isLineIntersectsPolygon()`](./_core/geometry.scad#function-islineintersectspolygon) Func – Checks if a 2D line segment intersects a polygon.
    - [`perimeter()`](./_core/geometry.scad#function-perimeter) Func – Calculates the perimeter of a 2D rectangle.
    

## 21. [math.scad](./_core/math.scad)

Math library  
    - [`decRound()`](./_core/math.scad#function-decround) Func – Rounds a number to a specified number of decimal places using a pre-adjustment step.
    - [`adjustValue()`](./_core/math.scad#function-adjustvalue) Func – Slightly adjusts a value away from zero using EPSILON.
    - [`evenOddSign()`](./_core/math.scad#function-evenoddsign) Func – Returns -1 for odd numbers and +1 for even numbers.
    - [`bipolar()`](./_core/math.scad#function-bipolar) Func – Maps a boolean to a bipolar numeric value (true to 1, false to -1).
    - [`clamp()`](./_core/math.scad#function-clamp) Func – Clamps a value to a specified range.
    

## 22. [metadata.scad](./_core/metadata.scad)

Architecture, Metadata  
    - [`metaSpec()`](./_core/metadata.scad#function-metaspec) Func – Retrieves metadata specification for a given property.
    - [`materialSpecs()`](./_core/metadata.scad#function-materialspecs) Func – Defines a material specification with properties like price and quantity.
    - [`retrieveInfo()`](./_core/metadata.scad#function-retrieveinfo) Func – Gathers metadata with specifications.
    - [`formatInfo()`](./_core/metadata.scad#function-formatinfo) Func – Formats metadata lines for display.
    - [`findMeta()`](./_core/metadata.scad#function-findmeta) Func – Finds a metadata entry by field name.
    - [`findMetaValue()`](./_core/metadata.scad#function-findmetavalue) Func – Retrieves the value of a metadata field.
    - [`info()`](./_core/metadata.scad#module-info) Mod – Displays formatted metadata information.
    - [`printData()`](./_core/metadata.scad#module-printdata) Mod – Prints a formatted data block.
    - [`parseMetricUnit()`](./_core/metadata.scad#function-parsemetricunit) Func – Parses a string to extract metric and unit components.
    

## 23. [strings.scad](./_core/strings.scad)

String utilities  
    - [`str_center_pad()`](./_core/strings.scad#function-str_center_pad) Func – Centers a string with padding.
    - [`str_left_pad()`](./_core/strings.scad#function-str_left_pad) Func – Left-pads a string with a specified character to reach a given length.
    - [`replace()`](./_core/strings.scad#function-replace) Func – Replaces all occurrences of a pattern in a string with a replacement string.
    - [`index_of()`](./_core/strings.scad#function-index_of) Func – Finds the first occurrence of a pattern in a string.
    - [`search_index()`](./_core/strings.scad#function-search_index) Func
    - [`fallback_if()`](./_core/strings.scad#function-fallback_if) Func – Returns a fallback value if the input matches an error condition.
    - [`starts_with()`](./_core/strings.scad#function-starts_with) Func – Checks if a string starts with a specified substring.
    - [`ends_with()`](./_core/strings.scad#function-ends_with) Func – Checks if a string ends with a specified substring.
    - [`upper()`](./_core/strings.scad#function-upper) Func – Converts a string to uppercase.
    - [`lower()`](./_core/strings.scad#function-lower) Func – Converts a string to lowercase.
    - [`ascii_code()`](./_core/strings.scad#function-ascii_code) Func
    - [`substring()`](./_core/strings.scad#function-substring) Func – Extracts a portion of a string starting at a given index.
    - [`equals()`](./_core/strings.scad#function-equals) Func – Compares two strings for equality.
    - [`before()`](./_core/strings.scad#function-before) Func – Extracts the portion of a string before a specified index.
    - [`after()`](./_core/strings.scad#function-after) Func
    - [`between()`](./_core/strings.scad#function-between) Func – Extracts a substring between two indices.
    - [`join()`](./_core/strings.scad#function-join) Func
    - [`formatWeight()`](./_core/strings.scad#function-formatweight) Func – Formats a weight in kilograms or tons with appropriate units.
    

## 24. [utils.scad](./_core/utils.scad)

Architecture, Clearing zone  
    - [`extrude()`](./_core/utils.scad#module-extrude) Mod – Extrudes a 2D path along a specified BOSL2 direction.
    - [`dirAsName()`](./_core/utils.scad#function-dirasname) Func – Converts a direction vector or constant to its string name.
    - [`booleanDiff()`](./_core/utils.scad#module-booleandiff) Mod – Performs a boolean difference with tagged geometry.
    - [`unMutable()`](./_core/utils.scad#functionmodule-unmutable) Func/Mod – Checks if rendering is in single-pass mode for immutable objects.
    - [`anchorInfo()`](./_core/utils.scad#function-anchorinfo) Func – Retrieves a property or sub-property from $attach\_anchor.
    - [`stack()`](./_core/utils.scad#module-stack) Mod – Stacks a child geometry on top of a parent, centered in x-y.
    - [`miterCut()`](./_core/utils.scad#module-mitercut) Mod – Creates a miter cut for profiles,tubes or any geometry using BOSL2 attach
    - [`alignWith`](./_core/utils.scad#module-alignwith) Mod – Aligns child geometry along a line segment between two 3D points.
    

## 25. [masonry.scad](./_materials/masonry.scad)

Atchitecture, Material, Masonry  
    - [`masonrySpecs()`](./_materials/masonry.scad#function-masonryspecs) Func – Retrieves masonry specifications by name and property.
    

## 26. [metal.scad](./_materials/metal.scad)

Architecture, Metal  
    - [`metalSpecs()`](./_materials/metal.scad#function-metalspecs) Func – Retrieves metal specifications by name and property.
    - [`hssProfile()`](./_materials/metal.scad#function-hssprofile) Func – Generates a 2D path for a hollow structural section (HSS) profile.
    - [`pipeProfile()`](./_materials/metal.scad#function-pipeprofile) Func – Generates a 2D path for a circular pipe profile.
    - [`cornerProfile()`](./_materials/metal.scad#function-cornerprofile) Func – Generates a 2D path for an L-shaped corner (angle) profile with optional rounding.
    - [`channelProfile()`](./_materials/metal.scad#function-channelprofile) Func – Generates a 2D path for a C-shaped channel profile.
    - [`iBeamProfile()`](./_materials/metal.scad#function-ibeamprofile) Func – Generates a 2D path for an I-beam profile.
    - [`tBeamProfile()`](./_materials/metal.scad#function-tbeamprofile) Func – Generates a 2D path for a T-beam profile.
    - [`railProfile()`](./_materials/metal.scad#function-railprofile) Func – Generates a 2D path for a rail profile (T-shaped with wider head).
    - [`resolveAnchor()`](./_materials/metal.scad#function-resolveanchor) Func – Converts named or numeric anchors to 2D/3D vectors.
    

## 27. [multi\_material.scad](./_materials/multi_material.scad)

Multi material specs  
    - [`materialSpec()`](./_materials/multi_material.scad#function-materialspec) Func – Retrieves material properties for a specified material type and name.
    

## 28. [wood.scad](./_materials/wood.scad)

Material specs  
    - [`woodSpecs()`](./_materials/wood.scad#function-woodspecs) Func – Retrieves wood specifications by name and property.
    

