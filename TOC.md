# Table of Contents

## List of Files

**Architecture:** 

- [space.scad](#1-spacescad) ([docs](space.scad))
Architecture, Building, Furniture, BIM

**Core:** 

- [colors.scad](#2-colorsscad) ([docs](colors.scad))
Colors, Material
- [constants.scad](#3-constantsscad) ([docs](constants.scad))
Architecture constants
- [utils.scad](#8-utilsscad) ([docs](utils.scad))
Architecture, Clearing zone

**Geometry:** 

- [geometry.scad](#4-geometryscad) ([docs](geometry.scad))
Geometry,3D,2D

**Math:** 

- [math.scad](#5-mathscad) ([docs](math.scad))
Math library

**Metadata:** 

- [metadata.scad](#6-metadatascad) ([docs](metadata.scad))
Architecture, Metadata

**Strings:** 

- [strings.scad](#7-stringsscad) ([docs](strings.scad))
String utilities

## 1. [space.scad](./space.scad)

Architecture, Building, Furniture, BIM  
    - [`WALL_DEFAULT`](./space.scad#constant-wall_default) Const
    - [`space()`](./space.scad#module-space) Mod – Creates a 3D architectural space with walls and optional metadata.
    - [`attachWalls()`](./space.scad#module-attachwalls) Mod – Attaches geometry to walls of a space defined by the space module.
    - [`wallAnchor()`](./space.scad#function-wallanchor) Func – Generates a wall anchor name.
    - [`wallGeometry()`](./space.scad#function-wallgeometry) Func – Generates 2D points for a wall's surface in a space.
    - [`spaceWrapper()`](./space.scad#module-spacewrapper) Mod – Wraps a space with attachment capabilities.
    - [`placeOpening()`](./space.scad#module-placeopening) Mod – Places openings (e.g., doors, windows) on space walls.
    - [`ground()`](./space.scad#module-ground) Mod – Creates a parametric ground with customizable dimensions
    - [`divider()`](./space.scad#module-divider) Mod – Creates a divider wall within a space.
    - [`roomBound()`](./space.scad#function-roombound) Func – Calculates the bounding box of a room including wall thickness.
    - [`graduatedWall()`](./space.scad#module-graduatedwall) Mod – Creates a wall with alternating colored segments.
    - [`addGround()`](./space.scad#module-addground) Mod – Add ground module to space object
    

## 2. [colors.scad](./_core/colors.scad)

Colors, Material  
    - [`material()`](./_core/colors.scad#module-material) Mod – Applies the corresponding color to a given material.
    - [`matColor()`](./_core/colors.scad#function-matcolor) Func – Returns the color corresponding to a given material.
    - [`matColorSpec()`](./_core/colors.scad#function-matcolorspec) Func – Returns the color corresponding to a given material with the transparency.
    

## 3. [constants.scad](./_core/constants.scad)

Architecture constants  
    - [`X`](./_core/constants.scad#constant-x) Const
    - [`Y`](./_core/constants.scad#constant-y) Const
    - [`Z`](./_core/constants.scad#constant-z) Const
    - [`SIDES`](./_core/constants.scad#constant-sides) Const
    - [`INCH`](./_core/constants.scad#constant-inch) Const – A constant containing the  number of millimeters in an inch. `25.4`
    - [`OFFSET`](./_core/constants.scad#constant-offset) Const
    - [`CLEARANCE`](./_core/constants.scad#constant-clearance) Const
    - [`EPSILON`](./_core/constants.scad#constant-epsilon) Const – A tiny value to compare floating point values.  `1e-9`
    - [`meters()`](./_core/constants.scad#function-meters) Func – Converts lengths from meters to millimeters.
    - [`millimeters()`](./_core/constants.scad#function-millimeters) Func – Converts lengths from meters to millimeters.
    - [`RENDER_SIMPLIFIED`](./_core/constants.scad#constant-render_simplified) Const
    - [`RENDER_STANDARD`](./_core/constants.scad#constant-render_standard) Const
    - [`RENDER_DETAILED`](./_core/constants.scad#constant-render_detailed) Const
    - [`VIEW_3D`](./_core/constants.scad#constant-view_3d) Const
    - [`VIEW_PLAN`](./_core/constants.scad#constant-view_plan) Const
    - [`VIEW_ELEVATION`](./_core/constants.scad#constant-view_elevation) Const
    - [`rendering()`](./_core/constants.scad#function-rendering) Func – Returns the current rendering detail level.
    

## 4. [geometry.scad](./_core/geometry.scad)

Geometry,3D,2D  
    - [`centerPath()`](./_core/geometry.scad#function-centerpath) Func – Centers a 2D or 3D path around the origin.
    - [`boundingSize()`](./_core/geometry.scad#function-boundingsize) Func – Computes the total bounding size of a given path in 3D space.
    

## 5. [math.scad](./_core/math.scad)

Math library  
    - [`decRound()`](./_core/math.scad#function-decround) Func – Rounds a number to a specified number of decimal places using a pre-adjustment step.
    - [`adjustValue()`](./_core/math.scad#function-adjustvalue) Func – Slightly adjusts a value away from zero using EPSILON.
    - [`evenOddSign()`](./_core/math.scad#function-evenoddsign) Func – Returns -1 for odd numbers and +1 for even numbers.
    - [`bipolar()`](./_core/math.scad#function-bipolar) Func – Maps a boolean to a bipolar numeric value (true to 1, false to -1).
    

## 6. [metadata.scad](./_core/metadata.scad)

Architecture, Metadata  
- [Constants](./_core/metadata.scad#section-constants)  
    - [`metaSpec()`](./_core/metadata.scad#function-metaspec) Func – Retrieves metadata specification for a given property.
    - [`retrieveInfo()`](./_core/metadata.scad#function-retrieveinfo) Func – Gathers metadata with specifications.
    - [`formatInfo()`](./_core/metadata.scad#function-formatinfo) Func – Formats metadata lines for display.
    - [`findMeta()`](./_core/metadata.scad#function-findmeta) Func – Finds a metadata entry by field name.
    - [`findMetaValue()`](./_core/metadata.scad#function-findmetavalue) Func – Retrieves the value of a metadata field.
    - [`info()`](./_core/metadata.scad#module-info) Mod – Displays formatted metadata information.
    - [`printData()`](./_core/metadata.scad#module-printdata) Mod – Prints a formatted data block.
    

## 7. [strings.scad](./_core/strings.scad)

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
    

## 8. [utils.scad](./_core/utils.scad)

Architecture, Clearing zone  
    - [`dirAsName()`](./_core/utils.scad#function-dirasname) Func – Converts a direction vector or constant to its string name.
    - [`booleanDiff()`](./_core/utils.scad#module-booleandiff) Mod – Performs a boolean difference with tagged geometry.
    - [`anchorInfo()`](./_core/utils.scad#function-anchorinfo) Func – Retrieves a property or sub-property from $attach\_anchor.
    

