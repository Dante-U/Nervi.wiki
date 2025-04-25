# LibFile: electronic.scad


To use, add the following lines to the beginning of your file:

    include <Nervi/electronic.scad>;

## File Contents

- [`television()`](#module-television) – Creates a parametric television with customizable size and height.


### Module: television()

**Synopsis:** Creates a parametric television with customizable size and height.

**Topics:** [Interior Systems](Topics#interior-systems), [Electronics](Topics#electronics), [Furniture](Topics#furniture), [IFC](Topics#ifc)

**Usage:** 

- television(size, height, anchor, spin, orient, info, ifc_guid);

**Description:** 

Generates a television with predefined sizes (32", 49", etc.) or custom dimensions,
including a frame and screen. Supports material definitions from materials.scad
(e.g., "Electronic", "DarkGlass"). Calculates weight and stores metadata in $meta
for BIM integration. In IFC, maps to IfcElectricAppliance with PredefinedType=TELEVISION.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`size`               | Diagonal screen size in inches (32, 49, 55, 65, 75, 88) or custom [width, depth, height] in mm (default: 32).
`height`             | Stand height in mm (default: 0).
`anchor`             | Anchor point (default: BOTTOM).
`spin`               | Rotation around Z-axis in degrees (optional).
`orient`             | Orientation vector (default: UP).
`info`               | If true, generates metadata (default: true).
`ifc_guid`           | IFC global unique identifier (optional).

**Example 1:** 

<img align="left" alt="television() Example 1" src="images/electronic/television.png" width="640" height="480">

<br clear="all" />

    include <Nervi/electronic.scad>;
    television(size=55, height=1600);

---

