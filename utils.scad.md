# LibFile: utils.scad

Utility core libraries

To use, add the following lines to the beginning of your file:

    include <Nervi/_core/utils.scad>

## File Contents

- [`dirAsName()`](#function-dirasname) – Converts a direction vector or constant to its string name.
- [`booleanDiff()`](#module-booleandiff) – Performs a boolean difference with tagged geometry.
- [`anchorInfo()`](#function-anchorinfo) – Retrieves a property or sub-property from $attach\_anchor.


### Function: dirAsName()

**Synopsis:** Converts a direction vector or constant to its string name.

**Topics:** [Utilities](Topics#utilities), [Directions](Topics#directions), [Geometry](Topics#geometry)

**Description:** 

Takes a BOSL2 direction vector or constant (e.g., RIGHT, LEFT, FWD) and returns
its corresponding string name (e.g., "RIGHT", "LEFT", "FORWARD"). Returns
"Unknown" for unrecognized inputs. Useful for debugging, labeling, or
generating human-readable output in architectural models.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`dir`                | Direction vector or constant (e.g., RIGHT, [1,0,0]) [required].

---

### Module: booleanDiff()

**Synopsis:** Performs a boolean difference with tagged geometry.

**Topics:** [Geometry](Topics#geometry), [Boolean Operations](Topics#boolean-operations)

**Description:** 

Executes a boolean difference operation between tagged geometry, using BOSL2's
tagging system, for use with the space module. The 'keep' tagged geometry is
retained, while 'remove' tagged geometry is subtracted. Sets $multi_pass to true
to indicate a multi-pass operation for blocks executed once, such as in space
module's wall and opening configurations. Requires at least one child.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`remove`             | Tag for geometry to subtract [default: "remove"].
`keep`               | Tag for geometry to retain [default: "keep"].

**Context Variables:** 

Variables | Definition
--------- | ----------
$multi_pass | Indicates multi-pass operation (set to true).

---

### Function: anchorInfo()

**Synopsis:** Retrieves a property or sub-property from $attach\_anchor.

**Topics:** [Data Structures](Topics#data-structures), [Geometry](Topics#geometry), [Metadata](Topics#metadata)

**Description:** 

Queries the global $attach_anchor structure to retrieve a specified property
or a sub-property within it. If only property is provided, returns its value
(e.g., a geometry path for "geom"). If sub_property is provided, treats the
property’s value as a struct and retrieves the sub_property value. Returns
undef if $attach_anchor, property, or sub_property is undefined or not found.
Used in structural modules like roofFrame to access contextual data such as
mask geometry or anchor metadata.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`property`           | Key to query in $attach_anchor (e.g., "geom").
`sub_property`       | Optional sub-key to query within property’s value [default: undef].

**Example 1:** 

    include <Nervi/_core/utils.scad>
    $attach_anchor = [["geom", circle(100)], ["meta", [["type", "roof"]]]];
    geom = anchorInfo("geom"); // Returns square(100, center=true)
    type = anchorInfo("meta", "type"); // Returns "roof"

<br clear="all" /><br/>

---

