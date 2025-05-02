# LibFile: metadata.scad

Metadata handling library for managing and displaying object properties.

To use, add the following lines to the beginning of your file:

    include <Nervi/_core/metadata.scad>

## File Contents

1. [Section: Constants](#section-constants)
    - [`metaSpec()`](#function-metaspec) – Retrieves metadata specification for a given property.
    - [`materialSpecs()`](#function-materialspecs) – Defines a material specification with properties like price and quantity.
    - [`retrieveInfo()`](#function-retrieveinfo) – Gathers metadata with specifications.
    - [`formatInfo()`](#function-formatinfo) – Formats metadata lines for display.
    - [`findMeta()`](#function-findmeta) – Finds a metadata entry by field name.
    - [`findMetaValue()`](#function-findmetavalue) – Retrieves the value of a metadata field.
    - [`info()`](#module-info) – Displays formatted metadata information.
    - [`printData()`](#module-printdata) – Prints a formatted data block.
    - [`parseMetricUnit()`](#function-parsemetricunit) – Parses a string to extract metric and unit components.


## Section: Constants

Predefined metadata specifications for common properties.

### Function: metaSpec()

**Synopsis:** Retrieves metadata specification for a given property.

**Topics:** [Metadata](Topics#metadata), [Utilities](Topics#utilities)

**Description:** 

Returns the specification (label and unit) for a specified metadata property.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`property`           | The property key to look up (e.g., "volume").

**Example 1:** 

    include <Nervi/_core/metadata.scad>
    spec = metaSpec("volume");  // Returns ["Volume", "Kg"]

<br clear="all" /><br/>

---

### Function: materialSpecs()

**Synopsis:** Defines a material specification with properties like price and quantity.

**Topics:** [Materials](Topics#materials), [Cost Estimation](Topics#cost-estimation), [Architectural Modeling](Topics#architectural-modeling)

**Description:** 

Creates a material specification for use in architectural modeling, associating a material
name with properties such as unit price, quantity, total value, material type, and units.
This function is useful for defining materials in the context of the space module, such as
specifying concrete for walls or glass for windows in a masterSuite setup. Returns a list
with the material name and a sublist of properties, including calculated values like total
cost (price * quantity) when applicable.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`name`               | The name of the material (required).
`price`              | The unit price of the material (optional, must be a number if defined).
`qty`                | The quantity of the material (optional).
`type`               | The type of material (optional).
`units`              | The units of measurement (optional).

**Returns:** 

A list of the form [name, [properties]], where properties include key-value pairs like
["unit_price", price], ["qty", qty], ["value", price * qty], ["material", type], and
["units", units], depending on which parameters are defined.

---

### Function: retrieveInfo()

**Synopsis:** Gathers metadata with specifications.

**Topics:** [Metadata](Topics#metadata), [Utilities](Topics#utilities)

**Description:** 

Retrieves metadata from $meta, pairing each entry with its specification from meta_specs.

**Example 1:** 

    include <Nervi/_core/metadata.scad>
    $meta = [["volume", 5], ["weight", 2]];
    info = retrieveInfo();  // Returns [["Volume", 5, "Kg"], ["Weight", 2, "Kg"]]

<br clear="all" /><br/>

---

### Function: formatInfo()

**Synopsis:** Formats metadata lines for display.

**Topics:** [Metadata](Topics#metadata), [Text Formatting](Topics#text-formatting)

**Description:** 

Converts a list of metadata entries into formatted strings with aligned labels.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`lines`              | List of metadata entries, each as [label, value, unit].

**Example 1:** 

    include <Nervi/_core/metadata.scad>
    lines = [["Volume", 5, "Kg"], ["Weight", 2, "Kg"]];
    formatted = formatInfo(lines);  // Returns ["Volume         : 5 Kg", "Weight

<br clear="all" /><br/>

---

### Function: findMeta()

**Synopsis:** Finds a metadata entry by field name.

**Topics:** [Metadata](Topics#metadata), [Search](Topics#search)

**Description:** 

Searches the $meta special variable for an entry matching the given field.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`field`              | The field name to search for (e.g., "volume").

**Example 1:** 

    include <Nervi/_core/metadata.scad>
    $meta = [["volume", 5], ["weight", 2]];
    entry = findMeta("volume");  // Returns ["volume", 5]

<br clear="all" /><br/>

---

### Function: findMetaValue()

**Synopsis:** Retrieves the value of a metadata field.

**Topics:** [Metadata](Topics#metadata), [Search](Topics#search)

**Description:** 

Extracts the value associated with a field from $meta.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`field`              | The field name to retrieve (e.g., "volume").

**Example 1:** 

    include <Nervi/_core/metadata.scad>
    $meta = [["volume", 5], ["weight", 2]];
    value = findMetaValue("volume");  // Returns 5

<br clear="all" /><br/>

---

### Module: info()

**Synopsis:** Displays formatted metadata information.

**Topics:** [Metadata](Topics#metadata), [Display](Topics#display)

**Description:** 

Prints metadata from $meta in a neatly formatted block using retrieveInfo() and printData().

---

### Module: printData()

**Synopsis:** Prints a formatted data block.

**Topics:** [Text Formatting](Topics#text-formatting), [Display](Topics#display)

**Description:** 

Outputs a block of text with a centered title and data lines, framed by asterisks.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`title`              | The title of the block.
`data`               | List of strings to display.

---

### Function: parseMetricUnit()

**Synopsis:** Parses a string to extract metric and unit components.

**Topics:** [String](Topics#string), [Parsing](Topics#parsing), [Metadata](Topics#metadata)

**Usage:** 

- result = parseMetricUnit(str);

**Description:** 

Parses a string of the form "metric,unit" (e.g., "volume,l") to extract the metric name and unit.
If no comma is present (e.g., "volume"), returns the metric with an undefined unit.
Trims whitespace from both metric and unit. Returns undef for invalid input.

**Arguments:** 

<abbr title="These args can be used by position or by name.">By&nbsp;Position</abbr> | What it does
-------------------- | ------------
`str`                | Input string to parse (e.g., "volume,l", "volume"). No default

**Returns:** 

A list [metric, unit] (e.g., ["volume", "l"], ["volume", undef]), or undef if input is invalid.

**Example 1:** 

    include <Nervi/_core/metadata.scad>
    result = parseMetricUnit("volume,l"); // ["volume", "l"]
    result = parseMetricUnit("volume");   // ["volume", undef]
    result = parseMetricUnit("");         // undef

<br clear="all" /><br/>

---

