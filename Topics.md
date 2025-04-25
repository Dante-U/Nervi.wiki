# Topic Index

An index of topics, with related functions, modules, and constants.

**A**: [Alignment](#alignment), [Architectural Modeling](#architectural-modeling), [Architecture](#architecture), [Attachment](#attachment)

**B**: [Bed](#bed), [Boolean](#boolean), [Boolean Operations](#boolean-operations), [Bounding Box](#bounding-box)

**C**: [Chairs](#chairs), [Cladding](#cladding), [Colors](#colors), [Comparison](#comparison), [Constants](#constants), [Construction](#construction), [Control Flow](#control-flow), [Cost Estimation](#cost-estimation)

**D**: [Data Structures](#data-structures), [Decoration](#decoration), [Directions](#directions), [Display](#display), [Dresser](#dresser)

**E**: [Electronics](#electronics)

**F**: [Fabric](#fabric), [Floating Point](#floating-point), [Flooring](#flooring), [Formatting](#formatting), [Foundations](#foundations), [Framing](#framing), [Functions](#functions), [Furniture](#furniture)

**G**: [Geometry](#geometry), [Ground](#ground)

**H**: [Helpers](#helpers)

**I**: [IFC](#ifc), [Interior](#interior), [Interior Design](#interior-design), [Interior Systems](#interior-systems)

**M**: [Masonry Properties](#masonry-properties), [Materials](#materials), [Math](#math), [Mathematics](#mathematics), [Metadata](#metadata), [Modular Design](#modular-design)

**N**: [Number Display](#number-display), [Number Parsing](#number-parsing), [Number Theory](#number-theory)

**O**: [Office](#office), [Openings](#openings)

**P**: [Path Manipulation](#path-manipulation), [Pattern Matching](#pattern-matching), [Patterns](#patterns), [Positioning](#positioning)

**R**: [Rendering](#rendering), [Rooms](#rooms)

**S**: [Search](#search), [Shelf](#shelf), [Size](#size), [Slab](#slab), [Stools](#stools), [String Formatting](#string-formatting), [String Manipulation](#string-manipulation), [Structures](#structures)

**T**: [Tables](#tables), [Tagging](#tagging), [Text Formatting](#text-formatting), [Text Processing](#text-processing), [Transformation](#transformation)

**U**: [Units](#units), [Utilities](#utilities)

**V**: [Visualization](#visualization), [Volume](#volume)

**W**: [Walls](#walls), [Weight](#weight), [Wood Properties](#wood-properties)

### Alignment

- [`stack()`](./_core/utils.scad#module-stack) Mod – Stacks a child geometry on top of a parent, centered in x-y.

### Architectural Modeling

- [`materialSpecs()`](./_core/metadata.scad#function-materialspecs) Func – Defines a material specification with properties like price and quantity.

### Architecture

- [`attachWalls()`](./space.scad#module-attachwalls) Mod – Attaches geometry to walls of a space defined by the space module.
- [`divider()`](./space.scad#module-divider) Mod – Creates a divider wall within a space.
- [`graduatedWall()`](./space.scad#module-graduatedwall) Mod – Creates a wall with alternating colored segments.
- [`hasSpaceParent()`](./space.scad#function-hasspaceparent) Func – Checks if the space module is a direct parent in the call stack.
- [`placeFurniture()`](./furniture.scad#functionmodule-placefurniture) Func/Mod – Positions furniture at specified anchor points within a space
- [`placeOpening()`](./space.scad#module-placeopening) Mod – Places openings (e.g., doors, windows) on space walls.
- [`roomBound()`](./space.scad#function-roombound) Func – Calculates the bounding box of a room including wall thickness.
- [`slab()`](./space.scad#module-slab) Mod – Creates a parametric slab with customizable dimensions
- [`space()`](./space.scad#module-space) Mod – Creates a 3D architectural space with walls and optional metadata.
- [`spaceWrapper()`](./space.scad#module-spacewrapper) Mod – Wraps a space with attachment capabilities.
- [`stack()`](./_core/utils.scad#module-stack) Mod – Stacks a child geometry on top of a parent, centered in x-y.
- [`trunkPlatform()`](./wood-structure.scad#module-trunkplatform) Mod – Creates a foundational platform supported by vertical and horizontal logs.
- [`wallGeometry()`](./space.scad#function-wallgeometry) Func – Generates 2D points for a wall's surface in a space.

### Attachment

- [`attachWalls()`](./space.scad#module-attachwalls) Mod – Attaches geometry to walls of a space defined by the space module.
- [`spaceWrapper()`](./space.scad#module-spacewrapper) Mod – Wraps a space with attachment capabilities.

### Bed

- [`bed()`](./furniture.scad#module-bed) Mod – Creates a parametric bed with adjustable size and features.

### Boolean

- [`bipolar()`](./_core/math.scad#function-bipolar) Func – Maps a boolean to a bipolar numeric value (true to 1, false to -1).

### Boolean Operations

- [`booleanDiff()`](./_core/utils.scad#module-booleandiff) Mod – Performs a boolean difference with tagged geometry.

### Bounding Box

- [`boundingSize()`](./_core/geometry.scad#function-boundingsize) Func – Computes the total bounding size of a given path in 3D space.

### Chairs

- [`diningChair()`](./furniture.scad#module-diningchair) Mod – Creates a customizable dining chair with specified seat dimensions, backrest, and height.

### Cladding

- [`cladding()`](./wood-structure.scad#module-cladding) Mod – Generates a cladding structure with battens and blades.

### Colors

- [`matColor()`](./_core/colors.scad#function-matcolor) Func – Returns the color corresponding to a given material.
- [`matColorSpec()`](./_core/colors.scad#function-matcolorspec) Func – Returns the color corresponding to a given material with the transparency.

### Comparison

- [`equals()`](./_core/strings.scad#function-equals) Func – Compares two strings for equality.

### Constants

- [`EPSILON`](./_core/constants.scad#constant-epsilon) Const – A tiny value to compare floating point values.  `1e-9`
- [`INCH`](./_core/constants.scad#constant-inch) Const – A constant containing the  number of millimeters in an inch. `25.4`
- [`RENDER_DETAILED`](./_core/constants.scad#constant-render_detailed) Const
- [`RENDER_SIMPLIFIED`](./_core/constants.scad#constant-render_simplified) Const
- [`RENDER_STANDARD`](./_core/constants.scad#constant-render_standard) Const
- [`VIEW_3D`](./_core/constants.scad#constant-view_3d) Const
- [`VIEW_ELEVATION`](./_core/constants.scad#constant-view_elevation) Const
- [`VIEW_PLAN`](./_core/constants.scad#constant-view_plan) Const

### Construction

- [`cladding()`](./wood-structure.scad#module-cladding) Mod – Generates a cladding structure with battens and blades.
- [`deck()`](./wood-structure.scad#module-deck) Mod – Creates a deck with evenly spaced planks in a specified direction.
- [`joist()`](./wood-structure.scad#module-joist) Mod – Creates a floor joist system with rim boards in a specified direction.
- [`masonrySpecs()`](./_materials/masonry.scad#function-masonryspecs) Func – Retrieves masonry specifications by name and property.
- [`studWallFrame()`](./wood-structure.scad#module-studwallframe) Mod – Generates a wood-framed wall with vertical studs.
- [`woodSpecs()`](./_materials/wood.scad#function-woodspecs) Func – Retrieves wood specifications by name and property.

### Control Flow

- [`fallback_if()`](./_core/strings.scad#function-fallback_if) Func – Returns a fallback value if the input matches an error condition.

### Cost Estimation

- [`materialSpecs()`](./_core/metadata.scad#function-materialspecs) Func – Defines a material specification with properties like price and quantity.

### Data Structures

- [`anchorInfo()`](./_core/utils.scad#function-anchorinfo) Func – Retrieves a property or sub-property from $attach\_anchor.

### Decoration

- [`curtain()`](./furniture.scad#module-curtain) Mod – Creates a 3D curtain with configurable draping and folds

### Directions

- [`dirAsName()`](./_core/utils.scad#function-dirasname) Func – Converts a direction vector or constant to its string name.

### Display

- [`info()`](./_core/metadata.scad#module-info) Mod – Displays formatted metadata information.
- [`printData()`](./_core/metadata.scad#module-printdata) Mod – Prints a formatted data block.

### Dresser

- [`dresser()`](./furniture.scad#module-dresser) Mod – Creates a dresser

### Electronics

- [`television()`](./electronic.scad#module-television) Mod – Creates a parametric television with customizable size and height.

### Fabric

- [`curtain()`](./furniture.scad#module-curtain) Mod – Creates a 3D curtain with configurable draping and folds

### Floating Point

- [`adjustValue()`](./_core/math.scad#function-adjustvalue) Func – Slightly adjusts a value away from zero using EPSILON.
- [`decRound()`](./_core/math.scad#function-decround) Func – Rounds a number to a specified number of decimal places using a pre-adjustment step.

### Flooring

- [`deck()`](./wood-structure.scad#module-deck) Mod – Creates a deck with evenly spaced planks in a specified direction.
- [`joist()`](./wood-structure.scad#module-joist) Mod – Creates a floor joist system with rim boards in a specified direction.

### Formatting

- [`formatWeight()`](./_core/strings.scad#function-formatweight) Func – Formats a weight in kilograms or tons with appropriate units.

### Foundations

- [`trunkPlatform()`](./wood-structure.scad#module-trunkplatform) Mod – Creates a foundational platform supported by vertical and horizontal logs.

### Framing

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

- [`anchorInfo()`](./_core/utils.scad#function-anchorinfo) Func – Retrieves a property or sub-property from $attach\_anchor.
- [`attachWalls()`](./space.scad#module-attachwalls) Mod – Attaches geometry to walls of a space defined by the space module.
- [`booleanDiff()`](./_core/utils.scad#module-booleandiff) Mod – Performs a boolean difference with tagged geometry.
- [`boundingSize()`](./_core/geometry.scad#function-boundingsize) Func – Computes the total bounding size of a given path in 3D space.
- [`centerPath()`](./_core/geometry.scad#function-centerpath) Func – Centers a 2D or 3D path around the origin.
- [`cladding()`](./wood-structure.scad#module-cladding) Mod – Generates a cladding structure with battens and blades.
- [`deck()`](./wood-structure.scad#module-deck) Mod – Creates a deck with evenly spaced planks in a specified direction.
- [`dirAsName()`](./_core/utils.scad#function-dirasname) Func – Converts a direction vector or constant to its string name.
- [`divider()`](./space.scad#module-divider) Mod – Creates a divider wall within a space.
- [`graduatedWall()`](./space.scad#module-graduatedwall) Mod – Creates a wall with alternating colored segments.
- [`joist()`](./wood-structure.scad#module-joist) Mod – Creates a floor joist system with rim boards in a specified direction.
- [`meters()`](./_core/constants.scad#function-meters) Func – Converts lengths from meters to millimeters.
- [`millimeters()`](./_core/constants.scad#function-millimeters) Func – Converts lengths from meters to millimeters.
- [`placeOpening()`](./space.scad#module-placeopening) Mod – Places openings (e.g., doors, windows) on space walls.
- [`roomBound()`](./space.scad#function-roombound) Func – Calculates the bounding box of a room including wall thickness.
- [`space()`](./space.scad#module-space) Mod – Creates a 3D architectural space with walls and optional metadata.
- [`spaceWrapper()`](./space.scad#module-spacewrapper) Mod – Wraps a space with attachment capabilities.
- [`stack()`](./_core/utils.scad#module-stack) Mod – Stacks a child geometry on top of a parent, centered in x-y.
- [`studWallFrame()`](./wood-structure.scad#module-studwallframe) Mod – Generates a wood-framed wall with vertical studs.
- [`wallAnchor()`](./space.scad#function-wallanchor) Func – Generates a wall anchor name.
- [`wallGeometry()`](./space.scad#function-wallgeometry) Func – Generates 2D points for a wall's surface in a space.

### Ground

- [`slab()`](./space.scad#module-slab) Mod – Creates a parametric slab with customizable dimensions

### Helpers

- [`wallAnchor()`](./space.scad#function-wallanchor) Func – Generates a wall anchor name.

### IFC

- [`slab()`](./space.scad#module-slab) Mod – Creates a parametric slab with customizable dimensions
- [`space()`](./space.scad#module-space) Mod – Creates a 3D architectural space with walls and optional metadata.
- [`television()`](./electronic.scad#module-television) Mod – Creates a parametric television with customizable size and height.

### Interior

- [`curtain()`](./furniture.scad#module-curtain) Mod – Creates a 3D curtain with configurable draping and folds

### Interior Design

- [`bed()`](./furniture.scad#module-bed) Mod – Creates a parametric bed with adjustable size and features.
- [`slab()`](./space.scad#module-slab) Mod – Creates a parametric slab with customizable dimensions

### Interior Systems

- [`placeFurniture()`](./furniture.scad#functionmodule-placefurniture) Func/Mod – Positions furniture at specified anchor points within a space
- [`television()`](./electronic.scad#module-television) Mod – Creates a parametric television with customizable size and height.

### Masonry Properties

- [`masonrySpecs()`](./_materials/masonry.scad#function-masonryspecs) Func – Retrieves masonry specifications by name and property.

### Materials

- [`masonrySpecs()`](./_materials/masonry.scad#function-masonryspecs) Func – Retrieves masonry specifications by name and property.
- [`matColor()`](./_core/colors.scad#function-matcolor) Func – Returns the color corresponding to a given material.
- [`matColorSpec()`](./_core/colors.scad#function-matcolorspec) Func – Returns the color corresponding to a given material with the transparency.
- [`materialSpecs()`](./_core/metadata.scad#function-materialspecs) Func – Defines a material specification with properties like price and quantity.
- [`woodSpecs()`](./_materials/wood.scad#function-woodspecs) Func – Retrieves wood specifications by name and property.

### Math

- [`adjustValue()`](./_core/math.scad#function-adjustvalue) Func – Slightly adjusts a value away from zero using EPSILON.
- [`bipolar()`](./_core/math.scad#function-bipolar) Func – Maps a boolean to a bipolar numeric value (true to 1, false to -1).
- [`decRound()`](./_core/math.scad#function-decround) Func – Rounds a number to a specified number of decimal places using a pre-adjustment step.
- [`EPSILON`](./_core/constants.scad#constant-epsilon) Const – A tiny value to compare floating point values.  `1e-9`

### Mathematics

- [`evenOddSign()`](./_core/math.scad#function-evenoddsign) Func – Returns -1 for odd numbers and +1 for even numbers.

### Metadata

- [`anchorInfo()`](./_core/utils.scad#function-anchorinfo) Func – Retrieves a property or sub-property from $attach\_anchor.
- [`findMeta()`](./_core/metadata.scad#function-findmeta) Func – Finds a metadata entry by field name.
- [`findMetaValue()`](./_core/metadata.scad#function-findmetavalue) Func – Retrieves the value of a metadata field.
- [`formatInfo()`](./_core/metadata.scad#function-formatinfo) Func – Formats metadata lines for display.
- [`info()`](./_core/metadata.scad#module-info) Mod – Displays formatted metadata information.
- [`metaSpec()`](./_core/metadata.scad#function-metaspec) Func – Retrieves metadata specification for a given property.
- [`retrieveInfo()`](./_core/metadata.scad#function-retrieveinfo) Func – Gathers metadata with specifications.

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

### Office

- [`desk()`](./furniture.scad#module-desk) Mod – Creates a desk

### Openings

- [`placeOpening()`](./space.scad#module-placeopening) Mod – Places openings (e.g., doors, windows) on space walls.

### Path Manipulation

- [`centerPath()`](./_core/geometry.scad#function-centerpath) Func – Centers a 2D or 3D path around the origin.

### Pattern Matching

- [`ends_with()`](./_core/strings.scad#function-ends_with) Func – Checks if a string ends with a specified substring.
- [`index_of()`](./_core/strings.scad#function-index_of) Func – Finds the first occurrence of a pattern in a string.
- [`starts_with()`](./_core/strings.scad#function-starts_with) Func – Checks if a string starts with a specified substring.

### Patterns

- [`vPanels()`](./wood-structure.scad#module-vpanels) Mod – Creates a grid of V-shaped panels between horizontal beams.

### Positioning

- [`placeFurniture()`](./furniture.scad#functionmodule-placefurniture) Func/Mod – Positions furniture at specified anchor points within a space

### Rendering

- [`rendering()`](./_core/constants.scad#function-rendering) Func – Returns the current rendering detail level.
- [`unMutable()`](./_core/utils.scad#functionmodule-unmutable) Func/Mod – Checks if rendering is in single-pass mode for immutable objects.

### Rooms

- [`slab()`](./space.scad#module-slab) Mod – Creates a parametric slab with customizable dimensions

### Search

- [`findMeta()`](./_core/metadata.scad#function-findmeta) Func – Finds a metadata entry by field name.
- [`findMetaValue()`](./_core/metadata.scad#function-findmetavalue) Func – Retrieves the value of a metadata field.

### Shelf

- [`shelf()`](./furniture.scad#module-shelf) Mod – Creates a parametric furniture

### Size

- [`boundingSize()`](./_core/geometry.scad#function-boundingsize) Func – Computes the total bounding size of a given path in 3D space.

### Slab

- [`slab()`](./space.scad#module-slab) Mod – Creates a parametric slab with customizable dimensions

### Stools

- [`stool()`](./furniture.scad#module-stool) Mod – Creates a customizable stool with a seat and four legs.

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

### Structures

- [`vPanels()`](./wood-structure.scad#module-vpanels) Mod – Creates a grid of V-shaped panels between horizontal beams.

### Tables

- [`squareTable()`](./furniture.scad#module-squaretable) Mod – Creates a square table with customizable size and height based on the number of seats.

### Tagging

- [`unMutable()`](./_core/utils.scad#functionmodule-unmutable) Func/Mod – Checks if rendering is in single-pass mode for immutable objects.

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

### Units

- [`meters()`](./_core/constants.scad#function-meters) Func – Converts lengths from meters to millimeters.
- [`millimeters()`](./_core/constants.scad#function-millimeters) Func – Converts lengths from meters to millimeters.
- [`mm3_to_m3()`](./_core/constants.scad#function-mm3_to_m3) Func – Converts volume from cubic millimeters to cubic meters.

### Utilities

- [`dirAsName()`](./_core/utils.scad#function-dirasname) Func – Converts a direction vector or constant to its string name.
- [`evenOddSign()`](./_core/math.scad#function-evenoddsign) Func – Returns -1 for odd numbers and +1 for even numbers.
- [`fallback_if()`](./_core/strings.scad#function-fallback_if) Func – Returns a fallback value if the input matches an error condition.
- [`formatWeight()`](./_core/strings.scad#function-formatweight) Func – Formats a weight in kilograms or tons with appropriate units.
- [`hasSpaceParent()`](./space.scad#function-hasspaceparent) Func – Checks if the space module is a direct parent in the call stack.
- [`metaSpec()`](./_core/metadata.scad#function-metaspec) Func – Retrieves metadata specification for a given property.
- [`mm3_to_m3()`](./_core/constants.scad#function-mm3_to_m3) Func – Converts volume from cubic millimeters to cubic meters.
- [`retrieveInfo()`](./_core/metadata.scad#function-retrieveinfo) Func – Gathers metadata with specifications.
- [`str_center_pad()`](./_core/strings.scad#function-str_center_pad) Func – Centers a string with padding.
- [`str_left_pad()`](./_core/strings.scad#function-str_left_pad) Func – Left-pads a string with a specified character to reach a given length.

### Visualization

- [`graduatedWall()`](./space.scad#module-graduatedwall) Mod – Creates a wall with alternating colored segments.

### Volume

- [`mm3_to_m3()`](./_core/constants.scad#function-mm3_to_m3) Func – Converts volume from cubic millimeters to cubic meters.

### Walls

- [`divider()`](./space.scad#module-divider) Mod – Creates a divider wall within a space.

### Weight

- [`formatWeight()`](./_core/strings.scad#function-formatweight) Func – Formats a weight in kilograms or tons with appropriate units.

### Wood Properties

- [`woodSpecs()`](./_materials/wood.scad#function-woodspecs) Func – Retrieves wood specifications by name and property.

