# LibFile: furniture.scad


To use, add the following lines to the beginning of your file:

    include <furniture.scad>

## File Contents

- [`placeFurniture()`](#functionmodule-placefurniture) – Positions furniture at specified anchor points within a space
- [`bed()`](#module-bed) – Creates a parametric bed with adjustable size and features.
- [`squareTable()`](#module-squaretable) – Creates a square table with customizable size and height based on the number of seats.
- [`stool()`](#module-stool) – Creates a customizable stool with a seat and four legs.
- [`diningChair()`](#module-diningchair) – Creates a customizable dining chair with specified seat dimensions, backrest, and height.
- [`dresser()`](#module-dresser) – Creates a dresser
- [`curtain()`](#module-curtain) – Creates a 3D curtain with configurable draping and folds
- [`desk()`](#module-desk) – Creates a desk
- [`shelf()`](#module-shelf) – Creates a parametric furniture


### Function/Module: placeFurniture()

**Synopsis:** Positions furniture at specified anchor points within a space

**Topics:** [Interior Systems](Topics#interior-systems), [Furniture](Topics#furniture), [Positioning](Topics#positioning), [Architecture](Topics#architecture)

**Usage:** As a Function

- shifts = placeFurniture(anchors, inset, vAlign);

**Usage:** As a Module

- placeFurniture(anchors, inset, debug, info ) { children(); }

**Description:** 

As function computes translation vectors to position furniture at specified anchor points within a space,
adjusted by an inset and vertical alignment. Uses space dimensions ($space_length, $space_width,
$space_height) to calculate positions relative to the space’s bounding box.
As module translates child geometry (e.g., furniture) to positions calculated by the placeFurniture function,
based on anchor points within a parent space. Supports debugging visualization and stores metadata
in $meta for BIM integration.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`anchors`            | Anchor points (vector, string, or list of vectors/strings, e.g., [FRONT, RIGHT]).
`inset`              | 2D inset [x, y] in mm to offset from edges (default: [0, 0]).
`vAlign`             | Vertical alignment vector (default: BOT).

**Example 1:** 

    include <furniture.scad>
    shifts = placeFurniture([FRONT, RIGHT], inset=[100, 100], vAlign=BOT);
    echo(shifts); // Outputs translation vectors

<br clear="all" /><br/>

**Example 2:** 

<img align="left" alt="placeFurniture() Example 2" src="images/furniture/placefurniture_2.png" width="640" height="480">

<br clear="all" />

    include <furniture.scad>
    include <Nervi/space.scad>
    space(l=3, w=3, h=2, debug=true, except=[FRONT, RIGHT]) {
      placeFurniture(anchors=[FRONT, RIGHT], inset=[100, 100]) {
        cuboid([500, 500, 800]); // Chair placeholder
      }
    }

---

### Module: bed()

**Synopsis:** Creates a parametric bed with adjustable size and features.

**Topics:** [Furniture](Topics#furniture), [Bed](Topics#bed), [Interior Design](Topics#interior-design)

**See Also:** [placeFurniture()](#functionmodule-placefurniture)

**Description:** 

Generates a customizable bed model with options for type, height, mattress thickness,
and cushion placement. Supports predefined bed sizes (King, Single) and custom dimensions.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`type`               | Predefined bed type ["KingSize", "Single"] (default: "KingSize").
`height`             | Bed frame height (default: 400).
`materass`           | Mattress thickness (default: 250).
`width`              | Custom bed width (default: 700, ignored if type is set).
`length`             | Custom bed length (default: 2000, ignored if type is set).
`place`              | Number of cushions [1 = Single, 2 = Double] (default: 1).

**Example 1:** King Size bed

<img align="left" alt="bed() Example 1" src="images/furniture/bed.png" width="640" height="480">

    include <furniture.scad>
    bed( type = "KingSize" );

<br clear="all" /><br/>

**Example 2:** Single bed

<img align="left" alt="bed() Example 2" src="images/furniture/bed_2.png" width="640" height="480">

    include <furniture.scad>
    bed( type = "Single" );

<br clear="all" /><br/>

**Example 3:** Custom size

<img align="left" alt="bed() Example 3" src="images/furniture/bed_3.png" width="640" height="480">

<br clear="all" />

    include <furniture.scad>
    bed( type = "Custom" , width = 800, length = 2100 );

**Example 4:** Bed with headboard

<img align="left" alt="bed() Example 4" src="images/furniture/bed_4.png" width="640" height="480">

<br clear="all" />

    include <furniture.scad>
    bed( type = "KingSize", headboard = true );

---

### Module: squareTable()

**Synopsis:** Creates a square table with customizable size and height based on the number of seats.

**Topics:** [Furniture](Topics#furniture), [Tables](Topics#tables), [Modular Design](Topics#modular-design)

**See Also:** [placeFurniture()](#functionmodule-placefurniture)

**Description:** 

This module generates a square table with the ability to specify its dimensions,
height, and the number of people it can seat. It supports customizable sizes
and automatically adjusts based on the selected number of seats.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | Table length 	(default: 2000 mm).
`width`              | Table width 	(default: 850 mm).
`height`             | Table height 	(default: 780 mm).
`place`              | Number of seats for the table (default: undefined, falls back to default size).

**Example 1:** Table for 12 persons

<img align="left" alt="squareTable() Example 1" src="images/furniture/squaretable.png" width="640" height="480">

    include <furniture.scad>
    squareTable( place = 12 );

<br clear="all" /><br/>

**Example 2:** Custom table size

<img align="left" alt="squareTable() Example 2" src="images/furniture/squaretable_2.png" width="640" height="480">

<br clear="all" />

    include <furniture.scad>
    squareTable( length=2000,width=800 );

---

### Module: stool()

**Synopsis:** Creates a customizable stool with a seat and four legs.

**Topics:** [Furniture](Topics#furniture), [Stools](Topics#stools), [Modular Design](Topics#modular-design)

**See Also:** [placeFurniture()](#functionmodule-placefurniture)

**Description:** 

This module generates a simple stool with customizable seat dimensions and height.
The stool includes a seat and four legs, all adjustable through parameters.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | Stool seat width (default: 400 mm).
`depth`              | Stool seat depth (default: 400 mm).
`height`             | Stool height (default: 400 mm).

**Example 1:** Simple chair

<img align="left" alt="stool() Example 1" src="images/furniture/stool.png" width="640" height="480">

    include <furniture.scad>
    stool();

<br clear="all" /><br/>

---

### Module: diningChair()

**Synopsis:** Creates a customizable dining chair with specified seat dimensions, backrest, and height.

**Topics:** [Furniture](Topics#furniture), [Chairs](Topics#chairs), [Modular Design](Topics#modular-design)

**See Also:** [placeFurniture()](#functionmodule-placefurniture)

**Description:** 

This module generates a dining chair with a customizable width, depth, height, and backrest height.
The chair includes a seat, four legs, and a backrest, all configurable through parameters.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`width`              | Chair seat width (default: 400 mm).
`depth`              | Chair seat depth (default: 400 mm).
`height`             | Chair height (default: 400 mm).
`back`               | Backrest height (default: 500 mm).

**Example 1:** Simple chair

<img align="left" alt="diningChair() Example 1" src="images/furniture/diningchair.png" width="640" height="480">

    include <furniture.scad>
    diningChair();

<br clear="all" /><br/>

---

### Module: dresser()

**Synopsis:** Creates a dresser

**Topics:** [Furniture](Topics#furniture), [Dresser](Topics#dresser)

**See Also:** [placeFurniture()](#functionmodule-placefurniture)

**Description:** 

Generates a customizable dresser

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | Dresser length.
`depth`              | Dresser depth 	(default: 370 mm).
`height`             | Dresser height.
`rows`               | Rows
`cols`               | Cols

**Example 1:** Simple 2 rows 3 columns dresser

<img align="left" alt="dresser() Example 1" src="images/furniture/dresser.png" width="640" height="480">

<br clear="all" />

    include <furniture.scad>
    dresser( rows = 2,cols = 3 );

---

### Module: curtain()

**Synopsis:** Creates a 3D curtain with configurable draping and folds

**Topics:** [Decoration](Topics#decoration), [Interior](Topics#interior), [Fabric](Topics#fabric)

**Description:** 

Creates a curtain with customizable width, height, and fold patterns.
Simulates fabric draping using sinusoidal waves for a realistic appearance.
Can be configured for different hanging styles and fold densities.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | Total length of the curtain. Default: 200
`height`             | Height of the curtain. Default: 300
`anchor`             | Position anchor for the curtain. Default: TOP
`spin`               | Rotation angle in degrees. Default: 0

**Example 1:** 2 meters curtain

<img align="left" alt="curtain() Example 1" src="images/furniture/curtain.png" width="320" height="240">

    include <furniture.scad>
    curtain(length = 2000 );

<br clear="all" /><br/>

---

### Module: desk()

**Synopsis:** Creates a desk

**Topics:** [Furniture](Topics#furniture), [Office](Topics#office)

**See Also:** [placeFurniture()](#functionmodule-placefurniture)

**Description:** 

Generates a customizable desk

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | Desk length 	(default: 1900 mm).
`height`             | Desk height 	(default: 750 mm).
`depth`              | Desk depth 	(default: 800 mm).

**Example 1:** Simple

<img align="left" alt="desk() Example 1" src="images/furniture/desk.png" width="640" height="480">

    include <furniture.scad>
    desk();

<br clear="all" /><br/>

---

### Module: shelf()

**Synopsis:** Creates a parametric furniture

**Topics:** [Furniture](Topics#furniture), [Shelf](Topics#shelf)

**See Also:** [placeFurniture()](#functionmodule-placefurniture)

**Description:** 

Generates a customizable

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`type`               | Predefined bed type ["AAA", "BBB"] (default: "AAA").
`length`             | Table length 	(default: 2000 mm).
`width`              | Table width 	(default: 850 mm).
`height`             | Table height 	(default: 780 mm).

**Example 1:** Simple

<img align="left" alt="shelf() Example 1" src="images/furniture/shelf.png" width="640" height="480">

    include <furniture.scad>
    shelf();

<br clear="all" /><br/>

---

