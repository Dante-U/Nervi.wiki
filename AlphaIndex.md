# Alphabetical Index

An index of Functions, Modules, and Constants by name.

[A](#a)  [B](#b)  [C](#c)  [D](#d)  [E](#e)  [F](#f)  [G](#g)  [H](#h)  [I](#i)  [J](#j)  [L](#l)  [M](#m)  [O](#o)  [P](#p)  [R](#r)  [S](#s)  [T](#t)  [U](#u)  [V](#v)  [W](#w)  [X](#x)  [Y](#y)  [Z](#z)

## A

- [`add_thousands_separators()`](./_core/currency.scad#function-add_thousands_separators) Func – Adds thousands separators to an integer string.
- [`adjustValue()`](./_core/math.scad#function-adjustvalue) Func – Slightly adjusts a value away from zero using EPSILON.
- [`after()`](./_core/strings.scad#function-after) Func
- [`anchorInfo()`](./_core/utils.scad#function-anchorinfo) Func – Retrieves a property or sub-property from $attach\_anchor.
- [`ascii_code()`](./_core/strings.scad#function-ascii_code) Func
- [`attachWalls()`](./space.scad#module-attachwalls) Mod – Attaches geometry to walls of a space defined by the space module.

## B

- [`bed()`](./furniture.scad#module-bed) Mod – Creates a parametric bed with adjustable size and features.
- [`before()`](./_core/strings.scad#function-before) Func – Extracts the portion of a string before a specified index.
- [`between()`](./_core/strings.scad#function-between) Func – Extracts a substring between two indices.
- [`bipolar()`](./_core/math.scad#function-bipolar) Func – Maps a boolean to a bipolar numeric value (true to 1, false to -1).
- [`booleanDiff()`](./_core/utils.scad#module-booleandiff) Mod – Performs a boolean difference with tagged geometry.
- [`boundingSize()`](./_core/geometry.scad#function-boundingsize) Func – Computes the total bounding size of a given path in 3D space.

## C

- [`centerPath()`](./_core/geometry.scad#function-centerpath) Func – Centers a 2D or 3D path around the origin.
- [`circleArea()`](./_core/geometry.scad#function-circlearea) Func – Computes circle area using  radius or diameter
- [`cladding()`](./wood-structure.scad#module-cladding) Mod – Generates a cladding structure with battens and blades.
- [`CLEARANCE`](./_core/constants.scad#constant-clearance) Const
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

## E

- [`ends_with()`](./_core/strings.scad#function-ends_with) Func – Checks if a string ends with a specified substring.
- [`EPSILON`](./_core/constants.scad#constant-epsilon) Const – A tiny value to compare floating point values.  `1e-9`
- [`equals()`](./_core/strings.scad#function-equals) Func – Compares two strings for equality.
- [`evenOddSign()`](./_core/math.scad#function-evenoddsign) Func – Returns -1 for odd numbers and +1 for even numbers.

## F

- [`fallback_if()`](./_core/strings.scad#function-fallback_if) Func – Returns a fallback value if the input matches an error condition.
- [`findMeta()`](./_core/metadata.scad#function-findmeta) Func – Finds a metadata entry by field name.
- [`findMetaValue()`](./_core/metadata.scad#function-findmetavalue) Func – Retrieves the value of a metadata field.
- [`formatInfo()`](./_core/metadata.scad#function-formatinfo) Func – Formats metadata lines for display.
- [`formatWeight()`](./_core/strings.scad#function-formatweight) Func – Formats a weight in kilograms or tons with appropriate units.

## G

- [`graduatedWall()`](./space.scad#module-graduatedwall) Mod – Creates a wall with alternating colored segments.

## H

- [`hasSpaceParent()`](./space.scad#function-hasspaceparent) Func – Checks if the space module is a direct parent in the call stack.

## I

- [`INCH`](./_core/constants.scad#constant-inch) Const – A constant containing the  number of millimeters in an inch. `25.4`
- [`index_of()`](./_core/strings.scad#function-index_of) Func – Finds the first occurrence of a pattern in a string.
- [`info()`](./_core/metadata.scad#module-info) Mod – Displays formatted metadata information.

## J

- [`join()`](./_core/strings.scad#function-join) Func
- [`joist()`](./wood-structure.scad#module-joist) Mod – Creates a floor joist system with rim boards in a specified direction.

## L

- [`lower()`](./_core/strings.scad#function-lower) Func – Converts a string to lowercase.

## M

- [`masonrySpecs()`](./_materials/masonry.scad#function-masonryspecs) Func – Retrieves masonry specifications by name and property.
- [`matColor()`](./_core/colors.scad#function-matcolor) Func – Returns the color corresponding to a given material.
- [`matColorSpec()`](./_core/colors.scad#function-matcolorspec) Func – Returns the color corresponding to a given material with the transparency.
- [`material()`](./_core/colors.scad#module-material) Mod – Applies the corresponding color to a given material.
- [`MATERIAL_APPLICATION`](./_materials/_common.scad#constant-material_application) Const
- [`MATERIAL_COMPRESSIVE_STRENGTH`](./_materials/_common.scad#constant-material_compressive_strength) Const
- [`MATERIAL_DENSITY`](./_materials/_common.scad#constant-material_density) Const
- [`MATERIAL_DESCRIPTION`](./_materials/_common.scad#constant-material_description) Const
- [`MATERIAL_ELASTICITY`](./_materials/_common.scad#constant-material_elasticity) Const
- [`MATERIAL_STRENGTH_CLASS`](./_materials/_common.scad#constant-material_strength_class) Const
- [`materialSpecs()`](./_core/metadata.scad#function-materialspecs) Func – Defines a material specification with properties like price and quantity.
- [`metaSpec()`](./_core/metadata.scad#function-metaspec) Func – Retrieves metadata specification for a given property.
- [`meters()`](./_core/constants.scad#function-meters) Func – Converts lengths from meters to millimeters.
- [`millimeters()`](./_core/constants.scad#function-millimeters) Func – Converts lengths from meters to millimeters.
- [`mm3_to_m3()`](./_core/constants.scad#function-mm3_to_m3) Func – Converts volume from cubic millimeters to cubic meters.

## O

- [`OFFSET`](./_core/constants.scad#constant-offset) Const

## P

- [`placeFurniture()`](./furniture.scad#functionmodule-placefurniture) Func/Mod – Positions furniture at specified anchor points within a space
- [`placeOpening()`](./space.scad#module-placeopening) Mod – Places openings (e.g., doors, windows) on space walls.
- [`printData()`](./_core/metadata.scad#module-printdata) Mod – Prints a formatted data block.

## R

- [`RENDER_DETAILED`](./_core/constants.scad#constant-render_detailed) Const
- [`RENDER_SIMPLIFIED`](./_core/constants.scad#constant-render_simplified) Const
- [`RENDER_STANDARD`](./_core/constants.scad#constant-render_standard) Const
- [`rendering()`](./_core/constants.scad#function-rendering) Func – Returns the current rendering detail level.
- [`replace()`](./_core/strings.scad#function-replace) Func – Replaces all occurrences of a pattern in a string with a replacement string.
- [`retrieveInfo()`](./_core/metadata.scad#function-retrieveinfo) Func – Gathers metadata with specifications.
- [`roomBound()`](./space.scad#function-roombound) Func – Calculates the bounding box of a room including wall thickness.

## S

- [`search_index()`](./_core/strings.scad#function-search_index) Func
- [`shelf()`](./furniture.scad#module-shelf) Mod – Creates a parametric furniture
- [`SIDES`](./_core/constants.scad#constant-sides) Const
- [`slab()`](./space.scad#module-slab) Mod – Creates a parametric slab with customizable dimensions
- [`space()`](./space.scad#module-space) Mod – Creates a 3D architectural space with walls and optional metadata.
- [`spaceWrapper()`](./space.scad#module-spacewrapper) Mod – Wraps a space with attachment capabilities.
- [`split_by_decimal()`](./_core/currency.scad#function-split_by_decimal) Func – Splits a string into integer and decimal parts.
- [`squareTable()`](./furniture.scad#module-squaretable) Mod – Creates a square table with customizable size and height based on the number of seats.
- [`stack()`](./_core/utils.scad#module-stack) Mod – Stacks a child geometry on top of a parent, centered in x-y.
- [`starts_with()`](./_core/strings.scad#function-starts_with) Func – Checks if a string starts with a specified substring.
- [`stool()`](./furniture.scad#module-stool) Mod – Creates a customizable stool with a seat and four legs.
- [`str_center_pad()`](./_core/strings.scad#function-str_center_pad) Func – Centers a string with padding.
- [`str_left_pad()`](./_core/strings.scad#function-str_left_pad) Func – Left-pads a string with a specified character to reach a given length.
- [`studWallFrame()`](./wood-structure.scad#module-studwallframe) Mod – Generates a wood-framed wall with vertical studs.
- [`substring()`](./_core/strings.scad#function-substring) Func – Extracts a portion of a string starting at a given index.

## T

- [`television()`](./electronic.scad#module-television) Mod – Creates a parametric television with customizable size and height.
- [`trunkPlatform()`](./wood-structure.scad#module-trunkplatform) Mod – Creates a foundational platform supported by vertical and horizontal logs.

## U

- [`unMutable()`](./_core/utils.scad#functionmodule-unmutable) Func/Mod – Checks if rendering is in single-pass mode for immutable objects.
- [`upper()`](./_core/strings.scad#function-upper) Func – Converts a string to uppercase.

## V

- [`VIEW_3D`](./_core/constants.scad#constant-view_3d) Const
- [`VIEW_ELEVATION`](./_core/constants.scad#constant-view_elevation) Const
- [`VIEW_PLAN`](./_core/constants.scad#constant-view_plan) Const
- [`vPanels()`](./wood-structure.scad#module-vpanels) Mod – Creates a grid of V-shaped panels between horizontal beams.

## W

- [`WALL_DEFAULT`](./space.scad#constant-wall_default) Const
- [`wallAnchor()`](./space.scad#function-wallanchor) Func – Generates a wall anchor name.
- [`wallGeometry()`](./space.scad#function-wallgeometry) Func – Generates 2D points for a wall's surface in a space.
- [`woodSpecs()`](./_materials/wood.scad#function-woodspecs) Func – Retrieves wood specifications by name and property.

## X

- [`X`](./_core/constants.scad#constant-x) Const

## Y

- [`Y`](./_core/constants.scad#constant-y) Const

## Z

- [`Z`](./_core/constants.scad#constant-z) Const

