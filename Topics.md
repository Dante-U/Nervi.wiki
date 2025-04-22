# Topic Index

An index of topics, with related functions, modules, and constants.

**A**: [Architecture](#architecture), [Attachment](#attachment)

**B**: [Boolean Operations](#boolean-operations), [Bounding Box](#bounding-box)

**C**: [Colors](#colors), [Constants](#constants)

**D**: [Data Structures](#data-structures), [Directions](#directions), [Display](#display)

**F**: [Functions](#functions)

**G**: [Geometry](#geometry), [Ground](#ground)

**H**: [Helpers](#helpers)

**I**: [IFC](#ifc), [Interior Design](#interior-design)

**M**: [Materials](#materials), [Math](#math), [Metadata](#metadata)

**O**: [Openings](#openings)

**P**: [Path Manipulation](#path-manipulation)

**R**: [Rendering](#rendering), [Rooms](#rooms)

**S**: [Search](#search), [Size](#size)

**T**: [Text Formatting](#text-formatting), [Transformation](#transformation)

**U**: [Units](#units), [Utilities](#utilities)

**V**: [Visualization](#visualization)

**W**: [Walls](#walls)

### Architecture

- [`attachWalls()`](./space.scad#module-attachwalls) Mod – Attaches geometry to walls of a space defined by the space module.
- [`divider()`](./space.scad#module-divider) Mod – Creates a divider wall within a space.
- [`graduatedWall()`](./space.scad#module-graduatedwall) Mod – Creates a wall with alternating colored segments.
- [`ground()`](./space.scad#module-ground) Mod – Creates a parametric ground with customizable dimensions
- [`placeOpening()`](./space.scad#module-placeopening) Mod – Places openings (e.g., doors, windows) on space walls.
- [`roomBound()`](./space.scad#function-roombound) Func – Calculates the bounding box of a room including wall thickness.
- [`space()`](./space.scad#module-space) Mod – Creates a 3D architectural space with walls and optional metadata.
- [`spaceWrapper()`](./space.scad#module-spacewrapper) Mod – Wraps a space with attachment capabilities.
- [`wallGeometry()`](./space.scad#function-wallgeometry) Func – Generates 2D points for a wall's surface in a space.

### Attachment

- [`attachWalls()`](./space.scad#module-attachwalls) Mod – Attaches geometry to walls of a space defined by the space module.
- [`spaceWrapper()`](./space.scad#module-spacewrapper) Mod – Wraps a space with attachment capabilities.

### Boolean Operations

- [`booleanDiff()`](./_core/utils.scad#module-booleandiff) Mod – Performs a boolean difference with tagged geometry.

### Bounding Box

- [`boundingSize()`](./_core/geometry.scad#function-boundingsize) Func – Computes the total bounding size of a given path in 3D space.

### Colors

- [`matColor()`](./_core/colors.scad#function-matcolor) Func – Returns the color corresponding to a given material.
- [`matColorSpec()`](./_core/colors.scad#function-matcolorspec) Func – Returns the color corresponding to a given material with the transparency.

### Constants

- [`EPSILON`](./_core/constants.scad#constant-epsilon) Const – A tiny value to compare floating point values.  `1e-9`
- [`INCH`](./_core/constants.scad#constant-inch) Const – A constant containing the  number of millimeters in an inch. `25.4`
- [`RENDER_DETAILED`](./_core/constants.scad#constant-render_detailed) Const
- [`RENDER_SIMPLIFIED`](./_core/constants.scad#constant-render_simplified) Const
- [`RENDER_STANDARD`](./_core/constants.scad#constant-render_standard) Const
- [`VIEW_3D`](./_core/constants.scad#constant-view_3d) Const
- [`VIEW_ELEVATION`](./_core/constants.scad#constant-view_elevation) Const
- [`VIEW_PLAN`](./_core/constants.scad#constant-view_plan) Const

### Data Structures

- [`anchorInfo()`](./_core/utils.scad#function-anchorinfo) Func – Retrieves a property or sub-property from $attach\_anchor.

### Directions

- [`dirAsName()`](./_core/utils.scad#function-dirasname) Func – Converts a direction vector or constant to its string name.

### Display

- [`info()`](./_core/metadata.scad#module-info) Mod – Displays formatted metadata information.
- [`printData()`](./_core/metadata.scad#module-printdata) Mod – Prints a formatted data block.

### Functions

- [`rendering()`](./_core/constants.scad#function-rendering) Func – Returns the current rendering detail level.

### Geometry

- [`anchorInfo()`](./_core/utils.scad#function-anchorinfo) Func – Retrieves a property or sub-property from $attach\_anchor.
- [`attachWalls()`](./space.scad#module-attachwalls) Mod – Attaches geometry to walls of a space defined by the space module.
- [`booleanDiff()`](./_core/utils.scad#module-booleandiff) Mod – Performs a boolean difference with tagged geometry.
- [`boundingSize()`](./_core/geometry.scad#function-boundingsize) Func – Computes the total bounding size of a given path in 3D space.
- [`centerPath()`](./_core/geometry.scad#function-centerpath) Func – Centers a 2D or 3D path around the origin.
- [`dirAsName()`](./_core/utils.scad#function-dirasname) Func – Converts a direction vector or constant to its string name.
- [`divider()`](./space.scad#module-divider) Mod – Creates a divider wall within a space.
- [`graduatedWall()`](./space.scad#module-graduatedwall) Mod – Creates a wall with alternating colored segments.
- [`meters()`](./_core/constants.scad#function-meters) Func – Converts lengths from meters to millimeters.
- [`millimeters()`](./_core/constants.scad#function-millimeters) Func – Converts lengths from meters to millimeters.
- [`placeOpening()`](./space.scad#module-placeopening) Mod – Places openings (e.g., doors, windows) on space walls.
- [`roomBound()`](./space.scad#function-roombound) Func – Calculates the bounding box of a room including wall thickness.
- [`space()`](./space.scad#module-space) Mod – Creates a 3D architectural space with walls and optional metadata.
- [`spaceWrapper()`](./space.scad#module-spacewrapper) Mod – Wraps a space with attachment capabilities.
- [`wallAnchor()`](./space.scad#function-wallanchor) Func – Generates a wall anchor name.
- [`wallGeometry()`](./space.scad#function-wallgeometry) Func – Generates 2D points for a wall's surface in a space.

### Ground

- [`ground()`](./space.scad#module-ground) Mod – Creates a parametric ground with customizable dimensions

### Helpers

- [`wallAnchor()`](./space.scad#function-wallanchor) Func – Generates a wall anchor name.

### IFC

- [`space()`](./space.scad#module-space) Mod – Creates a 3D architectural space with walls and optional metadata.

### Interior Design

- [`ground()`](./space.scad#module-ground) Mod – Creates a parametric ground with customizable dimensions

### Materials

- [`matColor()`](./_core/colors.scad#function-matcolor) Func – Returns the color corresponding to a given material.
- [`matColorSpec()`](./_core/colors.scad#function-matcolorspec) Func – Returns the color corresponding to a given material with the transparency.

### Math

- [`EPSILON`](./_core/constants.scad#constant-epsilon) Const – A tiny value to compare floating point values.  `1e-9`

### Metadata

- [`anchorInfo()`](./_core/utils.scad#function-anchorinfo) Func – Retrieves a property or sub-property from $attach\_anchor.
- [`findMeta()`](./_core/metadata.scad#function-findmeta) Func – Finds a metadata entry by field name.
- [`findMetaValue()`](./_core/metadata.scad#function-findmetavalue) Func – Retrieves the value of a metadata field.
- [`formatInfo()`](./_core/metadata.scad#function-formatinfo) Func – Formats metadata lines for display.
- [`info()`](./_core/metadata.scad#module-info) Mod – Displays formatted metadata information.
- [`metaSpec()`](./_core/metadata.scad#function-metaspec) Func – Retrieves metadata specification for a given property.
- [`retrieveInfo()`](./_core/metadata.scad#function-retrieveinfo) Func – Gathers metadata with specifications.

### Openings

- [`placeOpening()`](./space.scad#module-placeopening) Mod – Places openings (e.g., doors, windows) on space walls.

### Path Manipulation

- [`centerPath()`](./_core/geometry.scad#function-centerpath) Func – Centers a 2D or 3D path around the origin.

### Rendering

- [`rendering()`](./_core/constants.scad#function-rendering) Func – Returns the current rendering detail level.

### Rooms

- [`ground()`](./space.scad#module-ground) Mod – Creates a parametric ground with customizable dimensions

### Search

- [`findMeta()`](./_core/metadata.scad#function-findmeta) Func – Finds a metadata entry by field name.
- [`findMetaValue()`](./_core/metadata.scad#function-findmetavalue) Func – Retrieves the value of a metadata field.

### Size

- [`boundingSize()`](./_core/geometry.scad#function-boundingsize) Func – Computes the total bounding size of a given path in 3D space.

### Text Formatting

- [`formatInfo()`](./_core/metadata.scad#function-formatinfo) Func – Formats metadata lines for display.
- [`printData()`](./_core/metadata.scad#module-printdata) Mod – Prints a formatted data block.

### Transformation

- [`centerPath()`](./_core/geometry.scad#function-centerpath) Func – Centers a 2D or 3D path around the origin.

### Units

- [`meters()`](./_core/constants.scad#function-meters) Func – Converts lengths from meters to millimeters.
- [`millimeters()`](./_core/constants.scad#function-millimeters) Func – Converts lengths from meters to millimeters.

### Utilities

- [`dirAsName()`](./_core/utils.scad#function-dirasname) Func – Converts a direction vector or constant to its string name.
- [`metaSpec()`](./_core/metadata.scad#function-metaspec) Func – Retrieves metadata specification for a given property.
- [`retrieveInfo()`](./_core/metadata.scad#function-retrieveinfo) Func – Gathers metadata with specifications.

### Visualization

- [`graduatedWall()`](./space.scad#module-graduatedwall) Mod – Creates a wall with alternating colored segments.

### Walls

- [`divider()`](./space.scad#module-divider) Mod – Creates a divider wall within a space.

