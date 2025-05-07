# Table of Contents

## List of Files

**Superstructure:** 

- [space.scad](#1-spacescad) ([docs](space.scad))
Architecture space definitions
- [roof.scad](#2-roofscad) ([docs](roof.scad))
Architecture, Roofs
- [masonry-structure.scad](#4-masonry-structurescad) ([docs](masonry-structure.scad))
Masonry, Foundation,Slabs
- [structure.scad](#5-structurescad) ([docs](structure.scad))
Architecture structure agnostic in term of material
- [roof.scad](#6-roofscad) ([docs](roof.scad))
Architecture, Roofs
- [wood-structure.scad](#7-wood-structurescad) ([docs](wood-structure.scad))
Architecture, Building, Project, Wood
- [metal-structure.scad](#8-metal-structurescad) ([docs](metal-structure.scad))
Architecture, Building, Project, Metal

**Architecture:** 

- [stairs.scad](#3-stairsscad) ([docs](stairs.scad))
Parametric staircase with handrails

**Interior Equipment:** 

- [furniture.scad](#9-furniturescad) ([docs](furniture.scad))
Architecture, Building, Furniture, BIM, Furniture, IfcFurniture
- [electronic.scad](#10-electronicscad) ([docs](electronic.scad))
Architecture, Building, Furniture, BIM, Electronic, IfcElectricAppliance

**Equipment:** 

- [equipment.scad](#11-equipmentscad) ([docs](equipment.scad))
Architecture, Building, Equipment

**Geometry:** 

- [2D.scad](#12-2dscad) ([docs](2D.scad))
2D, Geometry
- [3D.scad](#13-3dscad) ([docs](3D.scad))
3D, Shapes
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
Architecture and geometry constants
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

- [\_common.scad](#25-_commonscad) ([docs](_common.scad))
Material specs constants
- [masonry.scad](#26-masonryscad) ([docs](masonry.scad))
Atchitecture, Material, Masonry
- [metal.scad](#27-metalscad) ([docs](metal.scad))
Architecture, Metal
- [multi\_material.scad](#28-multi_materialscad) ([docs](multi_material.scad))
Multi material specs
- [wood.scad](#29-woodscad) ([docs](wood.scad))
Material specs

## 1. [space.scad](./space.scad)

Architecture space definitions  
    - [`WALL_DEFAULT`](./space.scad#constant-wall_default) Const
    - [`space()`](./space.scad#module-space) Mod – Creates a 3D architectural space with walls and optional metadata. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
    - [`attachWalls()`](./space.scad#module-attachwalls) Mod – Attaches geometry to walls of a space defined by the space module.
    - [`wallAnchor()`](./space.scad#function-wallanchor) Func – Generates a wall anchor name.
    - [`wallGeometry()`](./space.scad#function-wallgeometry) Func – Generates 2D points for a wall's surface in a space.
    - [`spaceWrapper()`](./space.scad#module-spacewrapper) Mod – Wraps a space with attachment capabilities.
    - [`placeOpening()`](./space.scad#module-placeopening) Mod – Places openings (e.g., doors, windows) on space walls.
    - [`hasSpaceParent()`](./space.scad#function-hasspaceparent) Func – Checks if the space module is a direct parent in the call stack.
    - [`divider()`](./space.scad#module-divider) Mod – Creates a divider wall within a space.
    - [`roomBound()`](./space.scad#function-roombound) Func – Calculates the bounding box of a room including wall thickness.
    - [`graduatedWall()`](./space.scad#module-graduatedwall) Mod – Creates a wall with alternating colored segments.
    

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
    

## 6. [roof.scad](./roof.scad)

Architecture, Roofs  
    - [`gableRoof()`](./roof.scad#module-gableroof) Mod – Creates a gabled roof structure with adjustable pitch and dimensions.
    - [`roofCut()`](./roof.scad#module-roofcut) Mod – Creates a slanted roof cutout with configurable rotation and dimensions.
    - [`hippedRoof()`](./roof.scad#module-hippedroof) Mod – Creates a hipped roof structure with adjustable dimensions and pitch.
    - [`ridgeBeam()`](./roof.scad#module-ridgebeam) Mod – Places a rafter along the ridge line of a roof structure.
    - [`hipsBeam()`](./roof.scad#module-hipsbeam) Mod – Places rafters along hip edges of a roof structure.
    - [`roofFrame()`](./roof.scad#module-roofframe) Mod – Generates a roof frame with rafters along a 2D mask.
    - [`rafter()`](./roof.scad#module-rafter) Mod – Creates a 3D rafter with optional pitched ends.
    

## 7. [wood-structure.scad](./wood-structure.scad)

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
    

## 8. [metal-structure.scad](./metal-structure.scad)

Architecture, Building, Project, Metal  
    - [`extrudeMetalProfile()`](./metal-structure.scad#module-extrudemetalprofile) Mod – Extrudes a named metal profile to a specified length
    

## 9. [furniture.scad](./furniture.scad)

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
    

## 10. [electronic.scad](./electronic.scad)

Architecture, Building, Furniture, BIM, Electronic, IfcElectricAppliance  
    - [`television()`](./electronic.scad#module-television) Mod – Creates a parametric television with customizable size and height.
    

## 11. [equipment.scad](./equipment.scad)

Architecture, Building, Equipment  
    - [`waterTank()`](./equipment.scad#module-watertank) Mod – Creates a cylindrical water tank with inspection tap and reinforcements. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
    

## 12. [2D.scad](./_core/2D.scad)

2D, Geometry  
    - [`radius()`](./_core/2D.scad#function-radius) Func – Calculates radius of golden spiral at a given angle
    - [`phi()`](./_core/2D.scad#function-phi) Func – Returns the golden ratio (φ or phi)
    - [`arc()`](./_core/2D.scad#module-arc) Mod – Creates a 2D arc with specified radius, thickness, and angle range.
    - [`goldenRectangle()`](./_core/2D.scad#module-goldenrectangle) Mod – Creates a golden rectangle with an inscribed Fibonacci spiral.
    - [`vesicaPiscis()`](./_core/2D.scad#module-vesicapiscis) Mod – Creates a 2D Vesica Piscis shape.
    - [`parallelogram()`](./_core/2D.scad#function-parallelogram) Func – Generates a 2D parallelogram path with optional skew and rounded corners.
    - [`boundingRect()`](./_core/2D.scad#function-boundingrect) Func – Converts bounding box corners to a rectangle's 4 corner points
    - [`radiusFromChord()`](./_core/2D.scad#function-radiusfromchord) Func – Calculates the radius of a circle from a chord length and y-coordinate.
    - [`radiusFromLineDistance()`](./_core/2D.scad#function-radiusfromlinedistance) Func – Computes the radius of a circle from a chord length and the sagitta (distance to the circle's perimeter).
    - [`sheet_count()`](./_core/2D.scad#function-sheet_count) Func – Calculates the number of sheets needed to cover an area.
    - [`sheetWasteAreaByAxis()`](./_core/2D.scad#function-sheetwasteareabyaxis) Func – Calculates the effective edge waste when covering an area with sheets.
    - [`isSheetOrientedBest()`](./_core/2D.scad#function-issheetorientedbest) Func – Determines if the sheet orientation minimizes waste.
    - [`yMirrorPath()`](./_core/2D.scad#function-ymirrorpath) Func – Mirrors a 2D path across the Y-axis.
    - [`perimeter()`](./_core/2D.scad#function-perimeter) Func – Calculates the perimeter of a 2D rectangle.
    

## 13. [3D.scad](./_core/3D.scad)

3D, Shapes  
    - [`tracePoint()`](./_core/3D.scad#function-tracepoint) Func – Defines a point on a trace path with Bezier control information.
    - [`trace2BezierPath()`](./_core/3D.scad#function-trace2bezierpath) Func – Converts a trace path into a Bezier path specification.
    - [`trace2Bezier()`](./_core/3D.scad#function-trace2bezier) Func – Converts a trace path into a Bezier curve of points.
    - [`parallelepiped()`](./_core/3D.scad#module-parallelepiped) Mod – Extrudes a parallelogram into a 3D parallelepiped with specified depth.
    - [`gableShape()`](./_core/3D.scad#module-gableshape) Mod – Creates a gable-shaped prism with adjustable pitch and thickness.
    - [`pieSlice()`](./_core/3D.scad#module-pieslice) Mod – Creates a 3D pie slice (cylindrical sector) with specified dimensions
    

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
    - [`apply_color()`](./_core/colors.scad#module-apply_color) Mod – Applies the $color special variable to geometry if defined.
    

## 16. [constants.scad](./_core/constants.scad)

Architecture and geometry constants  
    - [`X`](./_core/constants.scad#constant-x) Const
    - [`Y`](./_core/constants.scad#constant-y) Const
    - [`Z`](./_core/constants.scad#constant-z) Const
    - [`HORIZONTAL`](./_core/constants.scad#constant-horizontal) Const
    - [`VERTICAL`](./_core/constants.scad#constant-vertical) Const
    - [`SIDES`](./_core/constants.scad#constant-sides) Const
    - [`INCH`](./_core/constants.scad#constant-inch) Const – A constant containing the  number of millimeters in an inch. `25.4`
    - [`OFFSET`](./_core/constants.scad#constant-offset) Const
    - [`CLEARANCE`](./_core/constants.scad#constant-clearance) Const
    - [`EPSILON`](./_core/constants.scad#constant-epsilon) Const – A tiny value to compare floating point values.  `1e-9`
    - [`meters()`](./_core/constants.scad#function-meters) Func – Converts lengths from meters to millimeters.
    - [`asMeters()`](./_core/constants.scad#function-asmeters) Func – Converts lengths from meters to millimeters.
    - [`mm2_to_m2()`](./_core/constants.scad#function-mm2_to_m2) Func – Converts an area from square millimeters to square meters.
    - [`mm3_to_m3()`](./_core/constants.scad#function-mm3_to_m3) Func – Converts volume from cubic millimeters to cubic meters.
    - [`GRAVITY`](./_core/constants.scad#constant-gravity) Const
    - [`RENDER_SIMPLIFIED`](./_core/constants.scad#constant-render_simplified) Const
    - [`RENDER_STANDARD`](./_core/constants.scad#constant-render_standard) Const
    - [`RENDER_DETAILED`](./_core/constants.scad#constant-render_detailed) Const
    - [`VIEW_3D`](./_core/constants.scad#constant-view_3d) Const
    - [`VIEW_PLAN`](./_core/constants.scad#constant-view_plan) Const
    - [`VIEW_ELEVATION`](./_core/constants.scad#constant-view_elevation) Const
    - [`rendering()`](./_core/constants.scad#function-rendering) Func – Returns the current rendering detail level.
    - [`valueByRendering()`](./_core/constants.scad#function-valuebyrendering) Func – Returns a value based on the current rendering level.
    - [`corners()`](./_core/constants.scad#function-corners) Func – Returns the four corner anchors of a specified face.
    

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
    

## 19. [distribute.scad](./_core/distribute.scad)

Geometry distribution helpers  
    - [`segmentsCrossing`](./_core/distribute.scad#function-segmentscrossing) Func – Generates line segments intersecting a 2D polygon at regular intervals.
    - [`rectangularFrame`](./_core/distribute.scad#module-rectangularframe) Mod – Creates a rectangular frame of beams for structural applications <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
    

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
    

## 21. [math.scad](./_core/math.scad)

Math library  
    - [`decRound()`](./_core/math.scad#function-decround) Func – Rounds a number to a specified number of decimal places using a pre-adjustment step.
    - [`adjustValue()`](./_core/math.scad#function-adjustvalue) Func – Slightly adjusts a value away from zero using EPSILON.
    - [`evenOddSign()`](./_core/math.scad#function-evenoddsign) Func – Returns -1 for odd numbers and +1 for even numbers.
    - [`bipolar()`](./_core/math.scad#function-bipolar) Func – Maps a boolean to a bipolar numeric value (true to 1, false to -1).
    - [`clamp()`](./_core/math.scad#function-clamp) Func – Clamps a value to a specified range.
    

## 22. [metadata.scad](./_core/metadata.scad)

Architecture, Metadata  
- [Constants](./_core/metadata.scad#section-constants)  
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
    - [`CR`](./_core/strings.scad#constant-cr) Const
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
    

## 25. [\_common.scad](./_materials/_common.scad)

Material specs constants  
    - [`MATERIAL_DENSITY`](./_materials/_common.scad#constant-material_density) Const
    - [`MATERIAL_COMPRESSIVE_STRENGTH`](./_materials/_common.scad#constant-material_compressive_strength) Const
    - [`MATERIAL_ELASTICITY`](./_materials/_common.scad#constant-material_elasticity) Const
    - [`MATERIAL_STRENGTH_CLASS`](./_materials/_common.scad#constant-material_strength_class) Const
    - [`MATERIAL_APPLICATION`](./_materials/_common.scad#constant-material_application) Const
    - [`MATERIAL_DESCRIPTION`](./_materials/_common.scad#constant-material_description) Const
    

## 26. [masonry.scad](./_materials/masonry.scad)

Atchitecture, Material, Masonry  
    - [`masonrySpecs()`](./_materials/masonry.scad#function-masonryspecs) Func – Retrieves masonry specifications by name and property.
    

## 27. [metal.scad](./_materials/metal.scad)

Architecture, Metal  
    - [`hssProfile()`](./_materials/metal.scad#function-hssprofile) Func – Generates a 2D path for a hollow structural section (HSS) profile.
    - [`pipeProfile()`](./_materials/metal.scad#function-pipeprofile) Func – Generates a 2D path for a circular pipe profile.
    - [`cornerProfile()`](./_materials/metal.scad#function-cornerprofile) Func – Generates a 2D path for an L-shaped corner (angle) profile with optional rounding.
    - [`channelProfile()`](./_materials/metal.scad#function-channelprofile) Func – Generates a 2D path for a C-shaped channel profile.
    - [`iBeamProfile()`](./_materials/metal.scad#function-ibeamprofile) Func – Generates a 2D path for an I-beam profile.
    - [`tBeamProfile()`](./_materials/metal.scad#function-tbeamprofile) Func – Generates a 2D path for a T-beam profile.
    - [`railProfile()`](./_materials/metal.scad#function-railprofile) Func – Generates a 2D path for a rail profile (T-shaped with wider head).
    - [`metalSpecs()`](./_materials/metal.scad#function-metalspecs) Func – Retrieves metal specifications by name and property.
    - [`resolveAnchor()`](./_materials/metal.scad#function-resolveanchor) Func – Converts named or numeric anchors to 2D/3D vectors.
    

## 28. [multi\_material.scad](./_materials/multi_material.scad)

Multi material specs  
    - [`materialSpec()`](./_materials/multi_material.scad#function-materialspec) Func – Retrieves material properties for a specified material type and name.
    

## 29. [wood.scad](./_materials/wood.scad)

Material specs  
    - [`woodSpecs()`](./_materials/wood.scad#function-woodspecs) Func – Retrieves wood specifications by name and property.
    

