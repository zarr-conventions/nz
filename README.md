# NZ-1.0 NetCDF - Zarr Convention

- **UUID**: d0a980b5-c644-4dcc-85a1-283799a58f40
- **Name**: NZ-1.0
- **Schema URL**: "https://raw.githubusercontent.com/zarr-conventions/nz/refs/tags/v0.1/schema.json"
- **Spec URL**: "https://github.com/zarr-conventions/nz/blob/v0.1/README.md"
- **Scope**: Array, Group
- **Extension Maturity Classification**: Proposal
- **Owner**: @dblodgett-usgs

## Description

NZ (NetCDF Zarr convention) is a Zarr convention that defines a structural interoperability layer for array-oriented scientific data on top of the [Zarr v3 specification](https://zarr-specs.readthedocs.io/en/latest/v3/core/v3.0.html). It serves the same structural role for the Zarr ecosystem that the [NetCDF Users Guide (NUG)](https://docs.unidata.ucar.edu/nug/current/) serves for netCDF: it defines a shared vocabulary of structural concepts, a typed data model, naming rules, and a small set of reserved attributes that domain conventions can be written against without modification.

The primary design goal is to allow existing domain conventions — in particular the [CF Metadata Conventions](https://cfconventions.org/) — to be applied to Zarr v3 datasets by replacing the NUG as the underlying structural reference, **with no changes required to the domain convention itself.**

NZ is not a geospatial convention, not a CF extension, and not a replacement for the Zarr v3 specification. It is the structural layer between the format specification and domain conventions.

All properties use standard attribute names (not namespaced) and are placed at the root `attributes` level following the [Zarr Conventions Specification](https://github.com/zarr-conventions/zarr-conventions-spec).

> This document proposes NZ-1.0 as a Zarr convention. The keywords **MUST**, **MUST NOT**,
> **REQUIRED**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT**, **RECOMMENDED**, **MAY**,
> and **OPTIONAL** in this document are to be interpreted as described in
> [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).
>
> All normative text is marked with the label **\[NZ addition\]** where it adds constraints
> above the [Zarr v3 specification](https://zarr-specs.readthedocs.io/en/latest/v3/core/v3.0.html).
> All other content is either a restatement of v3 content for clarity or informative.

- Examples:
  - [Root group (minimal)](examples/root_group.json)
  - [Basic array](examples/array_basic.json)
  - [Array with \_FillValue](examples/array_fillvalue.json)
  - [Root group with CF-1.12](examples/root_group_cf.json)
  - [Root group with the netCDF `Conventions` spelling](examples/root_group_netcdf_conventions.json)
  - [Dimension coordinate array](examples/dimension_coordinate.json)

## Contents

- [Description](#description) — What NZ is and the role it plays between Zarr v3 and domain conventions like CF.
- [Motivation](#motivation) — Why a structural interoperability layer is needed, and how NZ relates to Zarr v3, Zarr v2, and domain conventions.
- [Convention Registration](#convention-registration) — The `zarr_conventions` registry entry for NZ-1.0.
- [Applicable To](#applicable-to) — Which Zarr hierarchy node types (Group, Array) the convention applies to.
- [Convention Declaration](#convention-declaration) — How a dataset declares NZ compliance via the `conventions` attribute.
- [Data Model](#data-model) — Structural concepts (store, hierarchy, node, group, array, dimension, dimension coordinate array, auxiliary array, scalar array).
- [Type System](#type-system) — Required array data types, JSON-to-NZ attribute type mapping, and `_FillValue` semantics.
- [Properties](#properties) — Reserved attribute names and structural requirements for root groups and arrays.
- [Naming Rules](#naming-rules) — Allowed characters and conventions for array, group, and attribute names.
- [Consolidated Metadata](#consolidated-metadata) — Recommendation to use consolidated metadata and consistency requirements.
- [Codec Interoperability (Informative)](#codec-interoperability-informative) — Recommended baseline and broadly supported Zarr v3 codecs for cross-implementation reading.
- [What This Convention Enables (Informative)](#what-this-convention-enables-informative) — Capabilities NZ provides to domain conventions, with a NUG-to-NZ mapping table.
- [Out of Scope (Informative)](#out-of-scope-informative) — Topics deliberately deferred to domain conventions (CRS, axis order, packing, unlimited dimensions, etc.).
- [Normative Summary](#normative-summary) — Concise checklist of all NZ-1.0 conformance requirements.
- [Appendix A: Differences from the Zarr v3 Specification](#appendix-a-differences-from-the-zarr-v3-specification) — Table of constraints NZ adds above Zarr v3.
- [Appendix B: Differences from the NetCDF Users Guide](#appendix-b-differences-from-the-netcdf-users-guide) — Table comparing NUG concepts to their NZ equivalents.
- [Known Implementations](#known-implementations) — Current implementation status, compatible tools, and resources.
- [Acknowledgements](#acknowledgements) — Template lineage and development credits.

## Motivation

- **Interoperability layer gap**: Domain conventions for scientific array data (like CF) are written against a format specification that provides structural primitives — named dimensions, typed variables, typed attributes, named coordinate systems. The Zarr v3 specification defines a capable storage model but deliberately leaves these structural refinements to conventions. NZ fills that gap.
- **Domain convention adoption**: By providing NUG-equivalent structural concepts, NZ allows domain conventions written against the NUG — such as CF — to be applied to Zarr using a simple reference substitution (NUG → NZ), without waiting for geospatial convention debates to resolve.
- **Stable foundation for domain conventions**: GeoZarr, OME-NGFF, and related conventions can build on NZ rather than independently re-solving the same structural problems.
- **Implementation convergence**: Implementations can converge on shared structural behavior before domain-level semantics are fully standardized.

### Separation of Concerns

NZ is explicitly scoped to the structural interoperability layer. The following are **out of scope** and left to conventions that build on NZ:

- Coordinate reference systems and geospatial metadata
- Standard names, units vocabularies, and physical quantity identification
- Coordinate types (latitude, longitude, time, vertical) and their encoding
- Cell methods, bounds variables, and climatological statistics
- Discrete sampling geometries and feature types
- Multi-scale, tiled, or pyramidal data structures
- Any other domain-specific semantic content

**This scoping is intentional and load-bearing.** The geospatial and Earth science communities are actively debating CRS encoding, axis order, coordinate role identification, and related questions. NZ does not enter those debates. It provides the structural floor on which they can be settled independently.

### Relationship to the Zarr v3 Specification

NZ adds normative constraints and definitions above the Zarr v3 specification. It does not modify or contradict the Zarr v3 spec. Every valid NZ dataset is a valid Zarr v3 dataset. Implementations that support Zarr v3 can read NZ datasets; they will simply not enforce the additional constraints defined here.

### Relationship to Zarr v2

NZ is defined against Zarr v3, but its structural concepts have direct analogues in Zarr v2 datasets. Many v2 datasets already follow the patterns NZ formalizes: xarray writes dimension names via the `_ARRAY_DIMENSIONS` attribute in `.zattrs`, and `_FillValue` and `conventions` are widely used. A Zarr v2 dataset that follows these existing practices is structurally equivalent to an NZ dataset, differing only in the metadata container (`.zattrs` / `.zarray` vs unified `zarr.json`) and the dimension name mechanism (`_ARRAY_DIMENSIONS` attribute vs `dimension_names` field). NZ does not define a v2 profile, but implementations that support both format versions MAY apply NZ structural semantics to v2 datasets that use these established patterns.

### Relationship to Domain Conventions

A domain convention is a document that specifies semantics for datasets built on a structural interoperability layer. The CF Metadata Conventions are the primary domain convention this document is designed to support. NZ provides to a CF-Zarr profile exactly what the NUG provides to CF-netCDF.

Domain conventions built on NZ MUST declare compliance using the `conventions` attribute defined in [Convention Declaration](#convention-declaration). They MAY add constraints above NZ but MUST NOT contradict it. For backward compatibility, software that supports NetCDF in Zarr are encouraged to try to support data that do not declare compliance with NZ conventions but do adhere to its assumptions.

The ordering is: Zarr v3 spec → NZ → domain conventions (CF, GeoZarr, etc.).

## Convention Registration

NZ-1.0 is registered in the [zarr-conventions-spec](https://github.com/zarr-conventions/zarr-conventions-spec) framework with the convention metadata object below. A dataset MAY carry this object in a `zarr_conventions` array on its root group. The entry is optional. One entry on the root group applies to every array in the hierarchy, so arrays do not need to repeat it.

```json
{
  "zarr_conventions": [
    {
      "schema_url": "https://raw.githubusercontent.com/zarr-conventions/nz/refs/tags/v0.1/schema.json",
      "spec_url": "https://github.com/zarr-conventions/nz/blob/v0.1/README.md",
      "uuid": "d0a980b5-c644-4dcc-85a1-283799a58f40",
      "name": "NZ-1.0",
      "description": "Structural interoperability layer for scientific array conventions on Zarr v3"
    }
  ]
}
```

## Applicable To

This convention can be used with these parts of the Zarr hierarchy:

- [x] Group
- [x] Array

## Convention Declaration

A dataset is an NZ dataset if its root group `zarr.json` contains `"NZ-1.0"` in its `conventions` attribute:

```json
{
  "zarr_format": 3,
  "node_type": "group",
  "attributes": {
    "conventions": "NZ-1.0"
  }
}
```

A dataset conforming to multiple conventions lists them space-separated, ordered from most general to most specific:

```json
{
  "zarr_format": 3,
  "node_type": "group",
  "attributes": {
    "conventions": "NZ-1.0 CF-1.12"
  }
}
```

Convention identifiers are matched without regard to case. New datasets SHOULD use the lowercase `conventions` attribute. The `Conventions` attribute (capital C), used in the NUG, is equally valid in an NZ dataset and MUST be treated as equivalent to `conventions` during reading — datasets produced by netCDF toolchains conform without renaming the attribute. When both attributes are present, the dataset is an NZ dataset if either one contains `"NZ-1.0"`.

> **Note:** NZ uses the `conventions` string attribute at the root group level for declaration. This is consistent with the NUG `Conventions` attribute pattern and with the `Conventions` attribute that datasets converted from netCDF already carry. Tools such as xarray pass that attribute through unchanged; they do not write a declaration of their own. Datasets conforming to the [zarr-conventions-spec](https://github.com/zarr-conventions/zarr-conventions-spec) framework MAY additionally include a `zarr_conventions` entry per that framework, placed on the root group as described in [Convention Registration](#convention-registration).

## Data Model

This section defines the structural concepts that domain conventions may reference normatively. Each concept is defined in terms of Zarr v3 `zarr.json` objects.

### Store and Hierarchy

A _store_ is any Zarr v3 key-value backend. A _hierarchy_ is the tree of nodes accessible from a root path in a store. These terms are as defined in the Zarr v3 specification.

### Node

A _node_ is either a group or an array, identified by the `zarr.json` at its path in the store. Every node has a `node_type` field in its `zarr.json` that is either `"group"` or `"array"`.

### Group

A _group_ is a node with `"node_type": "group"`. Groups may contain child groups and arrays. The _root group_ is the group at the root of the hierarchy. Group membership is determined by the key structure of the store: a node at path `P/child/zarr.json` is a direct child of the group at path `P/zarr.json`.

### Array

An _array_ is a node with `"node_type": "array"`. An array has a shape, a data type, a chunk grid, a codec pipeline, a fill value, and optionally dimension names and attributes, all carried in its `zarr.json`.

**\[NZ addition\]** In an NZ dataset, every array MUST have a fully populated `dimension_names` field. The `dimension_names` array MUST have the same length as `shape`. No entry in `dimension_names` may be `null` or the empty string `""`. The Zarr v3 specification makes `dimension_names` optional; NZ requires it.

Example of a minimal compliant array `zarr.json`:

```json
{
  "zarr_format": 3,
  "node_type": "array",
  "shape": [8760, 721, 1440],
  "data_type": "float32",
  "dimension_names": ["time", "lat", "lon"],
  "chunk_grid": {
    "name": "regular",
    "configuration": { "chunk_shape": [100, 121, 240] }
  },
  "chunk_key_encoding": {
    "name": "default",
    "configuration": { "separator": "/" }
  },
  "fill_value": "NaN",
  "codecs": [
    { "name": "bytes", "configuration": { "endian": "little" } },
    { "name": "zstd", "configuration": { "level": 5 } }
  ],
  "attributes": {}
}
```

### Dimension

A _dimension_ is an axis of an array, identified by its position in `shape` and its corresponding label in `dimension_names`.

**\[NZ addition\]** Within a group, all arrays that share a dimension label MUST have the same length along that axis. This is the _shared dimension constraint_. It is the Zarr-convention equivalent of the NUG's shared named dimension: a dimension label within a group is not merely a name, it is a constraint on co-extent. Domain conventions may rely on this constraint to define co-location of arrays.

**\[NZ addition\]** Dimension labels are scoped to the group containing the array. The same label used in different groups has no required relationship between groups unless a domain convention specifies otherwise.

### Dimension Coordinate Array

**\[NZ addition\]** A _dimension coordinate array_ is an array satisfying all of the following:

- It is contained in the same group as the array whose dimension it describes
- Its `dimension_names` contains exactly one entry
- That entry matches the array's own name within its group
- Its values are distinct and typically monotonic (nz does not require monatonic in support of unordered identifiers)

Dimension coordinate array identification is structural. No additional attribute is required. This reproduces the NUG coordinate variable concept in Zarr v3 terms: the identification falls out of naming and shape.

For example, an array named `lat` with `"dimension_names": ["lat"]` is a dimension coordinate array for the `lat` dimension in its group. An array named `lat` with `"dimension_names": ["y", "x"]` is not, regardless of its content.

### Auxiliary Array

An _auxiliary array_ is an array that provides coordinate or ancillary information for another array but does not satisfy the dimension coordinate array definition above. How auxiliary arrays are associated with data arrays — including the attribute names and syntax used to declare those relationships — is left to domain conventions (e.g., the `coordinates` attribute used by CF). NZ defines the concept but does not reserve any attribute names for it.

### Scalar Array

**\[NZ addition\]** A _scalar array_ is an array that holds exactly one value. It is encoded in Zarr v3 with `"shape": []` (no dimensions) and `"dimension_names": []`. Despite having no dimensions, a scalar array contains a single typed data value in its chunk store. NZ requires implementations to support scalar arrays.

Scalar arrays are used as single-valued coordinate variables — for example, to represent a single pressure level or forecast time without introducing a size-one dimension. They are not a substitute for attributes: a scalar array is a first-class array node with a declared `data_type` and coordinate semantics, not JSON metadata. A naive Zarr v3 reader will read scalar arrays without error.

## Type System

Array data types are as defined in the Zarr v3 specification. Attribute values use JSON types with the default mapping defined below. Domain conventions are responsible for defining attribute-precision rules when required; NZ does not provide a general attribute type annotation mechanism.

### Array Data Types

Array data types are as defined in the Zarr v3 specification. The following names are used throughout this document:

`bool`, `int8`, `uint8`, `int16`, `uint16`, `int32`, `uint32`, `int64`, `uint64`, `float32`, `float64`, `complex64`, `complex128`

**\[NZ addition\]** Implementations of NZ MUST support the data types listed above for array `data_type` values and for the typed interpretation of `_FillValue`. These are the numeric and boolean data types defined in the [Zarr v3 specification](https://zarr-specs.readthedocs.io/en/latest/v3/core/v3.0.html) core. An NZ dataset MUST NOT require any data type outside this set for conformance, and a conforming reader MUST be able to decode any array whose `data_type` is drawn from this set.

Implementations MAY support additional data types defined in [zarr-extensions](https://github.com/zarr-developers/zarr-extensions), including but not limited to `string`, `bfloat16`, and structured types. Datasets that use extension data types remain valid NZ datasets, but readers that do not implement the relevant extension are not required to decode them.

When an NZ dataset requires string-valued array data, it SHOULD use the `string` data type defined in [zarr-extensions](https://github.com/zarr-developers/zarr-extensions/tree/main/data-types/string). String values are Unicode and are encoded as UTF-8 in the underlying storage, consistent with JSON's handling of string attribute values. This requirement is scoped to array data: string-valued attributes are JSON strings and inherit JSON's UTF-8 encoding directly, with no NZ-specific constraint beyond the Zarr v3 specification.

> **Note:** The `string` data type is currently a Zarr extension rather than a core type, which is why NZ states this as a SHOULD. As the extension matures and implementation support converges, a future NZ revision may promote it to a MUST for string-valued array data.

### Attribute Value Types

Default type mapping from JSON attribute values to NZ types:

| JSON value type       | NZ default type           |
| --------------------- | --------------------------- |
| string                | `string`                    |
| boolean               | `bool`                      |
| integer number        | `int64`                     |
| floating-point number | `float64`                   |
| array of integers     | `int64[]`                   |
| array of floats       | `float64[]`                 |
| array of strings      | `string[]`                  |
| object                | untyped structured metadata |

Homogeneity is required within JSON arrays used as attribute values. A JSON array containing mixed numeric and string values is not a valid NZ attribute value.

> **Float64 attribute serialization:** Zarr v3 attributes are encoded as JSON, which represents numeric values as decimal strings. For `float64` attribute values, the decimal representation must carry sufficient precision to recover the original binary value exactly on read. IEEE 754 double-precision values require at least 17 significant decimal digits to guarantee exact round-trip; fewer digits may introduce ULP-level drift.
>
> Implementations writing `float64` attributes — including CF grid mapping parameters (`semi_major_axis`, `inverse_flattening`, `standard_parallel`, and similar), `_FillValue` on `float64` variables, and any other double-typed values — SHOULD serialize with at least 17 significant decimal digits. Python's `json.dumps` and zarr-python produce conforming output by default via David Gay's algorithm; implementers in other languages should verify their JSON encoder's float precision.
>
> This guidance applies to serialization only. Readers interpret JSON numbers according to the type inherited from the variable's `data_type` or from the CF construct's definition.

### The `_FillValue` Attribute

**\[NZ addition\]** The attribute name `_FillValue` is reserved as the _semantic missing data indicator_. It is distinct from the storage-level `fill_value` field in `zarr.json`, which specifies the value used to initialize unwritten chunks.

When `_FillValue` is present in an array's attributes, convention-aware readers MUST treat values equal to `_FillValue` as missing data, regardless of the storage `fill_value`. When both are present and differ, `_FillValue` governs masking semantics. The type of `_FillValue` is the array's `data_type`.

This decoupling is necessary because Zarr's storage `fill_value` serves a different purpose (chunk initialization) than the semantic use of `_FillValue` for missing data masking. In netCDF, these happen to be the same mechanism; in Zarr, they are independent. NZ preserves the NUG's masking semantics by defining `_FillValue` as an attribute with clear precedence over the storage-level field.

## Properties

NZ uses standard (non-namespaced) attribute names. Only attributes that define or support the structural interoperability layer are reserved here. All domain-level attributes — including those defined by CF (e.g., `units`, `long_name`, `scale_factor`, `add_offset`, `coordinates`, `valid_range`) — are left to domain conventions and are not reserved by NZ.

### Root Group Attributes

| Attribute                         | Type   | Obligation | Semantics                                                         |
| --------------------------------- | ------ | ---------- | ----------------------------------------------------------------- |
| `conventions` (or `Conventions`)  | string | MUST       | Space-separated convention identifiers; MUST include `"NZ-1.0"`   |
| `zarr_conventions`                | array  | MAY        | Convention metadata objects; see [Convention Registration](#convention-registration) |

### Array Attributes

| Attribute    | Type                                                         | Obligation | Semantics                       |
| ------------ | ------------------------------------------------------------ | ---------- | ------------------------------- |
| `_FillValue` | (see [The \_FillValue Attribute](#the-_fillvalue-attribute)) | MAY        | Semantic missing data indicator |

### Array Structural Requirements

**\[NZ addition\]** The following structural requirements apply to all arrays in an NZ dataset:

| Field                       | Location         | Requirement                                                                    |
| --------------------------- | ---------------- | ------------------------------------------------------------------------------ |
| `dimension_names`           | `zarr.json` root | MUST be present; MUST have same length as `shape`; no `null` or `""` entries   |
| shared dimension constraint | within group     | All arrays sharing a dimension label MUST have the same length along that axis |

### Schema Scope

The [JSON Schema](schema.json) for this convention validates one `zarr.json` document at a time: the root group of an NZ dataset, or an array. It is not meant for child groups, which carry no NZ requirement of their own and would fail the root group's declaration check. Two requirements involve more than one field or more than one document and are outside what the schema checks: that `dimension_names` has the same length as `shape`, and the shared dimension constraint.

## Naming Rules

Names of arrays, groups, and attributes in NZ datasets:

- SHOULD begin with a letter (`A`–`Z`, `a`–`z`)
- SHOULD consist of letters, digits, and underscores
- MUST NOT be zero-length
- MUST NOT contain the path separator `/`
- MUST NOT contain Unicode control characters
- MUST NOT have trailing space characters
- Are case-sensitive, but names that differ only by case SHOULD be avoided
- MAY contain period (`.`) or hyphen (`-`), but these are discouraged in names intended to be referenced in attribute values

The MUST-level constraints match those the NUG places on netCDF names (see "Names" in the [NetCDF Users Guide](https://docs.unidata.ucar.edu/nug/current/)), so that a name that is legal under NZ is also legal under the NUG. Names beginning with an underscore are reserved for system use, as in the NUG; `_FillValue` is NZ's use of that reservation.

These rules ensure that NZ names can be used unambiguously in domain convention attribute values (which reference array names as strings), in CDL text representations, and in URL path components.

## Consolidated Metadata

NZ RECOMMENDS the use of consolidated metadata for datasets served from object storage. When consolidated metadata is present, its content MUST be consistent with the individual `zarr.json` objects it summarizes. Convention-aware readers SHOULD prefer consolidated metadata when available.

Consolidated metadata in Zarr v3 is implemented by zarr-python and proposed for formal standardization in [zarr-specs #309](https://github.com/zarr-developers/zarr-specs/issues/309). NZ adopts the zarr-python convention pending that standardization: consolidated metadata is stored in the root group `zarr.json` under the `consolidated_metadata` key. When zarr-specs #309 is finalized, this section will be updated to cite the formal specification.

## Codec Interoperability (Informative)

NZ does not normatively constrain the Zarr v3 codec pipeline used by arrays in a dataset. Codec selection is an encoding concern, parallel to the role HDF5 filters play for netCDF-4: the NUG does not enumerate required HDF5 filters, and NZ does not enumerate required Zarr codecs. This section is informative. It identifies a baseline of codecs that are broadly available across Zarr v3 implementations, so producers writing NZ datasets intended for cross-implementation use have a clear default to fall back to.

### Recommended Baseline

The following codec configuration is RECOMMENDED for datasets intended to be readable across the widest range of Zarr v3 implementations: the `bytes` serializer (required by Zarr v3 for all numeric arrays), the `zstd` compressor, and the `sharding_indexed` codec when chunk-per-object counts would otherwise become unwieldy. This combination is the default produced by zarr-python and is implemented by zarr-js and zarrs (Rust). A dataset written with this pipeline is expected to be decodable by any conforming Zarr v3 implementation without additional codec installation.

### Broadly Supported Codecs

The following codecs are implemented across multiple Zarr v3 libraries and are reasonable choices for NZ datasets where the recommended baseline is not appropriate:

| Codec              | Role       | Notes                                                       |
| ------------------ | ---------- | ----------------------------------------------------------- |
| `bytes`            | Serializer | Required for numeric arrays in Zarr v3                      |
| `zstd`             | Compressor | Recommended default; broad support                          |
| `gzip`             | Compressor | Universally available; lower compression ratio than zstd    |
| `blosc`            | Compressor | Meta-compressor with multiple internal codecs               |
| `sharding_indexed` | Chunk grid | Core Zarr v3 feature for managing chunk-per-object counts   |

### Sharding

Sharding is implemented as a codec (`sharding_indexed`) but is structurally part of the Zarr v3 chunk grid model. NZ treats sharding as a first-class part of the recommended baseline rather than as an optional compressor. Producers writing datasets with very large chunk counts SHOULD use sharding to keep the number of stored objects manageable, and conforming readers SHOULD support `sharding_indexed`.

### Out of Scope

Lossy codecs, domain-specific compressors (such as those used in geospatial imagery), and experimental codecs are out of scope for this section. Datasets using such codecs remain valid NZ datasets if they meet the structural requirements, but their cross-implementation readability is not addressed here. A future NZ revision or a downstream domain convention MAY define a profile that normatively constrains the codec pipeline for a specific community's interoperability requirements.

## What This Convention Enables (Informative)

A domain convention written against NZ has access to:

- **Named, constrained dimensions.** The shared dimension constraint means that dimension labels within a group carry co-extent guarantees, enabling domain conventions to define co-location of arrays using the same semantics as netCDF.
- **Dimension coordinate arrays.** Identified structurally, without any additional attribute, exactly as coordinate variables are identified in the NUG.
- **Typed attributes.** Array data types are declared via Zarr v3 `data_type`. Attribute values use JSON types; domain conventions MAY define precision rules for specific attributes when needed.
- **Semantic fill values.** `_FillValue` decoupled from the storage `fill_value`, preserving the NUG's masking semantics independently of Zarr's chunk initialization behavior.
- **Auxiliary arrays.** The auxiliary array concept is defined structurally, enabling domain conventions to build their own coordinate association mechanisms (e.g., the `coordinates` attribute) on top of NZ.

### NUG to NZ Mapping Table

The existing CF conventions document can be applied to NZ datasets by substituting NZ structural concepts for their NUG equivalents:

| NUG concept                     | NZ equivalent                                                      |
| ------------------------------- | ------------------------------------------------------------------ |
| netCDF file                     | Zarr v3 hierarchy                                                  |
| dimension                       | dimension label in `dimension_names` + shared dimension constraint |
| variable                        | array                                                              |
| coordinate variable             | dimension coordinate array                                         |
| global attribute                | root group attribute                                               |
| variable attribute              | array attribute                                                    |
| typed attribute                 | attribute (JSON type; precision rules left to domain conventions)  |
| `_FillValue` variable attribute | `_FillValue` array attribute                                       |
| `Conventions` global attribute  | `conventions` root group attribute                                 |

No changes to the CF conventions document are required to use CF semantics with NZ datasets. A CF-Zarr profile document citing NZ performs the mapping above and declares compliance with both.

## Out of Scope (Informative)

The following topics are explicitly deferred to conventions built on NZ. They are active areas of community work in the CF, GeoZarr, and Zarr communities and are not ready for standardization at the structural interoperability layer.

**Coordinate reference systems.** How CRS information is encoded — whether via CF `grid_mapping`, GeoZarr `proj:` attributes, WKT2, PROJJSON, or other mechanisms — is a GeoZarr and CF community question. NZ reserves no CRS-related attribute names and takes no position on encoding.

**Axis order.** The relationship between the order of entries in `dimension_names` and the axis order expressed in a CRS definition is an open problem with known silent failure modes. NZ does not address it.

**Coordinate role identification beyond dimension coordinate arrays.** Whether an array is a latitude coordinate, a time coordinate, or a vertical coordinate is determined by domain conventions through mechanisms such as standard names, units, and axis attributes. NZ identifies only dimension coordinate arrays structurally; all further coordinate semantics are left to domain conventions.

**Auxiliary coordinate association.** How auxiliary arrays are linked to data arrays (e.g., the `coordinates` attribute) is a domain convention concern. NZ defines the auxiliary array concept but does not reserve attribute names for declaring those relationships.

**Data description attributes.** Attribute names for units, long names, valid ranges, packing parameters (scale_factor, add_offset), and similar descriptive metadata are defined by domain conventions such as CF, not by NZ.

> **Packing:** A `scale-offset` codec extension is under development ([zarr-extensions #43](https://github.com/zarr-developers/zarr-extensions/pull/43)) that performs scale-offset transformations in the Zarr v3 codec pipeline with typed configuration. Writers SHOULD prefer this codec over `scale_factor`/`add_offset` attributes when it is available. Readers encountering `scale_factor` and `add_offset` attributes on arrays without an equivalent codec SHOULD apply the transformation at decode time by inserting the equivalent codec into the pipeline. Domain conventions that define `scale_factor`/`add_offset` semantics remain authoritative.

**Unlimited dimensions.** The NUG supports unlimited dimensions for record-oriented appending. Zarr has no equivalent concept. NZ does not define one.

**User-defined types.** Enumerated, opaque, variable-length, and compound types from the netCDF-4 enhanced data model have no Zarr v3 equivalents. NZ does not address them.

**Aggregation and virtual datasets.** Kerchunk, Icechunk, and related virtual store approaches are out of scope.

**Inter-group dimension relationships.** NZ scopes the shared dimension constraint to within a group. Whether dimension labels carry meaning across group boundaries is left to domain conventions.

## Normative Summary

An NZ-1.0 compliant dataset:

1. Is a valid Zarr v3 dataset.
2. Has `"NZ-1.0"` in the `conventions` attribute (or `Conventions`) of its root group `zarr.json`.
3. Has fully populated `dimension_names` (no `null` or empty-string entries) in every array `zarr.json`.
4. Satisfies the shared dimension constraint: within any group, all arrays sharing a dimension label have the same length along that axis.
5. Uses `_FillValue` in array attributes (when present) as the semantic missing data indicator, distinct from the storage `fill_value`.
6. Uses reserved attribute names only as defined in [Properties](#properties).
7. Uses array, group, and attribute names satisfying the MUST-level constraints in [Naming Rules](#naming-rules).

## Appendix A: Differences from the Zarr v3 Specification

| Topic                       | Zarr v3 spec                    | NZ-1.0                                                  |
| --------------------------- | ------------------------------- | --------------------------------------------------------- |
| `dimension_names`           | Optional; entries may be `null` | Required; all entries must be non-null, non-empty strings |
| Shared dimension constraint | Not defined                     | Required within groups                                    |
| Dimension coordinate array  | Not defined                     | Defined structurally                                      |
| Attribute type system       | JSON types only                 | JSON types; domain conventions define precision rules     |
| `_FillValue` semantics      | Not defined                     | Defined, decoupled from `fill_value`                      |
| Reserved attribute names    | Not defined                     | Defined in [Properties](#properties)                      |
| Required data types | Not defined | Twelve core numeric types MUST be supported; extension types MAY be supported |

## Appendix B: Differences from the NetCDF Users Guide

| Topic                   | NUG (netCDF)                                                       | NZ-1.0                                                                                         |
| ----------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| Dimension definition    | Declared, named, and sized; shared by structural reference in file | Label in `dimension_names`; co-extent enforced by shared dimension constraint                    |
| Coordinate variable     | 1D variable whose name matches a dimension name                    | Array whose `dimension_names` entry matches its own name                                         |
| Attribute type          | Declared NC type (`NC_FLOAT`, `NC_DOUBLE`, etc.)                   | JSON type; domain conventions MAY define precision rules                                         |
| `Conventions` attribute | Root-level string, capital C                                       | `conventions` root group attribute preferred; `Conventions` equally valid                        |
| Unlimited dimension     | Supported                                                          | Not defined (out of scope)                                                                       |
| User-defined types      | Supported in netCDF-4                                              | Not defined (out of scope)                                                                       |
| File identification     | `.nc` suffix                                                       | `"zarr_format": 3` in root `zarr.json`                                                           |

## Known Implementations

This section helps potential implementers assess the convention's maturity and adoption, and provides a way for the community to collaborate on future revisions.

### Libraries and Tools

_No implementations yet. This convention is in the Proposal stage._

The following tools already use patterns compatible with NZ:

- **[netCDF-C (NCZarr)](https://docs.unidata.ucar.edu/netcdf-c/current/nczarr_head.html)** — C library for netCDF data access. NCZarr uses compatible dimension-naming and fill-value patterns when reading/writing Zarr.
- **[xarray](https://github.com/pydata/xarray)** — Python library for labeled multi-dimensional arrays. Writes fully populated `dimension_names` on Zarr v3 and `_ARRAY_DIMENSIONS` on Zarr v2. On v3 it writes an explicit `_FillValue` attribute for masking, distinct from the storage `fill_value`, matching NZ's `_FillValue` semantics. It does not currently emit a convention declaration. See [xarray's Zarr encoding specification](https://docs.xarray.dev/en/stable/internals/zarr-encoding-spec.html).
- **[netCDF-Java](https://github.com/Unidata/netcdf-java)** — Java library for scientific data access. Implements NUG semantics that NZ is designed to parallel.

### Datasets Using This Convention

_No datasets yet. Community contributions welcome._

### Resources

- [zarr-conventions discussions](https://github.com/orgs/zarr-conventions/discussions) — Community forum for convention development
- [CF Metadata Conventions](https://cfconventions.org/) — Primary domain convention this spec supports
- [Zarr v3 Specification](https://zarr-specs.readthedocs.io/en/latest/v3/core/v3.0.html) — Underlying format specification
- [NetCDF Users Guide](https://docs.unidata.ucar.edu/nug/current/) — The structural reference NZ parallels

_If you implement or use this convention, please add your implementation to this list by submitting a pull request._

## Acknowledgements

This convention specification is based on the [zarr-conventions template](https://github.com/zarr-conventions/template), which is itself based on the [STAC extensions template](https://github.com/stac-extensions/template/blob/main/README.md). The structural concepts are derived from the [NetCDF Users Guide](https://docs.unidata.ucar.edu/nug/current/) and adapted for the Zarr v3 data model.

This convention document was originally developed with assistance from Claude Opus 4.6. The [CONTEXT.md](CONTEXT.md) included as an ancillary file provides traceability to key references and decisions that were used in the process.