# NZ Development Context

This document captures the design decisions, open questions, and key references for the
**NZ (NetCDF-Zarr)** convention. It is intended to orient contributors and
to resume working sessions without re-deriving settled conclusions. This content was 
generated to document and iterative development process using Claude Opus 4.6.

---

## What NZ Is

NZ is a Zarr convention that provides the same structural role for the Zarr ecosystem
that the format definition parts of the [NetCDF Users Guide (NUG)](https://docs.unidata.ucar.edu/nug/current/) provides
for netCDF. It defines the minimum set of constraints above the Zarr v3 spec — structural
vocabulary, a typed data model, naming rules, and reserved attributes — that allows domain
conventions (primarily CF) to operate on Zarr data without modification to those domain
conventions.

**The single most important framing:** NZ allows CF to be applied to Zarr by substituting
"NZ array" for "NUG variable" and "NZ hierarchy" for "netCDF file" throughout the CF
spec. No changes to CF are required.

---

## Key References

| Resource                              | URL                                                             | Role                                                           |
| ------------------------------------- | --------------------------------------------------------------- | -------------------------------------------------------------- |
| Zarr v3 specification                 | https://zarr-specs.readthedocs.io/en/latest/v3/core/v3.0.html   | Format spec NZ builds on                                     |
| zarr-conventions-spec                 | https://github.com/zarr-conventions/zarr-conventions-spec       | Framework NZ registers within                                |
| zarr-conventions org                  | https://github.com/zarr-conventions                             | Home for registered conventions                                |
| NetCDF Users Guide                    | https://docs.unidata.ucar.edu/nug/current/                      | Structural analogue NZ replaces                              |
| CF Metadata Conventions               | https://cfconventions.org/                                      | Primary domain convention NZ enables                         |
| NCZarr documentation                  | https://docs.unidata.ucar.edu/netcdf-c/current/nczarr_head.html | Unidata's existing netCDF-C Zarr backend; related but distinct |
| GeoZarr spec                          | https://github.com/zarr-developers/geozarr-spec                 | Higher-level convention; NZ is explicitly out of its scope   |
| CF conventions discussion #463        | https://github.com/orgs/cf-convention/discussions/463           | CF community thread that motivated NZ                        |
| zarr-developers discussion #76        | https://github.com/orgs/zarr-developers/discussions/76          | NZ proposal thread in zarr-developers                        |
| zarr-specs consolidated metadata #309 | https://github.com/zarr-developers/zarr-specs/issues/309        | Tracks formal standardization of consolidated metadata         |

---

## Settled Design Decisions

### Convention name and declaration

- Convention identifier is **`NZ-1.0`** (previously explored as `NZarr-1.0` and `NZUG-1.0`; settled).
- UUID: `d0a980b5-c644-4dcc-85a1-283799a58f40`. Repository home: `zarr-conventions/nz`.
- Declaration via `"conventions": "NZ-1.0"` in root group `attributes`. Space-separated
  for multi-convention datasets: `"conventions": "NZ-1.0 CF-1.12"`.
- `conventions` is preferred for new datasets. `Conventions` (capital C, NUG legacy) is
  equally valid in a conforming dataset and is treated as equivalent during reading. The
  schema accepts either.
- A `zarr_conventions` CMO entry in a **dataset** (per zarr-conventions-spec framework) is
  optional but recommended. The spec's Convention Declaration note correctly says datasets
  "MAY additionally include" this entry.
- The spec's "Convention Registration" section shows the CMO object that registers **the
  convention itself** in the zarr-conventions framework — a one-time act by the convention
  author, not a per-dataset requirement. These are two different things and should not be
  confused. The Convention Registration prose says a dataset MAY carry the entry; it does
  not impose a MUST on datasets, and the schema does not require the entry on any node.
- When a dataset carries the `zarr_conventions` entry, it goes on the root group and applies
  to every array below it. Arrays do not repeat it.
- The schema validates one `zarr.json` at a time and cannot tell a root group from a child
  group. Its group branch describes the root group; child groups are outside its scope.

### Zarr v3 as baseline

NZ is written against **Zarr v3**, not v2. Key v3 features that motivated this:

- `dimension_names` is a first-class field in `zarr.json` (promoted from xarray's
  `_ARRAY_DIMENSIONS` attribute convention).
- `fill_value` is structurally distinct from user attributes, enabling clean separation
  from `_FillValue`.
- Unified `zarr.json` per node replaces v2's `.zgroup`/`.zarray`/`.zattrs` triplets.

### Normative additions above Zarr v3

Each addition was verified to be **safely ignorable** by a naive Zarr v3 reader — the data
remains readable; only interpretation is affected.

| Addition                        | Description                                                                                                                    | Safely ignorable?                                          |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------- |
| `dimension_names` required      | Every array MUST have fully populated `dimension_names` (no null/empty entries)                                                | ✅ Producer constraint only                                |
| Shared dimension constraint     | Within a group, arrays sharing a dimension label MUST have the same length along that axis                                     | ✅ Producer constraint only                                |
| Dimension coordinate definition | Structural identification: 1D array whose `dimension_names` entry matches its own name and whose values are strictly monotonic | ✅ Interpretive only                                       |
| `_FillValue` semantics          | Semantic missing data indicator, decoupled from storage `fill_value`                                                           | ✅ Ignoring means no masking, not a read failure           |
| Reserved attribute names        | Root group and array attribute names reserved with defined semantics                                                           | ✅ Seen as opaque key-value pairs by naive readers         |

**On scalar arrays and the safely-ignorable constraint:**
Scalar arrays (`shape: []`) are valid Zarr v3 — they are not an NZ invention. The Zarr v3
spec permits arrays with empty shape. Because scalar arrays are already part of the Zarr v3
format spec that NZ builds on, NZ can require them without violating the safely-ignorable
principle. The principle means NZ cannot require reader capabilities *beyond* Zarr v3; it
does not prevent NZ from requiring conformant use of Zarr v3 features that implementations
may have simply not exercised yet.

The distinction matters more broadly: NZ may normatively require any behavior that is
already permitted by Zarr v3 (structural constraints, required fields, attribute semantics).
What NZ cannot do is require new format-level capabilities that would cause a
naive Zarr v3 reader to fail on NZ datasets.

### Attribute namespacing

The zarr-conventions-spec SHOULD (not MUST) use namespace prefixes or nesting to avoid
collisions. NZ uses flat unprefixed attributes by design, for two reasons:

1. These attribute names (`_FillValue`, `scale_factor`, `coordinates`, etc.) already have
   de facto ecosystem-wide meaning — xarray, netCDF-python, and CF tools read them from
   Zarr `attributes` today. Prefixing would break all existing tooling.
2. NZ occupies the structural substrate tier, not the domain-convention tier that the
   namespacing guidance targets. The analogy: `zarr_format` and `node_type` are also
   unprefixed structural fields.

### Attribute type annotation (not part of NZ)

NZ-1.0 does not define or require a general attribute type annotation mechanism. Attribute
typing is semantic, not structural, and belongs to domain conventions. `_FillValue` type is
the array's `data_type`. The `_nczarr_attr` pattern (from NCZarr) was considered and rejected
(see issues #2 and #3): it adds complexity to the structural layer, is not necessary for NZ's
stated goals, and leaves attribute-precision decisions to domain conventions that understand
the semantics. Domain conventions MAY define their own annotation systems if precision matters.

### scale_factor / add_offset — codec vs. attribute encoding

CF requires typed `scale_factor` and `add_offset` attributes for data packing. JSON attributes in Zarr lack numeric type precision, creating an interoperability gap (see [nz#2](https://github.com/zarr-conventions/nz/issues/2)).

The decision: prefer the Zarr v3 codec pipeline for scale-offset transformations. A `scale-offset` codec extension is under development ([zarr-extensions #43](https://github.com/zarr-developers/zarr-extensions/pull/43)) that provides typed configuration for scale and offset parameters. Readers encountering attribute-based `scale_factor`/`add_offset` declarations should map them to the equivalent codec behavior at decode time.

This is informative guidance in NZ, not normative, because `scale_factor` and `add_offset` are domain convention attributes (defined by CF, not NZ). NZ includes the guidance in its "Out of Scope" section to direct implementers toward the codec-based approach.

### Separation of concerns — what is explicitly out of scope

This scoping is load-bearing. NZ does not take positions on:

- Coordinate reference systems and CRS encoding (GeoZarr, CF `grid_mapping`)
- Axis order and its relationship to CRS definitions
- Coordinate role identification beyond dimension coordinate arrays (latitude, time, vertical)
- Cell methods, bounds, climatological statistics
- Discrete sampling geometries
- Multi-scale / pyramidal structures
- Inter-group dimension relationships
- Unlimited dimensions
- User-defined types (enums, compounds)
- Aggregation / virtual datasets (Kerchunk, Icechunk)

The intent: NZ can be ratified independently of the active GeoZarr and CF-Zarr debates.
Progress on those debates does not block NZ, and NZ ratification does not prejudice them.

### Consolidated metadata

NZ RECOMMENDS (not requires) consolidated metadata for object storage datasets, following
the zarr-python convention (stored under `consolidated_metadata` in root `zarr.json`).
Will be upgraded to MUST when zarr-specs #309 is finalized.

### Required core data types (resolves #6)

NZ MUST-supports the twelve Zarr v3 core numeric/boolean types (`bool`, `int8`–`uint64`,
`float32`/`float64`, `complex64`/`complex128`); same set governs `_FillValue` typing.
zarr-extensions types (`string`, `bfloat16`, structured) MAY be supported, opt-in for
both sides. String-valued *array* data is a SHOULD on the `string` extension (not MUST,
since it is still an extension); string *attributes* are unaffected. Aligns with xarray's
Zarr v3 output; follows the NUG analogy of structural-types-in-scope, encoding-out.

### Codec interoperability — informative annex (resolves #5)

Codec pipeline is informative, not normative — same stance the NUG takes toward HDF5
filters. Recommended baseline: `bytes` + `zstd` + `sharding_indexed` (zarr-python default,
also implemented by zarr-js and zarrs). Broadly supported list adds `gzip` and `blosc`.
Sharding is treated as first-class (structurally part of the chunk grid, not just a
compressor). Lossy/domain-specific/experimental codecs are out of scope; a future revision
or downstream convention MAY define a normatively constrained profile.

### Spec navigation

The README includes a `## Contents` table of contents placed after the front-matter
examples list and before the Motivation section. Each entry is a markdown link to a
top-level (`##`) section with a one-line annotation. The TOC is intended as a reader
aid for the spec, which is long enough to be hard to navigate at a glance; it is not
normative and should be kept in sync when major sections are added, removed, or renamed.

---

## The NUG → NZ Substitution Table

This table is the core deliverable. A CF-Zarr profile document cites NZ and performs
these substitutions; the CF spec itself is unchanged.

| NUG concept                        | NZ equivalent                                                                |
| ---------------------------------- | ------------------------------------------------------------------------------ |
| netCDF file                        | Zarr v3 hierarchy                                                              |
| dimension                          | dimension label in `dimension_names` + shared dimension constraint             |
| variable                           | array                                                                          |
| coordinate variable                | dimension coordinate array (1D array, `dimension_names` matches own name, monotonic) |
| global attribute                   | root group attribute                                                           |
| variable attribute                 | array attribute                                                                |
| typed attribute (`NC_FLOAT`, etc.) | attribute (JSON type; precision rules left to domain conventions)              |
| `_FillValue` variable attribute    | `_FillValue` array attribute                                                   |
| `Conventions` global attribute     | `conventions` root group attribute                                             |

---

## Open Questions

- **Scalar arrays:** The MUST on reader support is appropriate (scalar arrays are valid Zarr
  v3, not an NZ addition). The remaining question is whether the informative motivation text
  (use as single-valued coordinate variables) is sufficient, or whether the normative section
  should be more explicit about what "support" means for producers vs. readers.

---

## Float64 attribute serialization

JSON represents numeric values as decimal strings. For `float64` attribute values, at least
17 significant decimal digits are needed for exact IEEE 754 round-trip. The spec includes
informative guidance (added in 0df9949, fixing #2) that implementations writing `float64`
attributes — including CF grid mapping parameters and `_FillValue` on `float64` arrays —
SHOULD serialize with sufficient precision. Python's `json.dumps` and zarr-python conform
by default; other languages should verify their JSON encoder's float precision.

---

## Relationship to NCZarr

NCZarr is Unidata's implementation of netCDF-C on top of Zarr. It solves some of the same
problems (shared dimensions via `.nczgroup`, coordinate variables) but is tied to the
netCDF-C library and its `.nczarr` metadata extensions. NZ is not NCZarr: it is a
community convention that any implementation can adopt, defined wholly on top of the Zarr
v3 spec without netCDF-C library dependencies. NCZarr's `_nczarr_attr` type annotation
pattern was considered and rejected for NZ (see issues #2 and #3); NCZarr uses compatible
dimension-naming and fill-value patterns but the attribute typing mechanism is not adopted.
