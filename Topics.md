# Topic Index

An index of topics, with related functions, modules, and constants.

**0**: [2D Geometry](#2d-geometry), [2D Shapes](#2d-shapes)

**A**: [Alignment](#alignment), [Anchoring](#anchoring), [Anchors](#anchors), [Animation](#animation), [Architectural Modeling](#architectural-modeling), [Architecture](#architecture), [Area](#area), [Attachment](#attachment)

**B**: [Beams](#beams), [Bed](#bed), [Boolean](#boolean), [Boolean Operations](#boolean-operations), [Bounding Box](#bounding-box), [Bounds](#bounds)

**C**: [Calculations](#calculations), [Chairs](#chairs), [Circle](#circle), [Cladding](#cladding), [Color](#color), [Colors](#colors), [Comparison](#comparison), [Constants](#constants), [Construction](#construction), [Control Flow](#control-flow), [Conversion](#conversion), [Cost Estimation](#cost-estimation), [Costing](#costing), [Curves](#curves)

**D**: [Data Structures](#data-structures), [Decoration](#decoration), [Decorative](#decorative), [Dimensions](#dimensions), [Directions](#directions), [Display](#display), [Dresser](#dresser)

**E**: [Electronics](#electronics), [Extrusion](#extrusion)

**F**: [Fabric](#fabric), [Fibonacci](#fibonacci), [Floating Point](#floating-point), [Flooring](#flooring), [Footing](#footing), [Formatting](#formatting), [Foundations](#foundations), [Framing](#framing), [Functions](#functions), [Furniture](#furniture)

**G**: [Geometry](#geometry), [Golden Ratio](#golden-ratio), [Ground](#ground)

**H**: [Helpers](#helpers)

**I**: [IFC](#ifc), [Interior](#interior), [Interior Design](#interior-design), [Interior Systems](#interior-systems), [Intersections](#intersections)

**L**: [Lighting](#lighting)

**M**: [Mapping](#mapping), [Masonry Properties](#masonry-properties), [Material Efficiency](#material-efficiency), [Material Optimization](#material-optimization), [Material Planning](#material-planning), [Materials](#materials), [Math](#math), [Mathematics](#mathematics), [Measurement](#measurement), [Metadata](#metadata), [Metal](#metal), [Metal Profiles](#metal-profiles), [Metal Properties](#metal-properties), [Modification](#modification), [Modular Design](#modular-design)

**N**: [Number Display](#number-display), [Number Parsing](#number-parsing), [Number Theory](#number-theory), [Numbers](#numbers), [Numerical Integration](#numerical-integration)

**O**: [Office](#office), [Openings](#openings), [Orientation](#orientation)

**P**: [Parametric Curves](#parametric-curves), [Parsing](#parsing), [Path Manipulation](#path-manipulation), [Paths](#paths), [Pattern Matching](#pattern-matching), [Patterns](#patterns), [Physics](#physics), [Pile](#pile), [Pillars](#pillars), [Points](#points), [Positioning](#positioning), [Profiles](#profiles)

**R**: [Radius](#radius), [Rectangle](#rectangle), [Rendering](#rendering), [Roofing](#roofing), [Rooms](#rooms)

**S**: [Safety](#safety), [Search](#search), [Shapes](#shapes), [Shelf](#shelf), [Size](#size), [Slab](#slab), [Specifications](#specifications), [Spirals](#spirals), [Stairs](#stairs), [Stools](#stools), [String](#string), [String Formatting](#string-formatting), [String Manipulation](#string-manipulation), [Structural](#structural), [Structures](#structures), [Superstructure](#superstructure)

**T**: [Tables](#tables), [Tagging](#tagging), [Tanks](#tanks), [Text](#text), [Text Formatting](#text-formatting), [Text Processing](#text-processing), [Transformation](#transformation), [Transformations](#transformations), [Trigonometry](#trigonometry)

**U**: [Unit Conversion](#unit-conversion), [Units](#units), [Utilities](#utilities)

**V**: [Validation](#validation), [Vectors](#vectors), [ViewManagement](#viewmanagement), [Visualization](#visualization), [Volume](#volume)

**W**: [Walls](#walls), [Waves](#waves), [Weight](#weight), [Wood Properties](#wood-properties)

### 2D Geometry

- [`parallelogram()`](./_core/2D.scad#function-parallelogram) Func – Generates a 2D parallelogram path with optional skew and rounded corners.

### 2D Shapes

- [`vesicaPiscis()`](./_core/2D.scad#module-vesicapiscis) Mod – Creates a 2D Vesica Piscis shape.

### Alignment

- [`alignWith`](./_core/utils.scad#module-alignwith) Mod – Aligns child geometry along a line segment between two 3D points.
- [`stack()`](./_core/utils.scad#module-stack) Mod – Stacks a child geometry on top of a parent, centered in x-y.

### Anchoring

- [`resolveAnchor()`](./_materials/metal.scad#function-resolveanchor) Func – Converts named or numeric anchors to 2D/3D vectors.

### Anchors

- [`corners()`](./_core/constants.scad#function-corners) Func – Returns the four corner anchors of a specified face.

### Animation

- [`dropletWave()`](./_core/curves.scad#function-dropletwave) Func – Calculates the height of a damped sinusoidal wave emanating from a point.

### Architectural Modeling

- [`materialSpecs()`](./_core/metadata.scad#function-materialspecs) Func – Defines a material specification with properties like price and quantity.

### Architecture

- [`attachWalls()`](./space.scad#module-attachwalls) Mod – Attaches geometry to walls of a space defined by the space module.
- [`divider()`](./space.scad#module-divider) Mod – Creates a divider wall within a space.
- [`footingCaisson()`](./masonry-structure.scad#module-footingcaisson) Mod – Creates a parametric caisson foundation.
- [`footingPad()`](./masonry-structure.scad#module-footingpad) Mod – Creates a parametric pad footing for columns.
- [`footingPileCap()`](./masonry-structure.scad#module-footingpilecap) Mod – Creates a parametric pile cap for connecting piles to columns.
- [`gableRoof()`](./roof.scad#module-gableroof) Mod – Creates a gabled roof structure with adjustable pitch and dimensions.
- [`graduatedWall()`](./space.scad#module-graduatedwall) Mod – Creates a wall with alternating colored segments.
- [`handrail()`](./stairs.scad#module-handrail) Mod – Creates a parametric handrail for staircases.
- [`hasSpaceParent()`](./space.scad#function-hasspaceparent) Func – Checks if the space module is a direct parent in the call stack.
- [`hippedRoof()`](./roof.scad#module-hippedroof) Mod – Creates a hipped roof structure with adjustable dimensions and pitch.
- [`hipsBeam()`](./roof.scad#module-hipsbeam) Mod – Places rafters along hip edges of a roof structure.
- [`pile()`](./masonry-structure.scad#module-pile) Mod – Creates a parametric pile (driven or bored).
- [`pillar()`](./structure.scad#module-pillar) Mod – Creates a parametric pillar with rectangular or circular cross-section and configurable material. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`placeFurniture()`](./furniture.scad#functionmodule-placefurniture) Func/Mod – Positions furniture at specified anchor points within a space
- [`placeOpening()`](./space.scad#module-placeopening) Mod – Places openings (e.g., doors, windows) on space walls.
- [`rafter()`](./roof.scad#module-rafter) Mod – Creates a 3D rafter with optional pitched ends.
- [`ridgeBeam()`](./roof.scad#module-ridgebeam) Mod – Places a rafter along the ridge line of a roof structure.
- [`roofCut()`](./roof.scad#module-roofcut) Mod – Creates a slanted roof cutout with configurable rotation and dimensions.
- [`roofFrame()`](./roof.scad#module-roofframe) Mod – Generates a roof frame with rafters along a 2D mask.
- [`roomBound()`](./space.scad#function-roombound) Func – Calculates the bounding box of a room including wall thickness.
- [`slab()`](./masonry-structure.scad#module-slab) Mod – Creates a parametric slab with customizable dimensions
- [`space()`](./space.scad#module-space) Mod – Creates a 3D architectural space with walls and optional metadata. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`spaceWrapper()`](./space.scad#module-spacewrapper) Mod – Wraps a space with attachment capabilities.
- [`spiralStairs()`](./stairs.scad#module-spiralstairs) Mod – Creates a parametric spiral staircase.
- [`spots()`](./lighting.scad#module-spots) Mod – Creates a series of conical spotlights with customizable dimensions.
- [`stack()`](./_core/utils.scad#module-stack) Mod – Stacks a child geometry on top of a parent, centered in x-y.
- [`stairs()`](./stairs.scad#module-stairs) Mod – Creates a parametric staircase with customizable dimensions.
- [`trunkPlatform()`](./wood-structure.scad#module-trunkplatform) Mod – Creates a foundational platform supported by vertical and horizontal logs.
- [`wallFooting()`](./masonry-structure.scad#module-wallfooting) Mod – Creates a parametric strip footing for walls.
- [`wallGeometry()`](./space.scad#function-wallgeometry) Func – Generates 2D points for a wall's surface in a space.

### Area

- [`MM2_TO_M2`](./_core/constants.scad#constant-mm2_to_m2) Const – Conversion factor from square millimeters to square meters.

### Attachment

- [`attachWalls()`](./space.scad#module-attachwalls) Mod – Attaches geometry to walls of a space defined by the space module.
- [`spaceWrapper()`](./space.scad#module-spacewrapper) Mod – Wraps a space with attachment capabilities.

### Beams

- [`rectangularFrame`](./structure.scad#module-rectangularframe) Mod – Creates a rectangular frame of beams for structural applications <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>

### Bed

- [`bed()`](./furniture.scad#module-bed) Mod – Creates a parametric bed with adjustable size and features.

### Boolean

- [`bipolar()`](./_core/math.scad#function-bipolar) Func – Maps a boolean to a bipolar numeric value (true to 1, false to -1).

### Boolean Operations

- [`booleanDiff()`](./_core/utils.scad#module-booleandiff) Mod – Performs a boolean difference with tagged geometry.

### Bounding Box

- [`boundingSize()`](./_core/geometry.scad#function-boundingsize) Func – Computes the total bounding size of a given path in 3D space.

### Bounds

- [`boundingRect()`](./_core/2D.scad#function-boundingrect) Func – Converts bounding box corners to a rectangle's 4 corner points

### Calculations

- [`GRAVITY`](./_core/constants.scad#constant-gravity) Const – Standard gravitational acceleration in meters per second squared.

### Chairs

- [`diningChair()`](./furniture.scad#module-diningchair) Mod – Creates a customizable dining chair with specified seat dimensions, backrest, and height.

### Circle

- [`radiusFromLineDistance()`](./_core/2D.scad#function-radiusfromlinedistance) Func – Computes the radius of a circle from a chord length and the sagitta (distance to the circle's perimeter).

### Cladding

- [`cladding()`](./wood-structure.scad#module-cladding) Mod – Generates a cladding structure with battens and blades.

### Color

- [`applyColor()`](./_core/colors.scad#module-applycolor) Mod – Applies the $color special variable to geometry if defined.

### Colors

- [`matColor()`](./_core/colors.scad#function-matcolor) Func – Returns the color corresponding to a given material.
- [`matColorSpec()`](./_core/colors.scad#function-matcolorspec) Func – Returns the color specification for a given material.

### Comparison

- [`equals()`](./_core/strings.scad#function-equals) Func – Compares two strings for equality.

### Constants

- [`EPSILON`](./_core/constants.scad#constant-epsilon) Const – A tiny value to compare floating point values.  `1e-9`
- [`INCH`](./_core/constants.scad#constant-inch) Const – A constant containing the  number of millimeters in an inch. `25.4`
- [`phi()`](./_core/2D.scad#function-phi) Func – Returns the golden ratio (φ or phi)
- [`RENDER_DETAILED`](./_core/constants.scad#constant-render_detailed) Const – Rendering detailed
- [`RENDER_SIMPLIFIED`](./_core/constants.scad#constant-render_simplified) Const – Rendering detail simplified
- [`RENDER_STANDARD`](./_core/constants.scad#constant-render_standard) Const – Rendering standard
- [`VIEW_3D`](./_core/constants.scad#constant-view_3d) Const – Rendering view in 3D
- [`VIEW_ELEVATION`](./_core/constants.scad#constant-view_elevation) Const – Rendering view in elevation
- [`VIEW_PLAN`](./_core/constants.scad#constant-view_plan) Const – Rendering view in plan

### Construction

- [`cladding()`](./wood-structure.scad#module-cladding) Mod – Generates a cladding structure with battens and blades.
- [`deck()`](./wood-structure.scad#module-deck) Mod – Creates a deck with evenly spaced planks in a specified direction.
- [`isSheetOrientedBest()`](./_core/2D.scad#function-issheetorientedbest) Func – Determines if the sheet orientation minimizes waste.
- [`joist()`](./wood-structure.scad#module-joist) Mod – Creates a floor joist system with rim boards in a specified direction.
- [`masonrySpecs()`](./_materials/masonry.scad#function-masonryspecs) Func – Retrieves masonry specifications by name and property.
- [`metalSpecs()`](./_materials/metal.scad#function-metalspecs) Func – Retrieves metal specifications by name and property.
- [`mm2_to_m2()`](./_core/constants.scad#function-mm2_to_m2) Func – Converts an area from square millimeters to square meters.
- [`plank()`](./wood-structure.scad#module-plank) Mod – Creates a rounded cuboid plank with optional indexed text. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`sheetCount()`](./_core/2D.scad#function-sheetcount) Func – Calculates the number of sheets needed to cover an area.
- [`sheetWasteAreaByAxis()`](./_core/2D.scad#function-sheetwasteareabyaxis) Func – Calculates the effective edge waste when covering an area with sheets.
- [`studWallFrame()`](./wood-structure.scad#module-studwallframe) Mod – Generates a wood-framed wall with vertical studs.
- [`woodSheathing()`](./wood-structure.scad#module-woodsheathing) Mod – Creates a wall sheathing with oriented panels and optional metadata. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`woodSpecs()`](./_materials/wood.scad#function-woodspecs) Func – Retrieves wood specifications by name and property.

### Control Flow

- [`fallback_if()`](./_core/strings.scad#function-fallback_if) Func – Returns a fallback value if the input matches an error condition.

### Conversion

- [`FEET`](./_core/constants.scad#constant-feet) Const – Defines the length of one foot in millimeters.
- [`MM2_TO_M2`](./_core/constants.scad#constant-mm2_to_m2) Const – Conversion factor from square millimeters to square meters.
- [`MM3_TO_M3`](./_core/constants.scad#constant-mm3_to_m3) Const – Conversion factor from cubic millimeters to cubic meters.

### Cost Estimation

- [`materialSpecs()`](./_core/metadata.scad#function-materialspecs) Func – Defines a material specification with properties like price and quantity.

### Costing

- [`woodSheathing()`](./wood-structure.scad#module-woodsheathing) Mod – Creates a wall sheathing with oriented panels and optional metadata. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>

### Curves

- [`arc()`](./_core/2D.scad#module-arc) Mod – Creates a 2D arc with specified radius, thickness, and angle range.
- [`sine_formula()`](./_core/curves.scad#function-sine_formula) Func – Calculates the y-value for a specific sine curve formula.

### Data Structures

- [`anchorInfo()`](./_core/utils.scad#function-anchorinfo) Func – Retrieves a property or sub-property from $attach\_anchor.

### Decoration

- [`curtain()`](./furniture.scad#module-curtain) Mod – Creates a 3D curtain with configurable draping and folds

### Decorative

- [`vPanels()`](./wood-structure.scad#module-vpanels) Mod – Creates a grid of V-shaped panels between horizontal beams.

### Dimensions

- [`is_dim_pair()`](./_core/assert.scad#function-is_dim_pair) Func – Checks if an array represents a valid pair of dimensions.

### Directions

- [`dirAsName()`](./_core/utils.scad#function-dirasname) Func – Converts a direction vector or constant to its string name.

### Display

- [`info()`](./_core/metadata.scad#module-info) Mod – Displays formatted metadata information.
- [`printData()`](./_core/metadata.scad#module-printdata) Mod – Prints a formatted data block.

### Dresser

- [`dresser()`](./furniture.scad#module-dresser) Mod – Creates a dresser

### Electronics

- [`television()`](./electronic.scad#module-television) Mod – Creates a parametric television with customizable size and height.

### Extrusion

- [`extrude()`](./_core/utils.scad#module-extrude) Mod – Extrudes a 2D path along a specified BOSL2 direction.
- [`rafter()`](./roof.scad#module-rafter) Mod – Creates a 3D rafter with optional pitched ends.

### Fabric

- [`curtain()`](./furniture.scad#module-curtain) Mod – Creates a 3D curtain with configurable draping and folds

### Fibonacci

- [`radius()`](./_core/2D.scad#function-radius) Func – Calculates radius of golden spiral at a given angle

### Floating Point

- [`adjustValue()`](./_core/math.scad#function-adjustvalue) Func – Slightly adjusts a value away from zero using EPSILON.
- [`decRound()`](./_core/math.scad#function-decround) Func – Rounds a number to a specified number of decimal places using a pre-adjustment step.

### Flooring

- [`deck()`](./wood-structure.scad#module-deck) Mod – Creates a deck with evenly spaced planks in a specified direction.
- [`joist()`](./wood-structure.scad#module-joist) Mod – Creates a floor joist system with rim boards in a specified direction.

### Footing

- [`footingCaisson()`](./masonry-structure.scad#module-footingcaisson) Mod – Creates a parametric caisson foundation.
- [`footingPad()`](./masonry-structure.scad#module-footingpad) Mod – Creates a parametric pad footing for columns.
- [`footingPileCap()`](./masonry-structure.scad#module-footingpilecap) Mod – Creates a parametric pile cap for connecting piles to columns.
- [`wallFooting()`](./masonry-structure.scad#module-wallfooting) Mod – Creates a parametric strip footing for walls.

### Formatting

- [`formatWeight()`](./_core/strings.scad#function-formatweight) Func – Formats a weight in kilograms or tons with appropriate units.

### Foundations

- [`footingCaisson()`](./masonry-structure.scad#module-footingcaisson) Mod – Creates a parametric caisson foundation.
- [`footingPad()`](./masonry-structure.scad#module-footingpad) Mod – Creates a parametric pad footing for columns.
- [`footingPileCap()`](./masonry-structure.scad#module-footingpilecap) Mod – Creates a parametric pile cap for connecting piles to columns.
- [`pile()`](./masonry-structure.scad#module-pile) Mod – Creates a parametric pile (driven or bored).
- [`trunkPlatform()`](./wood-structure.scad#module-trunkplatform) Mod – Creates a foundational platform supported by vertical and horizontal logs.
- [`wallFooting()`](./masonry-structure.scad#module-wallfooting) Mod – Creates a parametric strip footing for walls.

### Framing

- [`rectangularFrame`](./structure.scad#module-rectangularframe) Mod – Creates a rectangular frame of beams for structural applications <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`studWallFrame()`](./wood-structure.scad#module-studwallframe) Mod – Generates a wood-framed wall with vertical studs.

### Functions

- [`rendering()`](./_core/constants.scad#function-rendering) Func – Returns the current rendering detail level.

### Furniture

- [`bed()`](./furniture.scad#module-bed) Mod – Creates a parametric bed with adjustable size and features.
- [`desk()`](./furniture.scad#module-desk) Mod – Creates a desk
- [`diningChair()`](./furniture.scad#module-diningchair) Mod – Creates a customizable dining chair with specified seat dimensions, backrest, and height.
- [`dresser()`](./furniture.scad#module-dresser) Mod – Creates a dresser
- [`placeFurniture()`](./furniture.scad#functionmodule-placefurniture) Func/Mod – Positions furniture at specified anchor points within a space
- [`shelf()`](./furniture.scad#module-shelf) Mod – Creates a parametric furniture
- [`squareTable()`](./furniture.scad#module-squaretable) Mod – Creates a square table with customizable size and height based on the number of seats.
- [`stool()`](./furniture.scad#module-stool) Mod – Creates a customizable stool with a seat and four legs.
- [`television()`](./electronic.scad#module-television) Mod – Creates a parametric television with customizable size and height.
- [`trunkPlatform()`](./wood-structure.scad#module-trunkplatform) Mod – Creates a foundational platform supported by vertical and horizontal logs.

### Geometry

- [`alignWith`](./_core/utils.scad#module-alignwith) Mod – Aligns child geometry along a line segment between two 3D points.
- [`anchorInfo()`](./_core/utils.scad#function-anchorinfo) Func – Retrieves a property or sub-property from $attach\_anchor.
- [`applyColor()`](./_core/colors.scad#module-applycolor) Mod – Applies the $color special variable to geometry if defined.
- [`arc()`](./_core/2D.scad#module-arc) Mod – Creates a 2D arc with specified radius, thickness, and angle range.
- [`asMeters()`](./_core/constants.scad#function-asmeters) Func – Converts lengths from meters to millimeters.
- [`attachWalls()`](./space.scad#module-attachwalls) Mod – Attaches geometry to walls of a space defined by the space module.
- [`beam()`](./structure.scad#module-beam) Mod – Creates a parametric beam with configurable material (wood, metal, or concrete) and optional indexed text. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`booleanDiff()`](./_core/utils.scad#module-booleandiff) Mod – Performs a boolean difference with tagged geometry.
- [`boundingRect()`](./_core/2D.scad#function-boundingrect) Func – Converts bounding box corners to a rectangle's 4 corner points
- [`boundingSize()`](./_core/geometry.scad#function-boundingsize) Func – Computes the total bounding size of a given path in 3D space.
- [`centerPath()`](./_core/geometry.scad#function-centerpath) Func – Centers a 2D or 3D path around the origin.
- [`cladding()`](./wood-structure.scad#module-cladding) Mod – Generates a cladding structure with battens and blades.
- [`clothoid()`](./_core/curves.scad#function-clothoid) Func – Generates a point on a clothoid (Euler spiral) curve.
- [`corners()`](./_core/constants.scad#function-corners) Func – Returns the four corner anchors of a specified face.
- [`deck()`](./wood-structure.scad#module-deck) Mod – Creates a deck with evenly spaced planks in a specified direction.
- [`dirAsName()`](./_core/utils.scad#function-dirasname) Func – Converts a direction vector or constant to its string name.
- [`divider()`](./space.scad#module-divider) Mod – Creates a divider wall within a space.
- [`extrude()`](./_core/utils.scad#module-extrude) Mod – Extrudes a 2D path along a specified BOSL2 direction.
- [`fibonacciSpiral()`](./_core/curves.scad#function-fibonaccispiral) Func – Generates a Fibonacci (golden) spiral path with optional bounds and centering.
- [`gableRoof()`](./roof.scad#module-gableroof) Mod – Creates a gabled roof structure with adjustable pitch and dimensions.
- [`generalizedClothoid()`](./_core/curves.scad#function-generalizedclothoid) Func – Generates a 2D path for a generalized clothoid curve.
- [`goldenRectangle()`](./_core/curves.scad#module-goldenrectangle) Mod – Creates a golden rectangle with an inscribed Fibonacci spiral.
- [`graduatedWall()`](./space.scad#module-graduatedwall) Mod – Creates a wall with alternating colored segments.
- [`hippedRoof()`](./roof.scad#module-hippedroof) Mod – Creates a hipped roof structure with adjustable dimensions and pitch.
- [`hipsBeam()`](./roof.scad#module-hipsbeam) Mod – Places rafters along hip edges of a roof structure.
- [`isHorizontal()`](./_core/constants.scad#function-ishorizontal) Func – Checks if a direction vector is horizontal.
- [`isLine()`](./_core/assert.scad#function-isline) Func – Checks if a list represents a valid 2D line segment.
- [`isLineIntersectsPolygon()`](./_core/geometry.scad#function-islineintersectspolygon) Func – Checks if a 2D line segment intersects a polygon.
- [`isPoint()`](./_core/assert.scad#function-ispoint) Func – Checks if a value is a valid 2D or 3D point.
- [`isVertical()`](./_core/constants.scad#function-isvertical) Func – Checks if a direction vector is vertical.
- [`joist()`](./wood-structure.scad#module-joist) Mod – Creates a floor joist system with rim boards in a specified direction.
- [`line()`](./_core/geometry.scad#function-line) Func – Creates a line segment from two points.
- [`lineIntersection()`](./_core/geometry.scad#function-lineintersection) Func – Computes the intersection point of two 2D line segments.
- [`lineLength()`](./_core/geometry.scad#function-linelength) Func – Computes the length of a line segment.
- [`linePolygonIntersection()`](./_core/geometry.scad#function-linepolygonintersection) Func – Finds all intersection points between a 2D line segment and a polygon.
- [`meters()`](./_core/constants.scad#function-meters) Func – Converts lengths from meters to millimeters.
- [`midpoint()`](./_core/geometry.scad#function-midpoint) Func – Calculates the midpoint between two points.
- [`miterCut()`](./_core/utils.scad#module-mitercut) Mod – Creates a miter cut for profiles,tubes or any geometry using BOSL2 attach
- [`perimeter()`](./_core/geometry.scad#function-perimeter) Func – Calculates the perimeter of a 2D rectangle.
- [`placeOpening()`](./space.scad#module-placeopening) Mod – Places openings (e.g., doors, windows) on space walls.
- [`plank()`](./wood-structure.scad#module-plank) Mod – Creates a rounded cuboid plank with optional indexed text. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`radiusFromChord()`](./_core/2D.scad#function-radiusfromchord) Func – Calculates the radius of a circle from a chord length and y-coordinate.
- [`radiusFromLineDistance()`](./_core/2D.scad#function-radiusfromlinedistance) Func – Computes the radius of a circle from a chord length and the sagitta (distance to the circle's perimeter).
- [`rafter()`](./roof.scad#module-rafter) Mod – Creates a 3D rafter with optional pitched ends.
- [`ridgeBeam()`](./roof.scad#module-ridgebeam) Mod – Places a rafter along the ridge line of a roof structure.
- [`roofCut()`](./roof.scad#module-roofcut) Mod – Creates a slanted roof cutout with configurable rotation and dimensions.
- [`roofFrame()`](./roof.scad#module-roofframe) Mod – Generates a roof frame with rafters along a 2D mask.
- [`roomBound()`](./space.scad#function-roombound) Func – Calculates the bounding box of a room including wall thickness.
- [`sawtoothWave()`](./_core/curves.scad#function-sawtoothwave) Func – Generates a sawtooth wave path with specified parameters.
- [`segmentsCrossing`](./_core/distribute.scad#function-segmentscrossing) Func – Generates line segments intersecting a 2D polygon at regular intervals.
- [`sineWave()`](./_core/curves.scad#function-sinewave) Func – Generates a 2D path for a sinusoidal wave.
- [`space()`](./space.scad#module-space) Mod – Creates a 3D architectural space with walls and optional metadata. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`spaceWrapper()`](./space.scad#module-spacewrapper) Mod – Wraps a space with attachment capabilities.
- [`stack()`](./_core/utils.scad#module-stack) Mod – Stacks a child geometry on top of a parent, centered in x-y.
- [`studWallFrame()`](./wood-structure.scad#module-studwallframe) Mod – Generates a wood-framed wall with vertical studs.
- [`valueByRendering()`](./_core/constants.scad#function-valuebyrendering) Func – Returns a value based on the current rendering level.
- [`vesicaPiscis()`](./_core/2D.scad#module-vesicapiscis) Mod – Creates a 2D Vesica Piscis shape.
- [`wallAnchor()`](./space.scad#function-wallanchor) Func – Generates a wall anchor name.
- [`wallGeometry()`](./space.scad#function-wallgeometry) Func – Generates 2D points for a wall's surface in a space.
- [`waterTank()`](./equipment.scad#module-watertank) Mod – Creates a cylindrical water tank with inspection tap and reinforcements. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`woodSheathing()`](./wood-structure.scad#module-woodsheathing) Mod – Creates a wall sheathing with oriented panels and optional metadata. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`xLine()`](./_core/geometry.scad#function-xline) Func – Generates a 2D path for a horizontal line segment.
- [`yLine()`](./_core/geometry.scad#function-yline) Func – Generates a 2D path for a vertical line segment.
- [`yMirrorPath()`](./_core/2D.scad#function-ymirrorpath) Func – Mirrors a 2D path across the Y-axis.

### Golden Ratio

- [`phi()`](./_core/2D.scad#function-phi) Func – Returns the golden ratio (φ or phi)
- [`radius()`](./_core/2D.scad#function-radius) Func – Calculates radius of golden spiral at a given angle

### Ground

- [`slab()`](./masonry-structure.scad#module-slab) Mod – Creates a parametric slab with customizable dimensions

### Helpers

- [`wallAnchor()`](./space.scad#function-wallanchor) Func – Generates a wall anchor name.

### IFC

- [`footingCaisson()`](./masonry-structure.scad#module-footingcaisson) Mod – Creates a parametric caisson foundation.
- [`footingPad()`](./masonry-structure.scad#module-footingpad) Mod – Creates a parametric pad footing for columns.
- [`footingPileCap()`](./masonry-structure.scad#module-footingpilecap) Mod – Creates a parametric pile cap for connecting piles to columns.
- [`pile()`](./masonry-structure.scad#module-pile) Mod – Creates a parametric pile (driven or bored).
- [`pillar()`](./structure.scad#module-pillar) Mod – Creates a parametric pillar with rectangular or circular cross-section and configurable material. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`plank()`](./wood-structure.scad#module-plank) Mod – Creates a rounded cuboid plank with optional indexed text. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`slab()`](./masonry-structure.scad#module-slab) Mod – Creates a parametric slab with customizable dimensions
- [`space()`](./space.scad#module-space) Mod – Creates a 3D architectural space with walls and optional metadata. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`television()`](./electronic.scad#module-television) Mod – Creates a parametric television with customizable size and height.
- [`wallFooting()`](./masonry-structure.scad#module-wallfooting) Mod – Creates a parametric strip footing for walls.
- [`waterTank()`](./equipment.scad#module-watertank) Mod – Creates a cylindrical water tank with inspection tap and reinforcements. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>

### Interior

- [`curtain()`](./furniture.scad#module-curtain) Mod – Creates a 3D curtain with configurable draping and folds

### Interior Design

- [`bed()`](./furniture.scad#module-bed) Mod – Creates a parametric bed with adjustable size and features.
- [`ledStrip()`](./lighting.scad#module-ledstrip) Mod – Creates a cylindrical LED strip for interior lighting with customizable lighting properties.
- [`pendantLight()`](./lighting.scad#module-pendantlight) Mod – Creates a pendant light with a cord and light-emitting shade for interior lighting.
- [`slab()`](./masonry-structure.scad#module-slab) Mod – Creates a parametric slab with customizable dimensions
- [`spiralStairs()`](./stairs.scad#module-spiralstairs) Mod – Creates a parametric spiral staircase.
- [`spots()`](./lighting.scad#module-spots) Mod – Creates a series of conical spotlights with customizable dimensions.
- [`stairs()`](./stairs.scad#module-stairs) Mod – Creates a parametric staircase with customizable dimensions.

### Interior Systems

- [`placeFurniture()`](./furniture.scad#functionmodule-placefurniture) Func/Mod – Positions furniture at specified anchor points within a space
- [`television()`](./electronic.scad#module-television) Mod – Creates a parametric television with customizable size and height.

### Intersections

- [`isLineIntersectsPolygon()`](./_core/geometry.scad#function-islineintersectspolygon) Func – Checks if a 2D line segment intersects a polygon.
- [`lineIntersection()`](./_core/geometry.scad#function-lineintersection) Func – Computes the intersection point of two 2D line segments.
- [`linePolygonIntersection()`](./_core/geometry.scad#function-linepolygonintersection) Func – Finds all intersection points between a 2D line segment and a polygon.
- [`segmentsCrossing`](./_core/distribute.scad#function-segmentscrossing) Func – Generates line segments intersecting a 2D polygon at regular intervals.

### Lighting

- [`ledStrip()`](./lighting.scad#module-ledstrip) Mod – Creates a cylindrical LED strip for interior lighting with customizable lighting properties.
- [`lightColor()`](./lighting.scad#module-lightcolor) Mod – Applies a color to children based on a specified color temperature.
- [`pendantLight()`](./lighting.scad#module-pendantlight) Mod – Creates a pendant light with a cord and light-emitting shade for interior lighting.
- [`spots()`](./lighting.scad#module-spots) Mod – Creates a series of conical spotlights with customizable dimensions.
- [`spotSpecs()`](./lighting.scad#function-spotspecs) Func – Retrieves specifications for a spotlight type.
- [`spotTypes()`](./lighting.scad#function-spottypes) Func – Returns a structure of predefined spotlight profiles.

### Mapping

- [`materialFamilyToMaterial()`](./_core/constants.scad#function-materialfamilytomaterial) Func – Maps a material family to a default material name.

### Masonry Properties

- [`masonrySpecs()`](./_materials/masonry.scad#function-masonryspecs) Func – Retrieves masonry specifications by name and property.

### Material Efficiency

- [`sheetWasteAreaByAxis()`](./_core/2D.scad#function-sheetwasteareabyaxis) Func – Calculates the effective edge waste when covering an area with sheets.

### Material Optimization

- [`isSheetOrientedBest()`](./_core/2D.scad#function-issheetorientedbest) Func – Determines if the sheet orientation minimizes waste.

### Material Planning

- [`sheetCount()`](./_core/2D.scad#function-sheetcount) Func – Calculates the number of sheets needed to cover an area.

### Materials

- [`channelProfile()`](./_materials/metal.scad#function-channelprofile) Func – Generates a 2D path for a C-shaped channel profile.
- [`cornerProfile()`](./_materials/metal.scad#function-cornerprofile) Func – Generates a 2D path for an L-shaped corner (angle) profile with optional rounding.
- [`hssProfile()`](./_materials/metal.scad#function-hssprofile) Func – Generates a 2D path for a hollow structural section (HSS) profile.
- [`iBeamProfile()`](./_materials/metal.scad#function-ibeamprofile) Func – Generates a 2D path for an I-beam profile.
- [`isValidMaterialFamilies()`](./_core/constants.scad#function-isvalidmaterialfamilies) Func – Validates if a material family is defined and supported.
- [`lightColor()`](./lighting.scad#module-lightcolor) Mod – Applies a color to children based on a specified color temperature.
- [`MASONRY`](./_core/constants.scad#constant-masonry) Const – Material type identifier for masonry.
- [`masonrySpecs()`](./_materials/masonry.scad#function-masonryspecs) Func – Retrieves masonry specifications by name and property.
- [`matColor()`](./_core/colors.scad#function-matcolor) Func – Returns the color corresponding to a given material.
- [`matColorSpec()`](./_core/colors.scad#function-matcolorspec) Func – Returns the color specification for a given material.
- [`materialFamilyToMaterial()`](./_core/constants.scad#function-materialfamilytomaterial) Func – Maps a material family to a default material name.
- [`materialSpec()`](./_materials/multi_material.scad#function-materialspec) Func – Retrieves material properties for a specified material type and name.
- [`materialSpecs()`](./_core/metadata.scad#function-materialspecs) Func – Defines a material specification with properties like price and quantity.
- [`METAL`](./_core/constants.scad#constant-metal) Const – Material type identifier for metal.
- [`metalSpecs()`](./_materials/metal.scad#function-metalspecs) Func – Retrieves metal specifications by name and property.
- [`pipeProfile()`](./_materials/metal.scad#function-pipeprofile) Func – Generates a 2D path for a circular pipe profile.
- [`railProfile()`](./_materials/metal.scad#function-railprofile) Func – Generates a 2D path for a rail profile (T-shaped with wider head).
- [`STRUCTURE_MATERIAL_FAMILIES`](./_core/constants.scad#constant-structure_material_families) Const – Defines the list of valid material families for staircase components.
- [`tBeamProfile()`](./_materials/metal.scad#function-tbeamprofile) Func – Generates a 2D path for a T-beam profile.
- [`WOOD`](./_core/constants.scad#constant-wood) Const – Material type identifier for wood.
- [`woodSpecs()`](./_materials/wood.scad#function-woodspecs) Func – Retrieves wood specifications by name and property.

### Math

- [`adjustValue()`](./_core/math.scad#function-adjustvalue) Func – Slightly adjusts a value away from zero using EPSILON.
- [`bipolar()`](./_core/math.scad#function-bipolar) Func – Maps a boolean to a bipolar numeric value (true to 1, false to -1).
- [`decRound()`](./_core/math.scad#function-decround) Func – Rounds a number to a specified number of decimal places using a pre-adjustment step.
- [`EPSILON`](./_core/constants.scad#constant-epsilon) Const – A tiny value to compare floating point values.  `1e-9`
- [`sine_formula()`](./_core/curves.scad#function-sine_formula) Func – Calculates the y-value for a specific sine curve formula.

### Mathematics

- [`dropletWave()`](./_core/curves.scad#function-dropletwave) Func – Calculates the height of a damped sinusoidal wave emanating from a point.
- [`evenOddSign()`](./_core/math.scad#function-evenoddsign) Func – Returns -1 for odd numbers and +1 for even numbers.
- [`fibonacciSpiral()`](./_core/curves.scad#function-fibonaccispiral) Func – Generates a Fibonacci (golden) spiral path with optional bounds and centering.
- [`goldenRectangle()`](./_core/curves.scad#module-goldenrectangle) Mod – Creates a golden rectangle with an inscribed Fibonacci spiral.
- [`phi()`](./_core/2D.scad#function-phi) Func – Returns the golden ratio (φ or phi)
- [`radius()`](./_core/2D.scad#function-radius) Func – Calculates radius of golden spiral at a given angle
- [`radiusFromChord()`](./_core/2D.scad#function-radiusfromchord) Func – Calculates the radius of a circle from a chord length and y-coordinate.
- [`sawtoothWave()`](./_core/curves.scad#function-sawtoothwave) Func – Generates a sawtooth wave path with specified parameters.

### Measurement

- [`perimeter()`](./_core/geometry.scad#function-perimeter) Func – Calculates the perimeter of a 2D rectangle.

### Metadata

- [`anchorInfo()`](./_core/utils.scad#function-anchorinfo) Func – Retrieves a property or sub-property from $attach\_anchor.
- [`findMeta()`](./_core/metadata.scad#function-findmeta) Func – Finds a metadata entry by field name.
- [`findMetaValue()`](./_core/metadata.scad#function-findmetavalue) Func – Retrieves the value of a metadata field.
- [`formatInfo()`](./_core/metadata.scad#function-formatinfo) Func – Formats metadata lines for display.
- [`info()`](./_core/metadata.scad#module-info) Mod – Displays formatted metadata information.
- [`metaSpec()`](./_core/metadata.scad#function-metaspec) Func – Retrieves metadata specification for a given property.
- [`parseMetricUnit()`](./_core/metadata.scad#function-parsemetricunit) Func – Parses a string to extract metric and unit components.
- [`retrieveInfo()`](./_core/metadata.scad#function-retrieveinfo) Func – Gathers metadata with specifications.

### Metal

- [`extrudeMetalProfile()`](./metal-structure.scad#module-extrudemetalprofile) Mod – Extrudes a named metal profile to a specified length

### Metal Profiles

- [`channelProfile()`](./_materials/metal.scad#function-channelprofile) Func – Generates a 2D path for a C-shaped channel profile.
- [`cornerProfile()`](./_materials/metal.scad#function-cornerprofile) Func – Generates a 2D path for an L-shaped corner (angle) profile with optional rounding.
- [`hssProfile()`](./_materials/metal.scad#function-hssprofile) Func – Generates a 2D path for a hollow structural section (HSS) profile.
- [`iBeamProfile()`](./_materials/metal.scad#function-ibeamprofile) Func – Generates a 2D path for an I-beam profile.
- [`pipeProfile()`](./_materials/metal.scad#function-pipeprofile) Func – Generates a 2D path for a circular pipe profile.
- [`railProfile()`](./_materials/metal.scad#function-railprofile) Func – Generates a 2D path for a rail profile (T-shaped with wider head).
- [`tBeamProfile()`](./_materials/metal.scad#function-tbeamprofile) Func – Generates a 2D path for a T-beam profile.

### Metal Properties

- [`metalSpecs()`](./_materials/metal.scad#function-metalspecs) Func – Retrieves metal specifications by name and property.

### Modification

- [`roofCut()`](./roof.scad#module-roofcut) Mod – Creates a slanted roof cutout with configurable rotation and dimensions.

### Modular Design

- [`diningChair()`](./furniture.scad#module-diningchair) Mod – Creates a customizable dining chair with specified seat dimensions, backrest, and height.
- [`squareTable()`](./furniture.scad#module-squaretable) Mod – Creates a square table with customizable size and height based on the number of seats.
- [`stool()`](./furniture.scad#module-stool) Mod – Creates a customizable stool with a seat and four legs.

### Number Display

- [`add_thousands_separators()`](./_core/currency.scad#function-add_thousands_separators) Func – Adds thousands separators to an integer string.

### Number Parsing

- [`split_by_decimal()`](./_core/currency.scad#function-split_by_decimal) Func – Splits a string into integer and decimal parts.

### Number Theory

- [`decRound()`](./_core/math.scad#function-decround) Func – Rounds a number to a specified number of decimal places using a pre-adjustment step.

### Numbers

- [`clamp()`](./_core/math.scad#function-clamp) Func – Clamps a value to a specified range.
- [`is_between()`](./_core/assert.scad#function-is_between) Func – Checks if a value is within a specified range.
- [`is_greater_than()`](./_core/assert.scad#function-is_greater_than) Func – Checks if a value is greater than a threshold.
- [`is_less_than()`](./_core/assert.scad#function-is_less_than) Func – Checks if a value is less than a threshold.
- [`is_meters()`](./_core/assert.scad#function-is_meters) Func – Checks if a value is a positive number representing a plausible length in meters.
- [`is_num_positive()`](./_core/assert.scad#function-is_num_positive) Func – Checks if a value is a positive number.

### Numerical Integration

- [`generalizedClothoid()`](./_core/curves.scad#function-generalizedclothoid) Func – Generates a 2D path for a generalized clothoid curve.

### Office

- [`desk()`](./furniture.scad#module-desk) Mod – Creates a desk

### Openings

- [`placeOpening()`](./space.scad#module-placeopening) Mod – Places openings (e.g., doors, windows) on space walls.

### Orientation

- [`isHorizontal()`](./_core/constants.scad#function-ishorizontal) Func – Checks if a direction vector is horizontal.
- [`isVertical()`](./_core/constants.scad#function-isvertical) Func – Checks if a direction vector is vertical.

### Parametric Curves

- [`clothoid()`](./_core/curves.scad#function-clothoid) Func – Generates a point on a clothoid (Euler spiral) curve.
- [`generalizedClothoid()`](./_core/curves.scad#function-generalizedclothoid) Func – Generates a 2D path for a generalized clothoid curve.
- [`sineWave()`](./_core/curves.scad#function-sinewave) Func – Generates a 2D path for a sinusoidal wave.

### Parsing

- [`parseMetricUnit()`](./_core/metadata.scad#function-parsemetricunit) Func – Parses a string to extract metric and unit components.

### Path Manipulation

- [`centerPath()`](./_core/geometry.scad#function-centerpath) Func – Centers a 2D or 3D path around the origin.
- [`yMirrorPath()`](./_core/2D.scad#function-ymirrorpath) Func – Mirrors a 2D path across the Y-axis.

### Paths

- [`segmentsCrossing`](./_core/distribute.scad#function-segmentscrossing) Func – Generates line segments intersecting a 2D polygon at regular intervals.
- [`xLine()`](./_core/geometry.scad#function-xline) Func – Generates a 2D path for a horizontal line segment.
- [`yLine()`](./_core/geometry.scad#function-yline) Func – Generates a 2D path for a vertical line segment.

### Pattern Matching

- [`ends_with()`](./_core/strings.scad#function-ends_with) Func – Checks if a string ends with a specified substring.
- [`index_of()`](./_core/strings.scad#function-index_of) Func – Finds the first occurrence of a pattern in a string.
- [`starts_with()`](./_core/strings.scad#function-starts_with) Func – Checks if a string starts with a specified substring.

### Patterns

- [`vPanels()`](./wood-structure.scad#module-vpanels) Mod – Creates a grid of V-shaped panels between horizontal beams.

### Physics

- [`GRAVITY`](./_core/constants.scad#constant-gravity) Const – Standard gravitational acceleration in meters per second squared.

### Pile

- [`pile()`](./masonry-structure.scad#module-pile) Mod – Creates a parametric pile (driven or bored).

### Pillars

- [`obliquePillar()`](./wood-structure.scad#module-obliquepillar) Mod – Creates an oblique pillar with customizable sections and tilt. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>

### Points

- [`boundingRect()`](./_core/2D.scad#function-boundingrect) Func – Converts bounding box corners to a rectangle's 4 corner points

### Positioning

- [`placeFurniture()`](./furniture.scad#functionmodule-placefurniture) Func/Mod – Positions furniture at specified anchor points within a space

### Profiles

- [`extrudeMetalProfile()`](./metal-structure.scad#module-extrudemetalprofile) Mod – Extrudes a named metal profile to a specified length

### Radius

- [`radiusFromLineDistance()`](./_core/2D.scad#function-radiusfromlinedistance) Func – Computes the radius of a circle from a chord length and the sagitta (distance to the circle's perimeter).

### Rectangle

- [`boundingRect()`](./_core/2D.scad#function-boundingrect) Func – Converts bounding box corners to a rectangle's 4 corner points

### Rendering

- [`ledStrip()`](./lighting.scad#module-ledstrip) Mod – Creates a cylindrical LED strip for interior lighting with customizable lighting properties.
- [`lightColor()`](./lighting.scad#module-lightcolor) Mod – Applies a color to children based on a specified color temperature.
- [`pendantLight()`](./lighting.scad#module-pendantlight) Mod – Creates a pendant light with a cord and light-emitting shade for interior lighting.
- [`rendering()`](./_core/constants.scad#function-rendering) Func – Returns the current rendering detail level.
- [`unMutable()`](./_core/utils.scad#functionmodule-unmutable) Func/Mod – Checks if rendering is in single-pass mode for immutable objects.
- [`valueByRendering()`](./_core/constants.scad#function-valuebyrendering) Func – Returns a value based on the current rendering level.

### Roofing

- [`gableRoof()`](./roof.scad#module-gableroof) Mod – Creates a gabled roof structure with adjustable pitch and dimensions.
- [`hippedRoof()`](./roof.scad#module-hippedroof) Mod – Creates a hipped roof structure with adjustable dimensions and pitch.

### Rooms

- [`slab()`](./masonry-structure.scad#module-slab) Mod – Creates a parametric slab with customizable dimensions

### Safety

- [`handrail()`](./stairs.scad#module-handrail) Mod – Creates a parametric handrail for staircases.

### Search

- [`findMeta()`](./_core/metadata.scad#function-findmeta) Func – Finds a metadata entry by field name.
- [`findMetaValue()`](./_core/metadata.scad#function-findmetavalue) Func – Retrieves the value of a metadata field.

### Shapes

- [`arc()`](./_core/2D.scad#module-arc) Mod – Creates a 2D arc with specified radius, thickness, and angle range.
- [`parallelogram()`](./_core/2D.scad#function-parallelogram) Func – Generates a 2D parallelogram path with optional skew and rounded corners.

### Shelf

- [`shelf()`](./furniture.scad#module-shelf) Mod – Creates a parametric furniture

### Size

- [`boundingSize()`](./_core/geometry.scad#function-boundingsize) Func – Computes the total bounding size of a given path in 3D space.

### Slab

- [`slab()`](./masonry-structure.scad#module-slab) Mod – Creates a parametric slab with customizable dimensions

### Specifications

- [`materialSpec()`](./_materials/multi_material.scad#function-materialspec) Func – Retrieves material properties for a specified material type and name.
- [`spotSpecs()`](./lighting.scad#function-spotspecs) Func – Retrieves specifications for a spotlight type.
- [`spotTypes()`](./lighting.scad#function-spottypes) Func – Returns a structure of predefined spotlight profiles.

### Spirals

- [`fibonacciSpiral()`](./_core/curves.scad#function-fibonaccispiral) Func – Generates a Fibonacci (golden) spiral path with optional bounds and centering.
- [`goldenRectangle()`](./_core/curves.scad#module-goldenrectangle) Mod – Creates a golden rectangle with an inscribed Fibonacci spiral.
- [`radius()`](./_core/2D.scad#function-radius) Func – Calculates radius of golden spiral at a given angle

### Stairs

- [`handrail()`](./stairs.scad#module-handrail) Mod – Creates a parametric handrail for staircases.
- [`spiralStairs()`](./stairs.scad#module-spiralstairs) Mod – Creates a parametric spiral staircase.
- [`stairs()`](./stairs.scad#module-stairs) Mod – Creates a parametric staircase with customizable dimensions.

### Stools

- [`stool()`](./furniture.scad#module-stool) Mod – Creates a customizable stool with a seat and four legs.

### String

- [`parseMetricUnit()`](./_core/metadata.scad#function-parsemetricunit) Func – Parses a string to extract metric and unit components.

### String Formatting

- [`add_thousands_separators()`](./_core/currency.scad#function-add_thousands_separators) Func – Adds thousands separators to an integer string.

### String Manipulation

- [`before()`](./_core/strings.scad#function-before) Func – Extracts the portion of a string before a specified index.
- [`between()`](./_core/strings.scad#function-between) Func – Extracts a substring between two indices.
- [`ends_with()`](./_core/strings.scad#function-ends_with) Func – Checks if a string ends with a specified substring.
- [`equals()`](./_core/strings.scad#function-equals) Func – Compares two strings for equality.
- [`index_of()`](./_core/strings.scad#function-index_of) Func – Finds the first occurrence of a pattern in a string.
- [`lower()`](./_core/strings.scad#function-lower) Func – Converts a string to lowercase.
- [`replace()`](./_core/strings.scad#function-replace) Func – Replaces all occurrences of a pattern in a string with a replacement string.
- [`split_by_decimal()`](./_core/currency.scad#function-split_by_decimal) Func – Splits a string into integer and decimal parts.
- [`starts_with()`](./_core/strings.scad#function-starts_with) Func – Checks if a string starts with a specified substring.
- [`substring()`](./_core/strings.scad#function-substring) Func – Extracts a portion of a string starting at a given index.
- [`upper()`](./_core/strings.scad#function-upper) Func – Converts a string to uppercase.

### Structural

- [`channelProfile()`](./_materials/metal.scad#function-channelprofile) Func – Generates a 2D path for a C-shaped channel profile.
- [`cornerProfile()`](./_materials/metal.scad#function-cornerprofile) Func – Generates a 2D path for an L-shaped corner (angle) profile with optional rounding.
- [`GRAVITY`](./_core/constants.scad#constant-gravity) Const – Standard gravitational acceleration in meters per second squared.
- [`hssProfile()`](./_materials/metal.scad#function-hssprofile) Func – Generates a 2D path for a hollow structural section (HSS) profile.
- [`iBeamProfile()`](./_materials/metal.scad#function-ibeamprofile) Func – Generates a 2D path for an I-beam profile.
- [`MASONRY`](./_core/constants.scad#constant-masonry) Const – Material type identifier for masonry.
- [`METAL`](./_core/constants.scad#constant-metal) Const – Material type identifier for metal.
- [`pillar()`](./structure.scad#module-pillar) Mod – Creates a parametric pillar with rectangular or circular cross-section and configurable material. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`pipeProfile()`](./_materials/metal.scad#function-pipeprofile) Func – Generates a 2D path for a circular pipe profile.
- [`railProfile()`](./_materials/metal.scad#function-railprofile) Func – Generates a 2D path for a rail profile (T-shaped with wider head).
- [`rectangularFrame`](./structure.scad#module-rectangularframe) Mod – Creates a rectangular frame of beams for structural applications <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`tBeamProfile()`](./_materials/metal.scad#function-tbeamprofile) Func – Generates a 2D path for a T-beam profile.
- [`WOOD`](./_core/constants.scad#constant-wood) Const – Material type identifier for wood.

### Structures

- [`hipsBeam()`](./roof.scad#module-hipsbeam) Mod – Places rafters along hip edges of a roof structure.
- [`rectPillar()`](./wood-structure.scad#module-rectpillar) Mod – Creates a rectangular pillar with customizable section and material. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`ridgeBeam()`](./roof.scad#module-ridgebeam) Mod – Places a rafter along the ridge line of a roof structure.
- [`roofFrame()`](./roof.scad#module-roofframe) Mod – Generates a roof frame with rafters along a 2D mask.
- [`vPanels()`](./wood-structure.scad#module-vpanels) Mod – Creates a grid of V-shaped panels between horizontal beams.

### Superstructure

- [`beam()`](./structure.scad#module-beam) Mod – Creates a parametric beam with configurable material (wood, metal, or concrete) and optional indexed text. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`obliquePillar()`](./wood-structure.scad#module-obliquepillar) Mod – Creates an oblique pillar with customizable sections and tilt. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`rectPillar()`](./wood-structure.scad#module-rectpillar) Mod – Creates a rectangular pillar with customizable section and material. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>

### Tables

- [`squareTable()`](./furniture.scad#module-squaretable) Mod – Creates a square table with customizable size and height based on the number of seats.

### Tagging

- [`unMutable()`](./_core/utils.scad#functionmodule-unmutable) Func/Mod – Checks if rendering is in single-pass mode for immutable objects.

### Tanks

- [`waterTank()`](./equipment.scad#module-watertank) Mod – Creates a cylindrical water tank with inspection tap and reinforcements. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>

### Text

- [`plank()`](./wood-structure.scad#module-plank) Mod – Creates a rounded cuboid plank with optional indexed text. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>

### Text Formatting

- [`formatInfo()`](./_core/metadata.scad#function-formatinfo) Func – Formats metadata lines for display.
- [`printData()`](./_core/metadata.scad#module-printdata) Mod – Prints a formatted data block.
- [`str_center_pad()`](./_core/strings.scad#function-str_center_pad) Func – Centers a string with padding.
- [`str_left_pad()`](./_core/strings.scad#function-str_left_pad) Func – Left-pads a string with a specified character to reach a given length.

### Text Processing

- [`before()`](./_core/strings.scad#function-before) Func – Extracts the portion of a string before a specified index.
- [`between()`](./_core/strings.scad#function-between) Func – Extracts a substring between two indices.
- [`lower()`](./_core/strings.scad#function-lower) Func – Converts a string to lowercase.
- [`replace()`](./_core/strings.scad#function-replace) Func – Replaces all occurrences of a pattern in a string with a replacement string.
- [`substring()`](./_core/strings.scad#function-substring) Func – Extracts a portion of a string starting at a given index.
- [`upper()`](./_core/strings.scad#function-upper) Func – Converts a string to uppercase.

### Transformation

- [`centerPath()`](./_core/geometry.scad#function-centerpath) Func – Centers a 2D or 3D path around the origin.

### Transformations

- [`alignWith`](./_core/utils.scad#module-alignwith) Mod – Aligns child geometry along a line segment between two 3D points.

### Trigonometry

- [`sine_formula()`](./_core/curves.scad#function-sine_formula) Func – Calculates the y-value for a specific sine curve formula.

### Unit Conversion

- [`mm2_to_m2()`](./_core/constants.scad#function-mm2_to_m2) Func – Converts an area from square millimeters to square meters.

### Units

- [`asMeters()`](./_core/constants.scad#function-asmeters) Func – Converts lengths from meters to millimeters.
- [`FEET`](./_core/constants.scad#constant-feet) Const – Defines the length of one foot in millimeters.
- [`meters()`](./_core/constants.scad#function-meters) Func – Converts lengths from meters to millimeters.
- [`MM2_TO_M2`](./_core/constants.scad#constant-mm2_to_m2) Const – Conversion factor from square millimeters to square meters.
- [`MM3_TO_M3`](./_core/constants.scad#constant-mm3_to_m3) Const – Conversion factor from cubic millimeters to cubic meters.
- [`mm3_to_m3()`](./_core/constants.scad#function-mm3_to_m3) Func – Converts volume from cubic millimeters to cubic meters.

### Utilities

- [`corners()`](./_core/constants.scad#function-corners) Func – Returns the four corner anchors of a specified face.
- [`dirAsName()`](./_core/utils.scad#function-dirasname) Func – Converts a direction vector or constant to its string name.
- [`evenOddSign()`](./_core/math.scad#function-evenoddsign) Func – Returns -1 for odd numbers and +1 for even numbers.
- [`fallback_if()`](./_core/strings.scad#function-fallback_if) Func – Returns a fallback value if the input matches an error condition.
- [`formatWeight()`](./_core/strings.scad#function-formatweight) Func – Formats a weight in kilograms or tons with appropriate units.
- [`hasSpaceParent()`](./space.scad#function-hasspaceparent) Func – Checks if the space module is a direct parent in the call stack.
- [`metaSpec()`](./_core/metadata.scad#function-metaspec) Func – Retrieves metadata specification for a given property.
- [`mm3_to_m3()`](./_core/constants.scad#function-mm3_to_m3) Func – Converts volume from cubic millimeters to cubic meters.
- [`resolveAnchor()`](./_materials/metal.scad#function-resolveanchor) Func – Converts named or numeric anchors to 2D/3D vectors.
- [`retrieveInfo()`](./_core/metadata.scad#function-retrieveinfo) Func – Gathers metadata with specifications.
- [`str_center_pad()`](./_core/strings.scad#function-str_center_pad) Func – Centers a string with padding.
- [`str_left_pad()`](./_core/strings.scad#function-str_left_pad) Func – Left-pads a string with a specified character to reach a given length.

### Validation

- [`clamp()`](./_core/math.scad#function-clamp) Func – Clamps a value to a specified range.
- [`is_between()`](./_core/assert.scad#function-is_between) Func – Checks if a value is within a specified range.
- [`is_dim_pair()`](./_core/assert.scad#function-is_dim_pair) Func – Checks if an array represents a valid pair of dimensions.
- [`is_greater_than()`](./_core/assert.scad#function-is_greater_than) Func – Checks if a value is greater than a threshold.
- [`is_less_than()`](./_core/assert.scad#function-is_less_than) Func – Checks if a value is less than a threshold.
- [`is_meters()`](./_core/assert.scad#function-is_meters) Func – Checks if a value is a positive number representing a plausible length in meters.
- [`is_num_positive()`](./_core/assert.scad#function-is_num_positive) Func – Checks if a value is a positive number.
- [`isLine()`](./_core/assert.scad#function-isline) Func – Checks if a list represents a valid 2D line segment.
- [`isPoint()`](./_core/assert.scad#function-ispoint) Func – Checks if a value is a valid 2D or 3D point.
- [`isValidMaterialFamilies()`](./_core/constants.scad#function-isvalidmaterialfamilies) Func – Validates if a material family is defined and supported.
- [`STRUCTURE_MATERIAL_FAMILIES`](./_core/constants.scad#constant-structure_material_families) Const – Defines the list of valid material families for staircase components.

### Vectors

- [`line()`](./_core/geometry.scad#function-line) Func – Creates a line segment from two points.
- [`lineLength()`](./_core/geometry.scad#function-linelength) Func – Computes the length of a line segment.
- [`midpoint()`](./_core/geometry.scad#function-midpoint) Func – Calculates the midpoint between two points.

### ViewManagement

- [`isView3D()`](./_core/constants.scad#function-isview3d) Func – Checks if the current view is a 3D view.
- [`isViewElevation()`](./_core/constants.scad#function-isviewelevation) Func – Checks if the current view is an elevation view.
- [`isViewPlan()`](./_core/constants.scad#function-isviewplan) Func – Checks if the current view is a plan view.

### Visualization

- [`graduatedWall()`](./space.scad#module-graduatedwall) Mod – Creates a wall with alternating colored segments.

### Volume

- [`MM3_TO_M3`](./_core/constants.scad#constant-mm3_to_m3) Const – Conversion factor from cubic millimeters to cubic meters.
- [`mm3_to_m3()`](./_core/constants.scad#function-mm3_to_m3) Func – Converts volume from cubic millimeters to cubic meters.

### Walls

- [`divider()`](./space.scad#module-divider) Mod – Creates a divider wall within a space.

### Waves

- [`dropletWave()`](./_core/curves.scad#function-dropletwave) Func – Calculates the height of a damped sinusoidal wave emanating from a point.
- [`sawtoothWave()`](./_core/curves.scad#function-sawtoothwave) Func – Generates a sawtooth wave path with specified parameters.

### Weight

- [`formatWeight()`](./_core/strings.scad#function-formatweight) Func – Formats a weight in kilograms or tons with appropriate units.

### Wood Properties

- [`woodSpecs()`](./_materials/wood.scad#function-woodspecs) Func – Retrieves wood specifications by name and property.

