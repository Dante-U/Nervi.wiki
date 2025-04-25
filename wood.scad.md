# LibFile: wood.scad

Wood specs

To use, add the following lines to the beginning of your file:

    include <_materials/wood.scad>

## File Contents

- [`woodSpecs()`](#function-woodspecs) – Retrieves wood specifications by name and property.


### Function: woodSpecs()

**Synopsis:** Retrieves wood specifications by name and property.

**Topics:** [Materials](Topics#materials), [Wood Properties](Topics#wood-properties), [Construction](Topics#construction)

**Usage:** 

- specs = woodSpecs(wood_name, property);

**Description:** 

Provides access to wood specifications from the wood_specs structure by wood name.
Can return either the complete specification for a wood type or a specific property.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`wood_name`          | The name of the wood to look up in the wood_specs structure.
`property`           | Optional. Specific property index to retrieve (uses constants like WOOD_DENSITY).

**Returns:** 

If property is defined, returns the specific property value for the wood.
If property is not defined, returns the complete specification structure for the wood.

**Example 1:** 

    include <_materials/wood.scad>
    pine_density = woodSpecs("Pine", WOOD_DENSITY);
    oak_specs = woodSpecs("Oak");

<br clear="all" /><br/>

---

