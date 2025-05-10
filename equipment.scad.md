# LibFile: equipment.scad


To use, add the following lines to the beginning of your file:

    include <equipment.scad>

## File Contents

- [`waterTank()`](#module-watertank) – Creates a cylindrical water tank with inspection tap and reinforcements. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>


### Module: waterTank()

**Synopsis:** Creates a cylindrical water tank with inspection tap and reinforcements. <sup title="Can return geometry.">[<abbr>Geom</abbr>]</sup> <sup title="Can return Building Information Modeling">[<abbr>BIM</abbr>]</sup>

**Topics:** [Geometry](Topics#geometry), [Tanks](Topics#tanks), [IFC](Topics#ifc)

**Usage:** 

- waterTank(d, h, capacity, material, unit_price, weight, anchor, spin, info);

**Description:** 

Generates a cylindrical water tank with rounded top and bottom, an inspection tap.
The tank has a specified diameter (d) and height (h), with metadata for BIM integration mapping
to IfcTank with PredefinedType=STORAGE. The material defaults to "Plastic", and volume is specified in m3.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`d`                  | Diameter of the tank in meters. No default
`h`                  | Height of the tank in meters. No default
`capacity`           | Tank volume in m3. No default
`material`           | Material name (e.g., "Polyethylene"). Default: "Plastic"
`unit_price`         | Cost unit. Default: undef
`weight`             | Tank weight in kg. Default: undef
`anchor`             | Anchor point for positioning. Default: CENTER
`spin`               | Rotation around Z-axis in degrees. Default: 0
`info`               | If true, generates metadata. Default: false

**Example 1:** 2000 liters water tank

<img align="left" alt="waterTank() Example 1" src="images/equipment/watertank.png" width="640" height="480">

<br clear="all" />

    include <equipment.scad>
    waterTank(d=1.68, h=1.2, capacity=2000, material="Polyethylene", unit_price=1530, weight=34, info=true);

---

