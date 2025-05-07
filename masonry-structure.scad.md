# LibFile: masonry-structure.scad


To use, add the following lines to the beginning of your file:

    include <masonry-structure.scad>

## File Contents

- [`slab()`](#module-slab) – Creates a parametric slab with customizable dimensions
- [`wallFooting()`](#module-wallfooting) – Creates a parametric strip footing for walls.
- [`footingPad()`](#module-footingpad) – Creates a parametric pad footing for columns.
- [`footingPileCap()`](#module-footingpilecap) – Creates a parametric pile cap for connecting piles to columns.
- [`footingCaisson()`](#module-footingcaisson) – Creates a parametric caisson foundation.
- [`pile()`](#module-pile) – Creates a parametric pile (driven or bored).


### Module: slab()

**Synopsis:** Creates a parametric slab with customizable dimensions

**Topics:** [Architecture](Topics#architecture), [Rooms](Topics#rooms), [Ground](Topics#ground), [Slab](Topics#slab), [Interior Design](Topics#interior-design), [IFC](Topics#ifc)

**See Also:** [space()](./space.scad#module-space)

**Usage:** 

- slab(length, width, wall, thickness, material, unit_price, anchor, spin, info, ifc_guid);

**Description:** 

Generates a concrete slab with dimensions matching the parent space’s footprint, auto-positioned
at the bottom (anchor=TOP) when a direct child of the space module. Calculates volume, weight,
and cost using material properties from masonrySpecs and unit_price (cost per m³). Stores
metadata in $meta for BIM integration. In IFC, maps to IfcSlab with PredefinedType=BASESLAB.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`l`                  | Length in meters (default: $space_length or 1).
`w`                  | Width in meters (default: $space_width or 1).
`wall`               | Wall thickness in mm (default: $space_wall or 0).
`thickness`          | Slab thickness in mm (default: 180).
`material`           | Material name from masonry.scad (default: "Concrete").
`unit_price`         | Cost per cubic meter in currency units (default: 100).
`anchor`             | Anchor point (default: TOP if child of space, else BOTTOM).
`spin`               | Rotation around Z-axis in degrees (optional).
`info`               | If true, generates metadata (default: true).
`ifc_guid`           | IFC global unique identifier (optional).

**Example 1:** Automatic sizing slab with parent space

<img align="left" alt="slab() Example 1" src="images/masonry-structure/slab.png" width="320" height="240">

    include <masonry-structure.scad>
    space(3,3,2,debug=true,except=[FRONT,RIGHT])
       color("IndianRed") slab();

<br clear="all" /><br/>

---

### Module: wallFooting()

**Synopsis:** Creates a parametric strip footing for walls.

**Topics:** [Architecture](Topics#architecture), [Foundations](Topics#foundations), [Footing](Topics#footing), [IFC](Topics#ifc)

**See Also:** [slab()](#module-slab), [space()](./space.scad#module-space)

**Usage:** 

- footingStrip(length, width, thickness, material, unit_price, anchor, spin, orient, info, ifc_guid);

**Description:** 

Generates a continuous strip footing under a wall, with dimensions specified or inherited
from the parent space. Calculates volume, weight, and cost using material properties from
masonrySpecs and unit_price (cost per m³). Stores metadata in $meta for BIM integration.
In IFC, maps to IfcFooting with PredefinedType=STRIPFOOTING.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | Length in meters (default: $space_length or 1).
`width`              | Width in meters (default: $space_width or 0.5).
`thickness`          | Footing thickness in mm (default: 300).
`material`           | Material name from masonry.scad (default: "Concrete").
`unit_price`         | Cost per cubic meter in currency units (default: 100).
`anchor`             | Anchor point (default: BOTTOM).
`spin`               | Rotation around Z-axis in degrees (optional).
`orient`             | Orientation vector (default: UP).
`info`               | If true, generates metadata (default: true).
`ifc_guid`           | IFC global unique identifier (optional).

**Side Effects:** 

- $meta = Stores metadata (name, volume, weight, unit_price, cost, IFC properties) if info=true.

**Example 1:** Simple wall footing

<img align="left" alt="wallFooting() Example 1" src="images/masonry-structure/wallfooting.png" width="640" height="480">

<br clear="all" />

    include <masonry-structure.scad>
    wallFooting(l=5, w=0.6, thickness=300);

**Example 2:** Wall footing for space

<img align="left" alt="wallFooting() Example 2" src="images/masonry-structure/wallfooting_2.png" width="640" height="480">

<br clear="all" />

    include <masonry-structure.scad>
    space(4,4,0.4,debug=true)
       color("IndianRed") wallFooting(w=0.6, thickness=300);

---

### Module: footingPad()

**Synopsis:** Creates a parametric pad footing for columns.

**Topics:** [Architecture](Topics#architecture), [Foundations](Topics#foundations), [Footing](Topics#footing), [IFC](Topics#ifc)

**Usage:** 

- footingPad(length, width, thickness, material, unit_price, anchor, spin, orient, info, ifc_guid);

**Description:** 

Generates a rectangular pad footing under a column, with dimensions specified or inherited
from the parent space. Calculates volume, weight, and cost using material properties from
masonrySpecs and unit_price (cost per m³). Stores metadata in $meta for BIM integration.
In IFC, maps to IfcFooting with PredefinedType=PADFOOTING.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | Length in meters (default: $space_length or 1).
`width`              | Width in meters (default: $space_width or 1).
`thickness`          | Footing thickness in mm (default: 300).
`material`           | Material name from masonry.scad (default: "Concrete").
`unit_price`         | Cost per cubic meter in currency units (default: 100).
`anchor`             | Anchor point (default: BOTTOM).
`spin`               | Rotation around Z-axis in degrees (optional).
`orient`             | Orientation vector (default: UP).
`info`               | If true, generates metadata (default: true).
`ifc_guid`           | IFC global unique identifier (optional).

**Side Effects:** 

- $meta = Stores metadata (name, volume, weight, unit_price, cost, IFC properties) if info=true.

**Example 1:** Footing pad with top pillar

<img align="left" alt="footingPad() Example 1" src="images/masonry-structure/footingpad.png" width="640" height="480">

<br clear="all" />

    include <masonry-structure.scad>
    include <wood-structure.scad>
    color_this("IndianRed")
    footingPad (l=0.6, w=0.6, thickness=300 )
       attach(TOP)
          rectPillar(l=2,section=[200,200],material="Concrete",anchor=BOT);

---

### Module: footingPileCap()

**Synopsis:** Creates a parametric pile cap for connecting piles to columns.

**Topics:** [Architecture](Topics#architecture), [Foundations](Topics#foundations), [Footing](Topics#footing), [IFC](Topics#ifc)

**Usage:** 

- footingPileCap(length, width, thickness, material, unit_price, anchor, spin, orient, info, ifc_guid);

**Description:** 

Generates a rectangular pile cap connecting piles to a column, with dimensions specified
or inherited from the parent space. Calculates volume, weight, and cost using material
properties from masonrySpecs and unit_price (cost per m³). Stores metadata in $meta for
BIM integration. In IFC, maps to IfcFooting with PredefinedType=PILECAP.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`length`             | Length in meters (default: $space_length or 1).
`width`              | Width in meters (default: $space_width or 1).
`thickness`          | Pile cap thickness in mm (default: 500).
`material`           | Material name from masonry.scad (default: "Concrete").
`unit_price`         | Cost per cubic meter in currency units (default: 100).
`anchor`             | Anchor point (default: BOTTOM).
`spin`               | Rotation around Z-axis in degrees (optional).
`orient`             | Orientation vector (default: UP).
`info`               | If true, generates metadata (default: true).
`ifc_guid`           | IFC global unique identifier (optional).

**Side Effects:** 

- $meta = Stores metadata (name, volume, weight, unit_price, cost, IFC properties) if info=true.

**Example 1:** 

<img align="left" alt="footingPileCap() Example 1" src="images/masonry-structure/footingpilecap.png" width="640" height="480">

<br clear="all" />

    include <masonry-structure.scad>
    footingPileCap(length=2, width=2, thickness=600, material="Concrete", unit_price=120);

---

### Module: footingCaisson()

**Synopsis:** Creates a parametric caisson foundation.

**Topics:** [Architecture](Topics#architecture), [Foundations](Topics#foundations), [Footing](Topics#footing), [IFC](Topics#ifc)

**Usage:** 

- footingCaisson(diam, depth, material, unit_price, anchor, spin, orient, info, ifc_guid);

**Description:** 

Generates a cylindrical caisson foundation for deep support, with specified diameter and depth.
Calculates volume, weight, and cost using material properties from masonrySpecs and unit_price
(cost per m³). Stores metadata in $meta for BIM integration. In IFC, maps to IfcFooting with
PredefinedType=CAISSON_FOUNDATION.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`diam`               | Diameter in meters (default: 1).
`depth`              | Caisson depth in mm (default: 3000).
`material`           | Material name from masonry.scad (default: "Concrete").
`unit_price`         | Cost per cubic meter in currency units (default: 100).
`anchor`             | Anchor point (default: TOP).
`spin`               | Rotation around Z-axis in degrees (optional).
`orient`             | Orientation vector (default: UP).
`info`               | If true, generates metadata (default: true).
`ifc_guid`           | IFC global unique identifier (optional).

**Side Effects:** 

- $meta = Stores metadata (name, volume, weight, unit_price, cost, IFC properties) if info=true.

**Example 1:** 

<img align="left" alt="footingCaisson() Example 1" src="images/masonry-structure/footingcaisson.png" width="640" height="480">

<br clear="all" />

    include <masonry-structure.scad>
    footingCaisson(diam=1.2, depth=4000, material="Concrete", unit_price=120);

---

### Module: pile()

**Synopsis:** Creates a parametric pile (driven or bored).

**Topics:** [Architecture](Topics#architecture), [Foundations](Topics#foundations), [Pile](Topics#pile), [IFC](Topics#ifc)

**Usage:** 

- pile(diam, depth, type, material, unit_price, anchor, spin, orient, info, ifc_guid);

**Description:** 

Generates a cylindrical pile (driven or bored) for deep foundation support, with specified
diameter, depth, and type. Calculates volume, weight, and cost using material properties from
masonrySpecs and unit_price (cost per m³). Stores metadata in $meta for BIM integration.
In IFC, maps to IfcPile with PredefinedType=DRIVEN or BORED.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`diam`               | Diameter in meters (default: 0.3).
`depth`              | Pile depth in mm (default: 10000).
`type`               | Pile type ("DRIVEN" or "BORED") (default: "DRIVEN").
`material`           | Material name from masonry.scad (default: "Concrete").
`unit_price`         | Cost per cubic meter in currency units (default: 100).
`anchor`             | Anchor point (default: TOP).
`spin`               | Rotation around Z-axis in degrees (optional).
`orient`             | Orientation vector (default: UP).
`info`               | If true, generates metadata (default: true).
`ifc_guid`           | IFC global unique identifier (optional).

**Side Effects:** 

- $meta = Stores metadata (name, volume, weight, unit_price, cost, IFC properties) if info=true.

**Example 1:** 

<img align="left" alt="pile() Example 1" src="images/masonry-structure/pile.png" width="640" height="480">

<br clear="all" />

    include <masonry-structure.scad>
    pile(diam=0.4, depth=12000, type="BORED", material="Concrete", unit_price=120);

---

