# Alphabetical Index

An index of Functions, Modules, and Constants by name.

[A](#a)  [B](#b)  [C](#c)  [D](#d)  [E](#e)  [F](#f)  [G](#g)  [H](#h)  [I](#i)  [J](#j)  [L](#l)  [M](#m)  [O](#o)  [P](#p)  [R](#r)  [S](#s)  [T](#t)  [U](#u)  [V](#v)  [W](#w)  [X](#x)  [Y](#y)  [Z](#z)

## A

- [`add_thousands_separators()`](./_core/currency.scad#function-add_thousands_separators) Func – Adds thousands separators to an integer string.
- [`adjustValue()`](./_core/math.scad#function-adjustvalue) Func – Slightly adjusts a value away from zero using EPSILON.
- [`after()`](./_core/strings.scad#function-after) Func
- [`alignWith`](./_core/utils.scad#module-alignwith) Mod – Aligns child geometry along a line segment between two 3D points.
- [`anchorInfo()`](./_core/utils.scad#function-anchorinfo) Func – Retrieves a property or sub-property from $attach\_anchor.
- [`apply_color()`](./_core/colors.scad#module-apply_color) Mod – Applies the $color special variable to geometry if defined.
- [`arc()`](./_core/2D.scad#module-arc) Mod – Creates a 2D arc with specified radius, thickness, and angle range.
- [`ascii_code()`](./_core/strings.scad#function-ascii_code) Func
- [`asMeters()`](./_core/constants.scad#function-asmeters) Func – Converts lengths from meters to millimeters.
- [`attachWalls()`](./space.scad#module-attachwalls) Mod – Attaches geometry to walls of a space defined by the space module.

## B

- [`beam()`](./structure.scad#module-beam) Mod – Creates a parametric beam with configurable material (wood, metal, or concrete) and optional indexed text. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`bed()`](./furniture.scad#module-bed) Mod – Creates a parametric bed with adjustable size and features.
- [`before()`](./_core/strings.scad#function-before) Func – Extracts the portion of a string before a specified index.
- [`between()`](./_core/strings.scad#function-between) Func – Extracts a substring between two indices.
- [`bipolar()`](./_core/math.scad#function-bipolar) Func – Maps a boolean to a bipolar numeric value (true to 1, false to -1).
- [`booleanDiff()`](./_core/utils.scad#module-booleandiff) Mod – Performs a boolean difference with tagged geometry.
- [`boundingRect()`](./_core/2D.scad#function-boundingrect) Func – Converts bounding box corners to a rectangle's 4 corner points
- [`boundingSize()`](./_core/geometry.scad#function-boundingsize) Func – Computes the total bounding size of a given path in 3D space.

## C

- [`centerPath()`](./_core/geometry.scad#function-centerpath) Func – Centers a 2D or 3D path around the origin.
- [`channelProfile()`](./_materials/metal.scad#function-channelprofile) Func – Generates a 2D path for a C-shaped channel profile.
- [`circleArea()`](./_core/geometry.scad#function-circlearea) Func – Computes circle area using  radius or diameter
- [`cladding()`](./wood-structure.scad#module-cladding) Mod – Generates a cladding structure with battens and blades.
- [`clamp()`](./_core/math.scad#function-clamp) Func – Clamps a value to a specified range.
- [`CLEARANCE`](./_core/constants.scad#constant-clearance) Const
- [`clothoid()`](./_core/curves.scad#function-clothoid) Func – Generates a point on a clothoid (Euler spiral) curve.
- [`cornerProfile()`](./_materials/metal.scad#function-cornerprofile) Func – Generates a 2D path for an L-shaped corner (angle) profile with optional rounding.
- [`corners()`](./_core/constants.scad#function-corners) Func – Returns the four corner anchors of a specified face.
- [`CR`](./_core/strings.scad#constant-cr) Const
- [`curtain()`](./furniture.scad#module-curtain) Mod – Creates a 3D curtain with configurable draping and folds

## D

- [`deck()`](./wood-structure.scad#module-deck) Mod – Creates a deck with evenly spaced planks in a specified direction.
- [`decRound()`](./_core/math.scad#function-decround) Func – Rounds a number to a specified number of decimal places using a pre-adjustment step.
- [`desk()`](./furniture.scad#module-desk) Mod – Creates a desk
- [`diningChair()`](./furniture.scad#module-diningchair) Mod – Creates a customizable dining chair with specified seat dimensions, backrest, and height.
- [`dirAsName()`](./_core/utils.scad#function-dirasname) Func – Converts a direction vector or constant to its string name.
- [`divider()`](./space.scad#module-divider) Mod – Creates a divider wall within a space.
- [`dresser()`](./furniture.scad#module-dresser) Mod – Creates a dresser
- [`dropletWave()`](./_core/curves.scad#function-dropletwave) Func – Calculates the height of a damped sinusoidal wave emanating from a point.

## E

- [`ends_with()`](./_core/strings.scad#function-ends_with) Func – Checks if a string ends with a specified substring.
- [`EPSILON`](./_core/constants.scad#constant-epsilon) Const – A tiny value to compare floating point values.  `1e-9`
- [`equals()`](./_core/strings.scad#function-equals) Func – Compares two strings for equality.
- [`evenOddSign()`](./_core/math.scad#function-evenoddsign) Func – Returns -1 for odd numbers and +1 for even numbers.
- [`extrude()`](./_core/utils.scad#module-extrude) Mod – Extrudes a 2D path along a specified BOSL2 direction.
- [`extrudeMetalProfile()`](./metal-structure.scad#module-extrudemetalprofile) Mod – Extrudes a named metal profile to a specified length

## F

- [`fallback_if()`](./_core/strings.scad#function-fallback_if) Func – Returns a fallback value if the input matches an error condition.
- [`fibonacciSpiral()`](./_core/curves.scad#function-fibonaccispiral) Func – Generates a Fibonacci (golden) spiral path with optional bounds and centering.
- [`findMeta()`](./_core/metadata.scad#function-findmeta) Func – Finds a metadata entry by field name.
- [`findMetaValue()`](./_core/metadata.scad#function-findmetavalue) Func – Retrieves the value of a metadata field.
- [`footingCaisson()`](./masonry-structure.scad#module-footingcaisson) Mod – Creates a parametric caisson foundation.
- [`footingPad()`](./masonry-structure.scad#module-footingpad) Mod – Creates a parametric pad footing for columns.
- [`footingPileCap()`](./masonry-structure.scad#module-footingpilecap) Mod – Creates a parametric pile cap for connecting piles to columns.
- [`formatInfo()`](./_core/metadata.scad#function-formatinfo) Func – Formats metadata lines for display.
- [`formatWeight()`](./_core/strings.scad#function-formatweight) Func – Formats a weight in kilograms or tons with appropriate units.

## G

- [`gableRoof()`](./roof.scad#module-gableroof) Mod – Creates a gabled roof structure with adjustable pitch and dimensions.
- [`gableShape()`](./_core/3D.scad#module-gableshape) Mod – Creates a gable-shaped prism with adjustable pitch and thickness.
- [`generalizedClothoid()`](./_core/curves.scad#function-generalizedclothoid) Func – Generates a 2D path for a generalized clothoid curve.
- [`goldenRectangle()`](./_core/2D.scad#module-goldenrectangle) Mod – Creates a golden rectangle with an inscribed Fibonacci spiral.
- [`graduatedWall()`](./space.scad#module-graduatedwall) Mod – Creates a wall with alternating colored segments.
- [`GRAVITY`](./_core/constants.scad#constant-gravity) Const

## H

- [`handrail()`](./stairs.scad#module-handrail) Mod – Creates a parametric handrail for staircases.
- [`hasSpaceParent()`](./space.scad#function-hasspaceparent) Func – Checks if the space module is a direct parent in the call stack.
- [`hippedRoof()`](./roof.scad#module-hippedroof) Mod – Creates a hipped roof structure with adjustable dimensions and pitch.
- [`hipsBeam()`](./roof.scad#module-hipsbeam) Mod – Places rafters along hip edges of a roof structure.
- [`HORIZONTAL`](./_core/constants.scad#constant-horizontal) Const
- [`hssProfile()`](./_materials/metal.scad#function-hssprofile) Func – Generates a 2D path for a hollow structural section (HSS) profile.

## I

- [`iBeamProfile()`](./_materials/metal.scad#function-ibeamprofile) Func – Generates a 2D path for an I-beam profile.
- [`INCH`](./_core/constants.scad#constant-inch) Const – A constant containing the  number of millimeters in an inch. `25.4`
- [`index_of()`](./_core/strings.scad#function-index_of) Func – Finds the first occurrence of a pattern in a string.
- [`info()`](./_core/metadata.scad#module-info) Mod – Displays formatted metadata information.
- [`is_between()`](./_core/assert.scad#function-is_between) Func – Checks if a value is within a specified range.
- [`is_dim_pair()`](./_core/assert.scad#function-is_dim_pair) Func – Checks if an array represents a valid pair of dimensions.
- [`is_greater_than()`](./_core/assert.scad#function-is_greater_than) Func – Checks if a value is greater than a threshold.
- [`is_less_than()`](./_core/assert.scad#function-is_less_than) Func – Checks if a value is less than a threshold.
- [`is_meters()`](./_core/assert.scad#function-is_meters) Func – Checks if a value is a positive number representing a plausible length in meters.
- [`is_num_positive()`](./_core/assert.scad#function-is_num_positive) Func – Checks if a value is a positive number.
- [`isLine()`](./_core/assert.scad#function-isline) Func – Checks if a list represents a valid 2D line segment.
- [`isLineIntersectsPolygon()`](./_core/geometry.scad#function-islineintersectspolygon) Func – Checks if a 2D line segment intersects a polygon.
- [`isPoint()`](./_core/assert.scad#function-ispoint) Func – Checks if a value is a valid 2D or 3D point.
- [`isSheetOrientedBest()`](./_core/2D.scad#function-issheetorientedbest) Func – Determines if the sheet orientation minimizes waste.

## J

- [`join()`](./_core/strings.scad#function-join) Func
- [`joist()`](./wood-structure.scad#module-joist) Mod – Creates a floor joist system with rim boards in a specified direction.

## L

- [`line()`](./_core/geometry.scad#function-line) Func – Creates a line segment from two points.
- [`lineIntersection()`](./_core/geometry.scad#function-lineintersection) Func – Computes the intersection point of two 2D line segments.
- [`lineLength()`](./_core/geometry.scad#function-linelength) Func – Computes the length of a line segment.
- [`linePolygonIntersection()`](./_core/geometry.scad#function-linepolygonintersection) Func – Finds all intersection points between a 2D line segment and a polygon.
- [`lower()`](./_core/strings.scad#function-lower) Func – Converts a string to lowercase.

## M

- [`masonrySpecs()`](./_materials/masonry.scad#function-masonryspecs) Func – Retrieves masonry specifications by name and property.
- [`matColor()`](./_core/colors.scad#function-matcolor) Func – Returns the color corresponding to a given material.
- [`matColorSpec()`](./_core/colors.scad#function-matcolorspec) Func – Returns the color specification for a given material.
- [`material()`](./_core/colors.scad#module-material) Mod – Applies the corresponding color to a given material.
- [`MATERIAL_APPLICATION`](./_materials/_common.scad#constant-material_application) Const
- [`MATERIAL_COMPRESSIVE_STRENGTH`](./_materials/_common.scad#constant-material_compressive_strength) Const
- [`MATERIAL_DENSITY`](./_materials/_common.scad#constant-material_density) Const
- [`MATERIAL_DESCRIPTION`](./_materials/_common.scad#constant-material_description) Const
- [`MATERIAL_ELASTICITY`](./_materials/_common.scad#constant-material_elasticity) Const
- [`MATERIAL_STRENGTH_CLASS`](./_materials/_common.scad#constant-material_strength_class) Const
- [`materialSpec()`](./_materials/multi_material.scad#function-materialspec) Func – Retrieves material properties for a specified material type and name.
- [`materialSpecs()`](./_core/metadata.scad#function-materialspecs) Func – Defines a material specification with properties like price and quantity.
- [`metalSpecs()`](./_materials/metal.scad#function-metalspecs) Func – Retrieves metal specifications by name and property.
- [`metaSpec()`](./_core/metadata.scad#function-metaspec) Func – Retrieves metadata specification for a given property.
- [`meters()`](./_core/constants.scad#function-meters) Func – Converts lengths from meters to millimeters.
- [`midpoint()`](./_core/geometry.scad#function-midpoint) Func – Calculates the midpoint between two points.
- [`miterCut()`](./_core/utils.scad#module-mitercut) Mod – Creates a miter cut for profiles,tubes or any geometry using BOSL2 attach
- [`mm2_to_m2()`](./_core/constants.scad#function-mm2_to_m2) Func – Converts an area from square millimeters to square meters.
- [`mm3_to_m3()`](./_core/constants.scad#function-mm3_to_m3) Func – Converts volume from cubic millimeters to cubic meters.

## O

- [`obliquePillar()`](./wood-structure.scad#module-obliquepillar) Mod – Creates an oblique pillar with customizable sections and tilt. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`OFFSET`](./_core/constants.scad#constant-offset) Const

## P

- [`parallelepiped()`](./_core/3D.scad#module-parallelepiped) Mod – Extrudes a parallelogram into a 3D parallelepiped with specified depth.
- [`parallelogram()`](./_core/2D.scad#function-parallelogram) Func – Generates a 2D parallelogram path with optional skew and rounded corners.
- [`parseMetricUnit()`](./_core/metadata.scad#function-parsemetricunit) Func – Parses a string to extract metric and unit components.
- [`perimeter()`](./_core/2D.scad#function-perimeter) Func – Calculates the perimeter of a 2D rectangle.
- [`phi()`](./_core/2D.scad#function-phi) Func – Returns the golden ratio (φ or phi)
- [`pieSlice()`](./_core/3D.scad#module-pieslice) Mod – Creates a 3D pie slice (cylindrical sector) with specified dimensions
- [`pile()`](./masonry-structure.scad#module-pile) Mod – Creates a parametric pile (driven or bored).
- [`pillar()`](./structure.scad#module-pillar) Mod – Creates a parametric pillar with rectangular or circular cross-section and configurable material. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`pipeProfile()`](./_materials/metal.scad#function-pipeprofile) Func – Generates a 2D path for a circular pipe profile.
- [`placeFurniture()`](./furniture.scad#functionmodule-placefurniture) Func/Mod – Positions furniture at specified anchor points within a space
- [`placeOpening()`](./space.scad#module-placeopening) Mod – Places openings (e.g., doors, windows) on space walls.
- [`plank()`](./wood-structure.scad#module-plank) Mod – Creates a rounded cuboid plank with optional indexed text. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`printData()`](./_core/metadata.scad#module-printdata) Mod – Prints a formatted data block.

## R

- [`radius()`](./_core/2D.scad#function-radius) Func – Calculates radius of golden spiral at a given angle
- [`radiusFromChord()`](./_core/2D.scad#function-radiusfromchord) Func – Calculates the radius of a circle from a chord length and y-coordinate.
- [`radiusFromLineDistance()`](./_core/2D.scad#function-radiusfromlinedistance) Func – Computes the radius of a circle from a chord length and the sagitta (distance to the circle's perimeter).
- [`rafter()`](./roof.scad#module-rafter) Mod – Creates a 3D rafter with optional pitched ends.
- [`railProfile()`](./_materials/metal.scad#function-railprofile) Func – Generates a 2D path for a rail profile (T-shaped with wider head).
- [`rectangularFrame`](./_core/distribute.scad#module-rectangularframe) Mod – Creates a rectangular frame of beams for structural applications <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`rectPillar()`](./wood-structure.scad#module-rectpillar) Mod – Creates a rectangular pillar with customizable section and material. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`RENDER_DETAILED`](./_core/constants.scad#constant-render_detailed) Const
- [`RENDER_SIMPLIFIED`](./_core/constants.scad#constant-render_simplified) Const
- [`RENDER_STANDARD`](./_core/constants.scad#constant-render_standard) Const
- [`rendering()`](./_core/constants.scad#function-rendering) Func – Returns the current rendering detail level.
- [`replace()`](./_core/strings.scad#function-replace) Func – Replaces all occurrences of a pattern in a string with a replacement string.
- [`resolveAnchor()`](./_materials/metal.scad#function-resolveanchor) Func – Converts named or numeric anchors to 2D/3D vectors.
- [`retrieveInfo()`](./_core/metadata.scad#function-retrieveinfo) Func – Gathers metadata with specifications.
- [`ridgeBeam()`](./roof.scad#module-ridgebeam) Mod – Places a rafter along the ridge line of a roof structure.
- [`roofCut()`](./roof.scad#module-roofcut) Mod – Creates a slanted roof cutout with configurable rotation and dimensions.
- [`roofFrame()`](./roof.scad#module-roofframe) Mod – Generates a roof frame with rafters along a 2D mask.
- [`roomBound()`](./space.scad#function-roombound) Func – Calculates the bounding box of a room including wall thickness.

## S

- [`sawtoothWave()`](./_core/curves.scad#function-sawtoothwave) Func – Generates a sawtooth wave path with specified parameters.
- [`search_index()`](./_core/strings.scad#function-search_index) Func
- [`segmentsCrossing`](./_core/distribute.scad#function-segmentscrossing) Func – Generates line segments intersecting a 2D polygon at regular intervals.
- [`sheet_count()`](./_core/2D.scad#function-sheet_count) Func – Calculates the number of sheets needed to cover an area.
- [`sheetWasteAreaByAxis()`](./_core/2D.scad#function-sheetwasteareabyaxis) Func – Calculates the effective edge waste when covering an area with sheets.
- [`shelf()`](./furniture.scad#module-shelf) Mod – Creates a parametric furniture
- [`SIDES`](./_core/constants.scad#constant-sides) Const
- [`sine_formula()`](./_core/curves.scad#function-sine_formula) Func – Calculates the y-value for a specific sine curve formula.
- [`sineWave()`](./_core/curves.scad#function-sinewave) Func – Generates a 2D path for a sinusoidal wave.
- [`slab()`](./masonry-structure.scad#module-slab) Mod – Creates a parametric slab with customizable dimensions
- [`space()`](./space.scad#module-space) Mod – Creates a 3D architectural space with walls and optional metadata. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`spaceWrapper()`](./space.scad#module-spacewrapper) Mod – Wraps a space with attachment capabilities.
- [`spiralStairs()`](./stairs.scad#module-spiralstairs) Mod – Creates a parametric spiral staircase.
- [`split_by_decimal()`](./_core/currency.scad#function-split_by_decimal) Func – Splits a string into integer and decimal parts.
- [`squareTable()`](./furniture.scad#module-squaretable) Mod – Creates a square table with customizable size and height based on the number of seats.
- [`stack()`](./_core/utils.scad#module-stack) Mod – Stacks a child geometry on top of a parent, centered in x-y.
- [`stairs()`](./stairs.scad#module-stairs) Mod – Creates a parametric staircase with customizable dimensions.
- [`starts_with()`](./_core/strings.scad#function-starts_with) Func – Checks if a string starts with a specified substring.
- [`stool()`](./furniture.scad#module-stool) Mod – Creates a customizable stool with a seat and four legs.
- [`str_center_pad()`](./_core/strings.scad#function-str_center_pad) Func – Centers a string with padding.
- [`str_left_pad()`](./_core/strings.scad#function-str_left_pad) Func – Left-pads a string with a specified character to reach a given length.
- [`studWallFrame()`](./wood-structure.scad#module-studwallframe) Mod – Generates a wood-framed wall with vertical studs.
- [`substring()`](./_core/strings.scad#function-substring) Func – Extracts a portion of a string starting at a given index.

## T

- [`tBeamProfile()`](./_materials/metal.scad#function-tbeamprofile) Func – Generates a 2D path for a T-beam profile.
- [`television()`](./electronic.scad#module-television) Mod – Creates a parametric television with customizable size and height.
- [`trace2Bezier()`](./_core/3D.scad#function-trace2bezier) Func – Converts a trace path into a Bezier curve of points.
- [`trace2BezierPath()`](./_core/3D.scad#function-trace2bezierpath) Func – Converts a trace path into a Bezier path specification.
- [`tracePoint()`](./_core/3D.scad#function-tracepoint) Func – Defines a point on a trace path with Bezier control information.
- [`trunkPlatform()`](./wood-structure.scad#module-trunkplatform) Mod – Creates a foundational platform supported by vertical and horizontal logs.

## U

- [`unMutable()`](./_core/utils.scad#functionmodule-unmutable) Func/Mod – Checks if rendering is in single-pass mode for immutable objects.
- [`upper()`](./_core/strings.scad#function-upper) Func – Converts a string to uppercase.

## V

- [`valueByRendering()`](./_core/constants.scad#function-valuebyrendering) Func – Returns a value based on the current rendering level.
- [`VERTICAL`](./_core/constants.scad#constant-vertical) Const
- [`vesicaPiscis()`](./_core/2D.scad#module-vesicapiscis) Mod – Creates a 2D Vesica Piscis shape.
- [`VIEW_3D`](./_core/constants.scad#constant-view_3d) Const
- [`VIEW_ELEVATION`](./_core/constants.scad#constant-view_elevation) Const
- [`VIEW_PLAN`](./_core/constants.scad#constant-view_plan) Const
- [`vPanels()`](./wood-structure.scad#module-vpanels) Mod – Creates a grid of V-shaped panels between horizontal beams.

## W

- [`WALL_DEFAULT`](./space.scad#constant-wall_default) Const
- [`wallAnchor()`](./space.scad#function-wallanchor) Func – Generates a wall anchor name.
- [`wallFooting()`](./masonry-structure.scad#module-wallfooting) Mod – Creates a parametric strip footing for walls.
- [`wallGeometry()`](./space.scad#function-wallgeometry) Func – Generates 2D points for a wall's surface in a space.
- [`waterTank()`](./equipment.scad#module-watertank) Mod – Creates a cylindrical water tank with inspection tap and reinforcements. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`woodSheathing()`](./wood-structure.scad#module-woodsheathing) Mod – Creates a wall sheathing with oriented panels and optional metadata. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can be attached.">[<abbr>Attachable</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>
- [`woodSpecs()`](./_materials/wood.scad#function-woodspecs) Func – Retrieves wood specifications by name and property.

## X

- [`X`](./_core/constants.scad#constant-x) Const
- [`xLine()`](./_core/geometry.scad#function-xline) Func – Generates a 2D path for a horizontal line segment.

## Y

- [`Y`](./_core/constants.scad#constant-y) Const
- [`yLine()`](./_core/geometry.scad#function-yline) Func – Generates a 2D path for a vertical line segment.
- [`yMirrorPath()`](./_core/2D.scad#function-ymirrorpath) Func – Mirrors a 2D path across the Y-axis.

## Z

- [`Z`](./_core/constants.scad#constant-z) Const

