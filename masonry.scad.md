# LibFile: masonry.scad

Masonry material specs

To use, add the following lines to the beginning of your file:

    include <_materials/masonry.scad>

## File Contents

- [`masonrySpecs()`](#function-masonryspecs) – Retrieves masonry specifications by name and property.


### Function: masonrySpecs()

**Synopsis:** Retrieves masonry specifications by name and property.

**Topics:** [Materials](Topics#materials), [Masonry Properties](Topics#masonry-properties), [Construction](Topics#construction)

**Usage:** 

- specs = masonrySpecs(material_name, property);

**Description:** 

Provides access to material specifications from the masonry_specs structure by material name.
Can return either the complete specification for a material type or a specific property.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`material_name`      | The name of the material to look up in the masonry_specs structure.
`property`           | Optional. Specific property index to retrieve (uses constants like MATERIAL_DENSITY).

**Returns:** 

If property is defined, returns the specific property value for the material.
If property is not defined, returns the complete specification structure for the material.

**Example 1:** 

    include <_materials/masonry.scad>
    brick_density = masonrySpecs("Brick", MATERIAL_DENSITY);
    brick_specs = masonrySpecs("Brick");

<br clear="all" /><br/>

---

