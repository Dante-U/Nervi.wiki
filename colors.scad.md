# LibFile: colors.scad


To use, add the following lines to the beginning of your file:

    include <_core/colors.scad>;

## File Contents

- [`material()`](#module-material) – Applies the corresponding color to a given material.
- [`matColor()`](#function-matcolor) – Returns the color corresponding to a given material.
- [`matColorSpec()`](#function-matcolorspec) – Returns the color specification for a given material.
- [`apply_color()`](#module-apply_color) – Applies the $color special variable to geometry if defined.


### Module: material()

**Synopsis:** Applies the corresponding color to a given material.

**Description:** 

This module colors its child object based on the material name.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`name`               | Material name (e.g., "Wood", "Metal", "Glass").
`transparency`       | Transparency
`deep`               | If false color at current level only

**Example 1:** Wood

<img align="left" alt="material() Example 1" src="images/colors/material.png" width="240" height="180">

    include <_core/colors.scad>;
    material("Wood") cube([20,20,20]);

<br clear="all" /><br/>

**Example 2:** Clearing

<img align="left" alt="material() Example 2" src="images/colors/material_2.png" width="240" height="180">

    include <_core/colors.scad>;
    material("Clearing",0.2) cube([20,20,20]);

<br clear="all" /><br/>

**Example 3:** Ghost

<img align="left" alt="material() Example 3" src="images/colors/material_3.png" width="240" height="180">

    include <_core/colors.scad>;
    material("Ghost") cube([20,20,20]);

<br clear="all" /><br/>

---

### Function: matColor()

**Synopsis:** Returns the color corresponding to a given material.

**Topics:** [Materials](Topics#materials), [Colors](Topics#colors)

**Description:** 

This function performs a lookup in the `material_colors` table
and returns the corresponding color for the given material name.
If the material is not found, it returns "default" as a default color.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`material`           | A string representing the material name (e.g., "Wood", "Metal").

**Example 1:** 

<img align="left" alt="matColor() Example 1" src="images/colors/matcolor.png" width="240" height="180">

    include <_core/colors.scad>;
    cuboid(600,$color=matColor("Sand"));

<br clear="all" /><br/>

---

### Function: matColorSpec()

**Synopsis:** Returns the color specification for a given material.

**Topics:** [Materials](Topics#materials), [Colors](Topics#colors)

**Usage:** 

- spec = matColorSpec(material, fallBack);

**Description:** 

Looks up the color specification (color name, RGB vector, transparency) for a given material in the
material_colors structure. If the material is not found or undefined, it attempts to use the fallBack
material. Returns undef if both material and fallBack are invalid.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`material`           | Material name (e.g., "Polyethylene", "Wood"). No default.
`fallBack`           | Optional fallback material name if material is not found. Default: undef

**Returns:** 

A list [color_name, rgb_vector, transparency] (e.g., ["LightGray", [0.827, 0.827, 0.827], 1]), or undef.

**Example 1:** 

    include <_core/colors.scad>;
    spec = matColorSpec("Polyethylene"); // ["LightGray", [0.827, 0.827, 0.827], 1]
    spec = matColorSpec("Unknown", "Wood"); // ["#DEB887", [0.871, 0.722, 0.529], 1]
    spec = matColorSpec("Unknown"); // undef

<br clear="all" /><br/>

---

### Module: apply\_color()

**Synopsis:** Applies the $color special variable to geometry if defined.

**Topics:** [Color](Topics#color), [Geometry](Topics#geometry)

**Usage:** 

- apply_color() { <geometry> }

**Description:** 

Wraps the given geometry in a color() module if $color is defined.
If $color is undef, the geometry is rendered with the default color.
Useful for ensuring consistent color application across BOSL2 and native OpenSCAD modules.
Especially usefull with linear_extrude

---

