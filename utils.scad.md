# LibFile: utils.scad

Utility core libraries

To use, add the following lines to the beginning of your file:

    include <Nervi/_core/utils.scad>

## File Contents

- [`dirAsName()`](#function-dirasname) – Converts a direction vector or constant to its string name.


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

