# LibFile: multi\_material.scad

Masonry material specs

To use, add the following lines to the beginning of your file:

    include <_materials/multi_material.scad>

## File Contents

- [`materialSpec()`](#function-materialspec) – Retrieves material properties for a specified material type and name.


### Function: materialSpec()

**Synopsis:** Retrieves material properties for a specified material type and name.

**Topics:** [Materials](Topics#materials), [Specifications](Topics#specifications)

**See Also:** [woodSpecs()](./_materials/wood.scad#function-woodspecs), [metalSpecs()](./_materials/metal.scad#function-metalspecs), [masonrySpecs()](./_materials/masonry.scad#function-masonryspecs)

**Usage:** 

- density = materialSpec(family,material,property);

**Description:** 

Returns the value of a specified property (e.g., density, unit price) for a given
material type and name. Supports three material types: Wood, Metal, and Masonry,
delegating to woodSpecs(), metalSpecs(), or masonrySpecs() based on the type.
Commonly used in structural design to access material characteristics for
calculations like weight, cost, or volume. If the type is invalid, returns undef.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`family`             | Material type ("Wood", "Metal", "Masonry").
`material`           | Specific material name (e.g., "Concrete", "Steel", "Pine").
`property`           | Property to retrieve (e.g., MATERIAL_DENSITY, MATERIAL_UNIT_PRICE).

**Example 1:** 

    include <_materials/multi_material.scad>
    density = materialSpec("Masonry", "Concrete", MATERIAL_DENSITY); // kg/m³

<br clear="all" /><br/>

---

