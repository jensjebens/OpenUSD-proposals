# Geospatial CRS Resolution in OpenUSD: Detailed Design and Runtime

Companion to [Geospatial Coordinate Reference Systems for OpenUSD](../geospatial_coordinate_reference_systems/README.md),
which holds the problem statement, the terms, the functional requirements,
the decisions on the open questions and the design overview.
This document specifies the proposed schemas in detail
and the runtime coordinate transformation that resolves them.
The contributors are listed in the problem statement.

## Contents

- [Detailed design](#detailed-design)
- [Runtime coordinate transformation](#runtime-coordinate-transformation)
- [Appendix: Distinguishing examples](#appendix-distinguishing-examples)

## Detailed design

### GeospatialCRS typed schema

This proposal adds `GeospatialCRS`,
a concrete typed schema that defines a CRS as a first-class USD prim.

The prim type name of the proposed schema is `CoordinateReferenceSystem`.

The proposed schema defines one attribute.

| Attribute | Type | Variability | Description |
|-----------|------|-------------|-------------|
| `crs:wkt` | `token` | Uniform | OGC WKT 2 string (ISO 19162:2019) defining the CRS |

The proposed `crs:wkt` attribute is `uniform` because a CRS definition
does not vary over time or across a mesh.
The attribute is a `token` (not a `string`) so that values can be cached and compared efficiently.

The USDA example below shows the proposed typed CRS property
with a 2D horizontal definition.
The example does not provide a complete 3D placement binding.
WKT examples in this document are expanded for readability.
Under the proposed normalization profile, the text of each example must be
normalized before that text is authored as a conforming `crs:wkt` token.
The displayed indentation is not conforming token text.

```usda
def CoordinateReferenceSystem "WGS84_UTM11N" (
    doc = "WGS 84 / UTM zone 11N (EPSG:32611)"
)
{
    uniform token crs:wkt = """PROJCRS["WGS 84 / UTM zone 11N",
        BASEGEOGCRS["WGS 84",
            DATUM["World Geodetic System 1984",
                ELLIPSOID["WGS 84",6378137,298.257223563,
                    LENGTHUNIT["metre",1.0]]],
            PRIMEMERIDIAN["Greenwich",0,
                ANGLEUNIT["degree",0.0174532925199433]],
            ID["EPSG",4326]],
        CONVERSION["UTM zone 11N",
            METHOD["Transverse Mercator",
                ID["EPSG",9807]],
            PARAMETER["Latitude of natural origin",0,
                ANGLEUNIT["degree",0.0174532925199433],
                ID["EPSG",8801]],
            PARAMETER["Longitude of natural origin",-117,
                ANGLEUNIT["degree",0.0174532925199433],
                ID["EPSG",8802]],
            PARAMETER["Scale factor at natural origin",0.9996,
                SCALEUNIT["unity",1.0],
                ID["EPSG",8805]],
            PARAMETER["False easting",500000,
                LENGTHUNIT["metre",1.0],
                ID["EPSG",8806]],
            PARAMETER["False northing",0,
                LENGTHUNIT["metre",1.0],
                ID["EPSG",8807]]],
        CS[Cartesian,2],
            AXIS["(E)",east,ORDER[1],
                LENGTHUNIT["metre",1.0]],
            AXIS["(N)",north,ORDER[2],
                LENGTHUNIT["metre",1.0]],
        ID["EPSG",32611]]"""
}
```

### CRS association and model placement

This section proposes the definitions for questions 2 and 6.
The proposed placement properties hold inputs only.
Resolved positions, orientation, convergence, scale, distortion and bounds
are query results, not additional properties of the source schema.

#### Authored properties

The proposed `GeospatialCRSBindingAPI` defines the following properties
on a directly bound model anchor.

| Property | USD type | Variability | Fallback | Meaning |
|---|---|---|---|---|
| `crs:position` | `double3` | varying | None | Absolute position of the model-placement origin, in the units and height reference of the source WKT. |
| `crs:orientation` | `double3` | varying | `(0, 0, 0)` | Heading, pitch and roll in degrees, in that order. The tuple defines the physical attitude of the model relative to local geodetic east/north/up. |

The `crs:orientation` tuple encodes physical attitude, not grid convergence.
Its value need not change when an author re-expresses a placement position
in another CRS of the same physical reference frame.
Correcting the WKT while keeping the numeric position
is a different authoring action and may move the placement.
Resolution does not write either change.
An author who changes the datum must preserve or explicitly revise
the physical meaning of the attitude.
Identical angle values alone do not establish
that the normals of two distinct datums coincide.

This proposal defines no `crs:scale` property.
Projection, calibration, elevation and unit factors
are derived from the authoritative WKT and position, as part of the full point
map. A scalar horizontal factor need not describe an arbitrary CRS conversion.
Intentional object scaling, reflection and pivots are authored with ordinary USD xformOps.

A model position requires three finite components and a complete 3D CRS.
A missing or blocked position is an error. An unauthored orientation uses its
zero-angle identity fallback; an explicitly blocked orientation is unavailable.
All three angles must be finite; their order, units and evaluation are defined
below.
The placement properties are invalid on the proposed measurement carriers
described below and on model descendants that have only an inherited binding.
Another absolute placement requires another direct model binding.
Validation must report an authored or blocked placement field in either invalid role.
Resolution must reject that invalid placement;
resolution must not silently omit the field and return success.
CRS library prims require neither field.

#### Position components

| Supported coordinate system | Semantic tuple |
|---|---|
| Projected/derived Cartesian horizontal plus declared vertical | easting, northing, up |
| Geographic 3D | longitude, latitude, height |
| Geocentric Cartesian | geocentric X, Y, Z |

Express each component in the unit that the WKT declares for that component,
and in the vertical reference that the WKT declares.
The tuple order is independent of the WKT storage order and of the stage `upAxis`.
At the engine boundary, adapt the tuple to the declared order,
and reverse that adaptation when results return.
The proposed initial component profile supports east/north/up axes and geocentric X/Y/Z.
South-oriented axes are a known omission,
deferred to a later component profile.
Other directions and coordinate-system types are
unsupported by the initial profile and fail visibly.
They are not guessed, and WKT string normalization does not change them.
A 2D CRS acquires height only through the default vertical reference (EGM2008 height, with a warning); see [3D CRS types](../geospatial_coordinate_reference_systems/README.md#3d-crs-types).
Unrelated engineering coordinates cannot establish an Earth location.

#### Geospatial model attitude and stage axes

The proposed attitude reference is the ellipsoid-normal east/north/up (ENU) frame
of the source datum at the placement position,
including for projected and geocentric source CRSs.
First establish the placement position in the 3D geographic CRS of the datum;
any required vertical conversion must succeed.
Deflection of the vertical is outside this ellipsoid-normal model.
The existing [geocentric/topocentric construction](https://proj.org/en/stable/operations/conversions/topocentric.html)
defines the origin and basis of the ENU frame.
At a geographic pole, the recorded longitude
determines the reference meridian for the ENU basis.
If the source position does not determine that meridian,
as with geocentric X = Y = 0, model attitude is unsupported;
a longitude that an engine returns arbitrarily from conversion
must not supply the meridian.
Coordinate-only conversion of that position does not require model attitude.
An unavailable geodetic position or basis is an error
and is not replaced by a substitute basis.

Map a conformed stage vector to ordered model ENU as follows, multiplying by
`metersPerUnit` to obtain metres:

| Stage up axis | `(E,N,U)` from stage `(x,y,z)` |
|---|---|
| Z-up | `(x,y,z)` |
| Y-up | `(x,-z,y)` |

Both mappings are right-handed.
Rotate the resulting metric vector by the physical orientation
evaluated from the authored angles,
then embed the rotated vector in the geocentric coordinates of the source datum,
using the ENU origin and basis.
This procedure defines the finite point map of the model,
not just an origin or a derivative.
Convert those points through the source CRS as needed;
the projection, calibration and vertical conversions in the WKT are retained.
Model distances are physical local lengths in scene units, not angular
increments or an assumed metre of projected grid.
Absolute survey or grid samples use the proposed measurement role described below,
not this local-model interpretation.

The single `crs:orientation` tuple is ordered heading, pitch, roll in degrees.
The forward direction of the model is +N in ordered model ENU.
Heading is clockwise from true north;
up is the ellipsoid normal of the source datum.
Intrinsic heading, pitch and roll correspond,
in Core row-vector form, to
`R_N(roll) * R_E(pitch) * R_U(-heading)`.
A pure positive pitch raises the forward direction;
positive roll follows the right-hand rule about the forward direction.
A bearing measured from grid north must be converted to a heading from true north
when authoring; a grid bearing is not silently read as a true-north heading.
Asset unit/up-axis conformance remains separate under requirement 15.

The tuple composes as one ordinary USD property,
and its three angles are not composed independently.
No quaternion is authored as a second authority.
The common matrix convention is the one in USD Core.
For sample evaluation, the equivalent
unit quaternion is `q_U(-heading) * q_E(pitch) * q_N(roll)`, where a signed
axis rotation of angle a has scalar `cos(a/2)` and imaginary vector
`axis * sin(a/2)`, with angles converted to radians.
This quaternion formula fixes the endpoint quaternion signs
as well as the physical rotation.

### External measurement association

For question 11, this proposal adds a carrier:
a new concrete typed schema, `GeospatialDataSource`,
derived from `UsdGeomXformable` and with a direct `GeospatialCRSBindingAPI`.
The prim type identifies absolute external coordinates.
A `GeospatialDataSource` prim is not a model anchor
and has no `crs:position` or `crs:orientation`.

| Property | USD type | Variability | Fallback | Meaning |
|---|---|---|---|---|
| `data:asset` | `asset` | uniform | None | External dataset, resolved by the ordinary asset resolver relative to the layer that authors it. |
| `data:format` | `token` | uniform | None | Association profile: `CF`, `GeoTIFF` or `GeoJSON`. |
| `data:field` | `string` | uniform | None | Selected measurement variable, raster band or feature property. |
| `data:coordinateDomain` | `string` | uniform | None | Selected format-defined coordinate domain. |

The four proposed properties record association facts,
not duplicate CRS metadata or computed coordinates.
All four are required; an empty `data:field` is permitted only for GeoJSON geometry-only
extraction. Blocked, missing or ambiguous associations fail.
Several domains in one container use separately bound carriers.
Samples retain their original
indices, values, masks, coordinate associations and observation/forecast times.
Resolution performs no resampling, measurement interpolation or source writes.

For [CF 1.12](https://cfconventions.org/Data/cf-conventions/cf-conventions-1.12/cf-conventions.html)
(the Climate and Forecast conventions),
the field is the exact variable name and the domain is the exact `grid_mapping`
variable name.
The coordinates associated with that `grid_mapping` variable,
including those in expanded multiple-mapping syntax, select the domain.
Dimension coordinates and auxiliary coordinates must
cover the sample domain of the selected variable.
Coordinate roles and units are taken from CF metadata,
not from variable names or value magnitudes.
The CF and WKT declarations must be consistent with each other.
The dimension names and order declared for the selected measurement variable
identify each sample.
Each associated coordinate variable has its own dimension declarations.
Align coordinates to measurements by those named
dimensions, including declared permutations, before presenting tuples. Do not
associate independently flattened arrays by storage index. Missing or ambiguous
dimension associations fail.
The CF declarations hold this information,
so this proposal adds no USD property for dimension order.
Pressure or another non-height vertical coordinate is not a height.

For [GeoTIFF 1.1](https://docs.ogc.org/is/19-008r4/19-008r4.html), the field is a
one-based band number and the domain is a zero-based IFD (Image File Directory) number,
both written as decimal strings without padding.
Raster-to-model mapping and PixelIsArea/PixelIsPoint
semantics determine sample locations. For [RFC 7946 GeoJSON](https://www.rfc-editor.org/rfc/rfc7946),
the domain is `geometry` and the field is a feature-property name or the empty
string. Retain feature/geometry indices and RFC coordinate/height semantics.
The proposed association profile does not support legacy GeoJSON that declares another CRS.

The composed WKT is the sole authored CRS authority.
A CRS definition embedded in the dataset format must be semantically equivalent
to the composed WKT after the axis and unit mapping that the format defines,
and must have a compatible vertical reference; otherwise the association fails.
Text inequality alone is not a conflict.
No adapter may quietly override either declaration.

Dimensionality is retained. A 2D domain supports 2D coordinate queries and planar
adjustments in a Cartesian working CRS; a 2D domain supplies no height or 3D frame.
A 3D request, non-planar adjustment or geographic working-frame adjustment that
requires an unavailable height fails.
The failure follows from a known dimensional requirement
and does not permit inventing a zero height.
Observation time is not a coordinate epoch.

Ordinary transforms on the carrier adjust converted absolute sample locations
in the fixed working context defined below. The original dataset and its CRS
remain unchanged. Optional visualization and analytical queries consume these
same adjusted locations; adding a model anchor as well would place the locations twice.

### Dependency declaration with Profiles

For question 12, the declaration semantics are agreed
and the identities remain proposed. The declarations use the existing
[Profiles claims and profile-conformance carrier](https://openusd.org/release/user_guides/schemas/UsdProfiles/overview.html).
This proposal adds a capability, `usd.geospatial.crsResolution.v1`, which depends on `usd`,
and a publishing profile, `usd.geospatial.publication.v1`.
Each identity names a fixed contract.
A change to the meaning of an identity requires a distinct identity; an authored or
schema-implied dependency must not be reinterpreted as a floating latest version.
Compatibility with another identity must be declared explicitly.
This proposal does not claim that these spellings
are already registered or adopted as standards.

OpenUSD already registers capabilities and profiles through plugin `Profiles.Capabilities`
metadata, and schema metadata records implied capability identities.
This technical registration is distinct from approval of the names and their normative meaning.
This contribution must identify the namespace steward and the applicable
OpenUSD/AOUSD review path before these names are published as standard identities.
Approval ownership remains an adoption question, not a new scene field.

The proposed publishing profile requires the coverage and maintenance rules below.
Conformance to the profile does not mean
that every consumer implements geospatial resolution.
The proposed binding and measurement schemas imply the capability.
A bare CRS library definition or a complete ordinary geometry bake
does not require the capability for correct placement.

The `defaultPrim` of a conforming publication has `ClaimsAPI` applied,
an explicitly recorded `customData.profilesInfo.capabilityUsages` dictionary
and an unqualified
`customData.profilesInfo.profileCompatibility["usd.geospatial.publication.v1"] = []`
claim.
Through these existing Profiles fields, the publisher asserts
a complete summary that the publisher maintains.
Record `capabilityUsages["usd.geospatial.crsResolution.v1"] = "hard"` if any
retained content needs resolution.
A qualified complete summary may omit that entry
when no retained content needs resolution.
The omission then means known-none, not unknown.
A hard usage remains a dependency even without the completeness qualification.
Without the completeness qualification and the `capabilityUsages` dictionary,
an absent entry means unknown and does not prove that no dependency exists.
A consumer reads the declarations without traversing or loading payloads.
The declarations are publisher claims that can be checked,
not proof produced by discovery.

The summary on the `defaultPrim` covers the whole published composition,
including content outside the subtree of the `defaultPrim`.
Each advertised reference entrypoint has a summary outside payloads,
which covers the retained subtree of that entrypoint
and every retained variant alternative.
A whole-publication summary may conservatively cover more than a
particular reference imports. Writers maintain the conservative union through
assembly, edits, references, variants and export;
where coverage is unknown, the hard usage stays recorded.
Inspecting or loading content may discharge uncertainty at publication,
but not while a consumer reads the summary.
A referenced asset with a known-none summary needs no geospatial hard usage
solely because the payload of that asset is unloaded.

Core composition applies to both dictionaries. A weaker completeness claim
cannot justify a stronger usage override that omits retained dependency;
validation checks coverage before the composed declaration is published.
The publisher refreshes or withdraws a stale completeness qualification.
Resolution never repairs claims.
The publisher of a complete geometry bake can declare known-none only after
every retained use is represented in ordinary Cartesian data;
absolute measurement domains keep the capability usage.
This declaration contract uses existing Profiles metadata.
The contract adds no geospatial attribute
and does not require the reader to traverse the scene.

### WKT string normalization

This section proposes the writing and reading contract for question 10.
Writers author `crs:wkt` in the proposed normal form.
Readers accept valid WKT2 in the supported coordinate
profile even when its text is not normalized.
Validation reports a warning for a non-normal value.
Resolution never fails solely because of the spelling of a value,
and resolution never rewrites the source layer.

#### Scope and source of the profile

The proposed attribute remains `uniform token crs:wkt`.
The profile uses the grammar and preferred spellings in
[OGC 18-010r11 / ISO 19162:2019, clauses 6–7 and Annex B](https://docs.ogc.org/is/18-010r11/18-010r11.pdf).
OGC permits spelling variants and recommends writer conventions; OGC does not
prescribe a unique CRS identity string.
The lossless lexical normal form below is a
proposed USD authoring profile of those conventions, not a CRS equivalence
algorithm or a requirement to use a particular library.

Writers use the following normal form (requirement 31).

1. The value is valid WKT2 on one line, with no whitespace outside quoted text,
   and uses preferred uppercase keywords, the prescribed enumeration spelling
   and square brackets.
2. Numbers are written in plain decimal,
   with no exponent, no leading `+` and no superfluous zeros.
   For example, `6378137.0` becomes `6378137`, `1E0` becomes `1`, `0.50` becomes `0.5`,
   and signed zero becomes `0`. Expand decimal exponents and rewrite the text
   exactly, never by rounding through binary floating point. The WKT grammar still
   determines which numeric values are valid in each production.
3. Everything else is preserved as supplied, including:
   - quoted content, including escaped quotes, case and whitespace;
   - every node and its meaningful order;
   - identifiers, units, axes, datum metadata, usage and reference-frame epochs.

A conforming authored token is a fixed point of this normal form. Any parser,
tokenizer or writer may be used if its output satisfies these preservation and
spelling rules. Valid WKT exported by an engine is not automatically lossless.
The plain-decimal convention is an explicit proposed profile choice, not an OGC
or PROJ requirement. Pretty-printed examples in this document are readable
source representations, not pre-normalized authored tokens.

Readers validate the WKT grammar and report non-normal spelling as a warning.
Invalid WKT, or a coordinate interpretation that the supported profile cannot honor,
still fails visibly. Accepting non-normal text does not authorize discarding an
embedded operation or substituting the base CRS. Coordinate-epoch wrappers
remain outside the initial profile.

#### Token comparison and CRS equivalence

Equal normalized text establishes identity of the preserved serialized
definition. Different text establishes only that the serialized definitions
differ. Different text does not prove different coordinate meaning or a required conversion.
Names, remarks and permitted structural alternatives remain represented and
can differ even when a transformation engine establishes equivalent coordinate meaning.

To decide whether two definitions have equivalent coordinate meaning,
use an established engine comparison.
The [comparison criteria](https://proj.org/en/stable/development/reference/cpp/util.html) in PROJ
are prior art. Report the criterion used, preserve axis/unit interpretation, and do
not use a comparison that ignores geographic axis order as an unqualified
placement equality test. If equivalence cannot be established, report the equivalence as
unestablished. Equal text or engine equivalence never authorizes skipping
placement, project adjustment or a required operation.

Axis reordering, unit conversion, authority-database replacement and dropping
the conversion of a derived CRS such as a site calibration are not WKT string
normalization. Normalization does not write source layers.

## Runtime coordinate transformation

Under this proposal, the consumer selects the output CRS of a requested result.
When the consumer selects none, the CRS bound to the composed `defaultPrim` applies,
following the existing scene-default pattern described under question 8.
Selecting an output CRS does not replace source CRS facts,
and it does not reinterpret ordinary project-adjustment numbers in different axes.
For a standalone Cartesian export, the default context is the typed CRS definition
at the export's `defaultPrim`, under the explicit-export rule below. Otherwise, if no output
is requested and the composed `defaultPrim` has no available CRS binding,
the output context is unspecified and the resolve request fails.
An engine must not invent a default geographic or projected CRS.

Rendering, bounds, instances, physics and non-visual queries use the same
resolution under requirement 17. Coordinate and relative-placement queries
follow requirement 18. Requirement 18 already covers geographic coordinate queries;
the proposed scene representation for geographic output is specified under
[question 9](#queries-scene-charts-and-instances).
Authored and returned CRS coordinate tuples use the semantic component order
defined in the Position components table.
An engine that adapts axis order at its boundary reverses that adaptation
before it returns a query result.
The engine's native array order does not become an undocumented second convention.
The component-order rule does not relabel ordinary scene axes.

### Source placement evaluation and transform order

#### Placement-order illustration

This illustration is informative.
The six views below illustrate the anchor example under [Evaluation](#evaluation).
They show contributions to one resolved result, not required intermediate prims
or a particular evaluator architecture. The proposed source schema holds the authoritative
position and model-attitude inputs; computed placement results are runtime data.

The source is a static RGF93 v2b realization. Both working and output contexts
are Lambert-93 in metres with ellipsoidal height, so this example needs no
working-to-output transport. Geometry is already conformed to stage metres and
Z-up; height, attitude and adjustments are illustrative. The example does not demonstrate surveyed placement,
an epoch or gravity-related height conversion, or a finite-extent affine certificate.

Every panel uses the same camera and ground grid. Blue outlines show the
previous state; height guides, model-front markers and translation arrows make
each change visible.

##### 1. Local geometry

![Local Eiffel Tower geometry in an already-conformed metre and Z-up model frame](figures/math-order/01-local-model.png)

The 300-metre model starts in its local frame, without geographic placement.

##### 2. Geospatial model attitude

![The source model attitude turns the local Eiffel Tower model 30 degrees clockwise from true north](figures/math-order/02-authored-attitude.png)

The proposed authored `crs:orientation` represents a 30-degree clockwise heading
from true north, with zero pitch and roll, in local geodetic east/north/up.
Here model +Y is chosen as front, not prescribed as a general convention.
For this right-handed Z-up example, the attitude is a minus-30-degree turn about
local +Up. The attitude is a placement input, distinct from the later ordinary USD rotation
about working-grid +Z. The authored heading/pitch/roll tuple supplies this
model attitude; the physical and evaluation conventions are defined below.

##### 3. CRS placement and resolution

![The bound CRS, authored position and model attitude resolve into Lambert-93, with computed coordinates and projection factors](figures/math-order/03-crs-resolved.png)

Resolution takes the bound `crs:wkt` and `crs:position`, both proposed attributes,
together with the model attitude, and resolves the model points
into Lambert-93. A change of coordinate representation alone does not move the
model physically. The displayed convergence and projection scale are local
diagnostic results, not authored source properties or a complete affine map.
View-origin subtraction changes only the display coordinates.

##### 4. Ordinary USD scale

![A previous-state outline and height guides show ordinary USD scale enlarging the Eiffel Tower from 300 to 345 metres around the explicitly authored base pivot](figures/math-order/03b-usd-scale.png)

`xformOp:scale:adjust = (1.15, 1.15, 1.15)` enlarges the model to 345 metres.
The explicitly authored ordinary pivot is at chart zero,
which in this example is the resolved placement origin.
The base stays fixed; the blue outline shows the preceding
CRS-resolved state.

##### 5. Ordinary USD rotation

![After ordinary USD scale, a previous-state outline and plan-view front markers show a 20-degree counterclockwise turn around the explicitly authored base pivot](figures/math-order/04-usd-rotate-scale.png)

`xformOp:rotateZ:adjust = 20` turns the scaled model counterclockwise about
working-grid +Z. The base and scaled size stay fixed. The blue outline and
front markers distinguish this turn from the preceding model attitude.

##### 6. Ordinary USD translation

![The final ordinary USD translation moves the tower 120 metres east and 60 metres south, while its source geospatial properties remain unchanged](figures/math-order/05-usd-translate.png)

`xformOp:translate:adjust = (120, -60, 0)` moves the model 120 metres east and
60 metres south after scale and rotation. Rendering and non-visual coordinate
queries include that final adjustment; the source geospatial inputs stay
unchanged. The arrows illustrate components of one translation.

The xformOp stack below lists the example's operations in `xformOpOrder` order,
from least local to most local; a point passes through the operations in reverse order.
Under the proposed evaluation order, this stack is the anchor's post-placement adjustment
in the origin-centred working chart. The
zero pivot is an ordinary authored input, not a maintained copy of the absolute
geospatial position. Equivalently, in row-vector absolute coordinates, a
resolved point `q` becomes `(q - P) * S * R + P + t`, where `P` is the placement
origin and `S`, `R` and `t` are the shown ordinary scale, rotation and translation.
Descendant, reset and independent-instance behavior is specified in Evaluation.

```usda
double3 xformOp:translate:adjust = (120, -60, 0)
double3 xformOp:translate:pivot = (0, 0, 0)
double xformOp:rotateZ:adjust = 20
double3 xformOp:scale:adjust = (1.15, 1.15, 1.15)
uniform token[] xformOpOrder = [
    "xformOp:translate:adjust",
    "xformOp:translate:pivot",
    "xformOp:rotateZ:adjust",
    "xformOp:scale:adjust",
    "!invert!xformOp:translate:pivot"
]
```

See [figure provenance and credits](figures/math-order/README.md) for the source
asset, inputs and reproduction record.

#### Evaluation

This section proposes the complete evaluation contract for questions 3, 6, 9 and for instances.
Resolve placement opinions, defaults, blocks and sample times using
[Core value resolution](https://github.com/aousd/specifications-public/blob/main/core/1.0.1/core_spec.md#value-resolution),
including layer/reference time offsets and value clips. Interpolate position
in its recorded CRS, following Core. For orientation, select the applicable composed
angle samples first, convert each selected tuple by the rotation convention
in Geospatial model attitude and stage axes, then evaluate the physical orientation.
Do not convert an already component-interpolated `double3`, because
ordinary Core tuple interpolation differs from this
geospatial orientation evaluation.

At a default-time query, use the composed default or the schema fallback; do
not substitute a time sample for a default. With no samples, use the resolved
default. At an exact sample or outside the sampled interval, use that sample or
the nearest endpoint respectively. Held interpolation uses the preceding
sample, clamped to the first endpoint. Linear interpolation uses quaternion
slerp (spherical linear interpolation) between the bracketing samples
with the normalized time fraction, selecting
the equivalent endpoint sign for the unique shorter arc. An exactly 180-degree
relative rotation has two equally short paths, so an interior-time query fails
unless an intermediate authored pose determines the path. Exact-sample and held
queries remain defined. When numerical uncertainty prevents the evaluator
from establishing a unique shorter arc, the evaluator reports that condition
with its rotational uncertainty and does not choose a path from a floating-point sign.
A required sample that is blocked, unavailable, wrongly typed or non-finite
causes a visible failure; the evaluator does not substitute an identity or a held value.

Orientation samples specify physical poses and shortest-arc motion, not angle
winding. A sample pair with headings of 0 and 360 degrees does not produce a full
revolution; intermediate authored poses must specify the intended longer turn.
Conversion and interpolation produce transient results and write no USD
property or normalized angle back into the source. Interpolate source position
and physical orientation before CRS conversion; do not infer longitude
unwrapping, a motion model or a coordinate epoch.

For a model, let `F(x)` be the intrinsic finite point map defined by the
placement position, stage-to-ENU mapping and geospatial attitude above. `x` is
the point in the prim's authored local stage coordinates, before ordinary
xformOps. Let `W` be the CRS of the nearest strictly enclosing direct binding,
or the source CRS if no such binding exists.
Resolution fails on an invalid controlling binding; it does not skip that binding.
A library reference alone is not another working-context declaration.
The requested output `Q` never changes `W`.

The proposed model adjustment chart `C_W` has its zero at the model-placement origin,
converted to `W` before ordinary adjustments. For Cartesian `W`, subtract that
origin, convert each component's WKT length unit to metres, then use the inverse
stage-axis mapping and divide by `metersPerUnit`. For geographic `W`, use the
full geocentric-to-ENU chart at that converted origin, in stage axes and units.
The inverse of that chart retains the vertical departure of curved geometry;
it does not flatten a surface. The placement origin is therefore the ordinary zero/pivot
unless an ordinary pivot is authored. This proposal adds no second CRS pivot attribute.

Let `A` be the anchor's own complete Core/UsdGeom ordinary transform product,
ordered as authored. The anchor's own stack is the post-placement adjustment in this chart.
Descendant stacks retain their ordinary model-local meaning.
Let `D` be the Core product of the descendant stacks below the anchor,
including writer-authored conformance. The descendant stacks
define the model-local point that is supplied to the intrinsic placement, `F(x * D)`.
The distinction between the anchor's stack and descendant stacks
leaves the ordinary local-frame hierarchy of an asset unchanged.
Interpreting raw child translations in working-grid axes would instead change
their meaning when the model's geospatial attitude changes. A descendant reset
terminates `D` at that reset and makes `A` identity, removing the
ordinary contributions above that reset; it retains inherited geospatial
placement. Another direct model binding starts another absolute anchor and
excludes all ancestor ordinary transforms. A reset at the anchor does not
remove the anchor's own local stack. In row-vector form the resolved point is

`T_WQ(C_W^-1(C_W(T_SW(F(x * D))) * A))`.

Here `T_SW` converts source to working CRS and `T_WQ` working to output.
This formula specifies observable meaning, not a required engine path. An
equivalent transported computation may avoid an unnecessary intermediate
operation, especially when `A` is identity. Such a computation must preserve the same adjusted
physical position, and the engine must report the operations actually used.
Descendant translations are model-local offsets and follow the model's
geospatial attitude. The anchor's ordinary translation is a working-chart
adjustment. Reusing the raw
numbers of either stack in arbitrary output axes describes a different scene.
Ordinary pivots, inverse ops, signed scales
and reset markers follow UsdGeom. A finite singular transform still maps points forward,
but an inverse or frame request that needs its inverse fails.

For an absolute measurement domain, replace `F(x)` with the native sample
coordinate of the domain and apply the carrier's own ordinary stack in `W`.
The chart of a Cartesian domain has its origin at the zero of the working CRS,
because the domain has no model-placement origin;
use ordinary pivots to choose another adjustment origin.
A nonidentity adjustment of an absolute geographic domain requires an explicitly
enclosing Cartesian working CRS with a declared relation to that domain.
Without such a working CRS, the adjustment is unsupported; the reader must not invent a tangent
origin. With an identity adjustment, geographic coordinate queries and
associated Cartesian scene results remain available.
The restriction limits the adjustment convention.
It does not limit geographic source data, global coverage or analytical access.
For a 2D Cartesian domain use its two horizontal length components and reject
out-of-plane coupling; no 3D position is created. Independent direct carrier
bindings exclude ancestor ordinary transforms just as independent model
bindings do. A carrier's project adjustment is not a conversion of the stored dataset.

#### Queries, scene charts and instances

A coordinate query returns the semantic tuple and units of the requested CRS.
A relative-position query returns both resolved origins in `Q` and their
component difference `from - to`, in the declared units of `Q`.
The result is not an inverse of the second model's local frame.
Geographic differences are angular/height
coordinate differences without implicit wrapping, not metric displacements.
A physical 3D distance is measured in the associated Cartesian representation,
with the required datum and height conversions; a missing height is not replaced by zero.
Horizontal surface distance is a distinct named result.
A relative-frame query, when invertible, returns the full map or
local derivative in a Cartesian chart, identifies that chart
and states the approximation domain explicitly.

For Cartesian output, scene geometry and bounds use the ordered length
components of that CRS, a consumer-selected numeric output origin, and the stage-axis/unit
mapping. The default numeric output origin is zero. The numeric output origin is a runtime
representation parameter, not an edit to source placement.

This proposal answers question 9 as follows.
Geographic output coordinates remain
geographic, while ordinary scene geometry, frames and bounds use the associated
geocentric Cartesian CRS of the same datum, ellipsoid and prime meridian, in
metres, with the same output-origin rule. Results identify both coordinate CRS
and scene chart. Angular tuples never become UsdGeom points or length matrices.
The associated geocentric representation preserves global curvature and adds
no source property. An explicit Cartesian export records its actual Cartesian
CRS. A request for an angular Euclidean frame is reported as unsupported;
the consumer does not receive a fabricated length frame.

Native instance proxies are evaluated as the equivalent expanded composed prims.
Point-instancer instances retain the [UsdGeom instancer-local meaning](https://openusd.org/release/api/class_usd_geom_point_instancer.html)
of positions, orientations, scales, prototype indices, masks and time behavior.
An unbound prototype uses the instancer's inherited model placement; the ordinary
prototype/instance product of that prototype defines `D` in the instancer's local model frame,
while the anchor's own stack defines `A`.

A directly bound prototype or bound descendant retains its independent absolute
placement. Interpret enclosing bindings on the expanded instance occurrence,
first within the prototype and then at the instancer and its ancestors. The storage
ancestors above the prototype root do not supply the context of that occurrence.
Let `B(x)` be the independently placed point, including the bound prim's own ordinary stack
once, and `H_i(x)` the instancer prim's complete resolved point map without any
per-instance transform. Express both in the associated geocentric CRS of the
instancer's source datum, fixed independently of the requested output CRS.
For the Core per-instance matrix `I`, excluding the prototype's own transform,
the resolved point is `H_i(I(H_i^-1(B(x))))`, then converted to the requested
output. Thus `I` acts in instancer-local coordinates; `I` is not reused as a
matrix in the prototype's CRS axes. The rotations and scales in `I` keep the ordinary
instancer origin as their pivot. The instancer's absolute placement is used to
transport this adjustment, not added to the prototype a second time.

An identity `I` needs no inverse and preserves `B(x)`. A nonidentity `I` requires
a valid geospatial model context for the instancer and an invertible point map
on the consumed domain. Missing context, a singular required inverse or an
unavailable coordinate operation causes a visible failure. A derivative alone is not the
finite transport unless the approximation contract under Extent and result comparison covers it.
A resolved instance identity includes instancer path, instance ID/index and full
prototype-relative prim path; names alone do not identify nested geometry
uniquely.

Local derivatives and finite pointwise results need not be representable as a
quaternion and diagonal scale. Normal and tangent transport use the derivative of
the complete map in the named Cartesian chart. Tangent vectors use the forward
linear map; normals use the inverse transpose of that map, followed by normalization.
Singular normal transport fails. Existing primvar interpolation, indexing, orientation and
face topology rules remain in force. A primvar with a point, vector or normal role
follows that role; an arbitrary numeric triple does not silently acquire a role.
For subdivision surfaces and curves, the consumed continuous domain must meet the
extent/error contract; the control points do not stand in for the whole surface.

### Observable outcomes and failures

Under this proposal, unsupported requests, broken bindings
and failed or incomplete operations fail visibly. A batch may report individual
failures, but cannot return an unchanged failed coordinate as a successful
placement. Results identify coordinate CRS, scene chart where used, operation,
attributed accuracy and any spatial/temporal approximation claim. Unknown
accuracy is reported as unknown, not as zero.

Computed outputs are runtime data. A lightweight consumer can read an explicit
derived Cartesian export containing ordinary USD matrices/geometry, without
stored computed geospatial properties on the source. The once-only
placement and fresh-reader obligations of that export are specified under Explicit export and sampling.

### Extent and result comparison

This section proposes the extent and comparison rules for question 13.
The rules do not prescribe the approximation algorithm of an engine.

Operation-attributed accuracy, model-placement approximation and agreement
between implementations are reported separately. Requirement 28 does not require a full propagation of
geodetic uncertainty through every scene transform.

An approximation claim states its spatial extent, evaluated time or time range,
distance measure and bound. The claim is measured against pointwise evaluation of the same
source placement, coordinate operation and ordinary-transform chain, not against
conversion of the placement origin alone. The claim must cover the content actually
consumed, including transformed geometry and bounds. A few representative
points do not establish a bound over an entire extent. Finite sample/vertex
queries can report pointwise results without a continuous-domain claim. Bounds
on a resulting polygonal export cover its straight faces, not automatically
the nonlinear image of the original continuous faces. A continuous scene-bound
request must include the nonlinear image of the original continuous faces
or the actual consumed subdivision/curve domain.
An implementation that cannot certify such a bound reports the request as
unsupported; passing a sampled probe is not certification. An implementation may
refine an approximation or split the work; if it cannot establish the requested
bound for the requested extent, it reports that limitation instead of claiming
the bound. The approximation-claim obligations above imply no universal tile size
or private default tolerance.

Comparison cases fix the source and output definitions, sampled input values,
interpolation mode, ordinary adjustments, requested result and acceptance
distance before execution. Comparison cases also establish equivalent coordinate operations,
including the realized parameters and resource versions that affect results.
A comparison reports different valid operations as different operations
and does not classify them as floating-point disagreement.
If equivalence cannot be established, the results are not established as comparable.
Operation labels alone do not prove equivalence.

For Cartesian coordinate outputs, compare Euclidean distances after converting
each component's declared length unit to metres, and also report residual
components in the output's declared units and the coordinate magnitudes.
A norm over unconverted feet and metres is not a distance measure.

For 3D geographic coordinate queries, the positional agreement distance is the
Euclidean separation after conversion to the associated geocentric Cartesian
CRS specified above. The required height/datum conversion must succeed; a surface
distance must not substitute for an unavailable 3D comparison. Also report
angular component residuals, ellipsoidal horizontal surface distance using the
existing [inverse geodesic](https://proj.org/en/stable/geodesic.html), and height
difference in metres in the same declared vertical reference. These diagnostics
have distinct meanings; degrees and metres are not Cartesian components.
A 2D geographic query supports horizontal surface-distance comparison only,
explicitly named as such, and supplies no physical 3D distance.
These comparison conventions are proposed by this document; OGC does not mandate them.
Geographic scene results use their identified Cartesian chart.
The request or a documented comparison case supplies the acceptance distance.
The acceptance distance is not guessed after seeing the results
or stored in an undocumented scene attribute.

### Explicit export and sampling

This section proposes a clarification of question 14 that uses existing USD fields.
A resolved export is a new authored dataset in its recorded output CRS. Baking resolved
georeferencing into ordinary UsdGeom geometry and xformOps lets an unaware
consumer use the derived copy without geospatial computation, over its stated
spatial extent and time coverage. The export retains the ordinary interpretation
of its geometry, coordinates and measurements. Every baked placement effect is
represented once. An effect that is included in exported
coordinate or geometry values cannot also remain as an unapplied placement or
ordinary transform that a fresh reader will apply again. Baking changes the
exported copy, not the source stage, and requires no private "already resolved"
flag. Export retains unrelated authored USD properties and schema applications;
removing geospatial inputs after baking is not permission to remove other
semantics. Output bindings, coordinate associations and the dependency summary must
describe what the exported copy actually requires.

A standalone fully baked Cartesian geometry export uses a prim of the proposed
`CoordinateReferenceSystem` type as its `defaultPrim`, with the recorded output
`crs:wkt` and ordinary geometry/xforms beneath it. That prim has no proposed
`GeospatialCRSBindingAPI` applied and no model-placement fields, because its descendants are already
Cartesian scene content in that recorded context. Stage units and up axis map those
ordinary coordinates to the WKT length components as specified above.
An ordinary `Xform` beneath the context prim is required. That `Xform` holds the explicitly recorded
origin as one double-precision translate xformOp, and neither its prim name nor its
operation name is prescribed.
The translate value is that origin in the recorded Cartesian output context, mapped to
stage axes and stage units. Exported geometry and ordinary model transforms are
authored below that `Xform`, relative to that origin, so large absolute coordinates need
not enter float32 point arrays. The exporter can select the origin,
but the origin must be recorded and the selection must preserve the stated precision and coverage.
The origin is not inferred later or duplicated as a geospatial source property. The
ordinary origin translate is applied exactly once. For a geographic coordinate
request, the baked geometry uses the associated Cartesian scene chart, and the export
records the CRS of that chart; angular tuples never appear in ordinary point arrays.
The CRS definition records the coordinate system, not an object's placement. An ordinary
USD viewer can read the geometry and matrices; a geospatial reader can identify
the Cartesian context without a private flag and convert coordinates on request.
Readers distinguish this explicit-export context by its composed type,
not by a file name or provenance layer.
Geometry under the context follows the complete ordinary UsdGeom
transform hierarchy, including ancestors above that context, until an authored
reset. The ordinary transform values use stage axes and units in the recorded Cartesian
context. The type of the context prim is not an implicit transform reset,
so geospatially aware queries and
unaware viewers must include the same ordinary transforms. An author who wants an
absolute bake to ignore enclosing ordinary transforms authors an ordinary reset,
never a private runtime boundary.

When such a copy is referenced or assembled, the recorded context remains at the
advertised entrypoint of the copy, and an enclosing unrelated CRS does not reinterpret
the Cartesian values of the copy.
A writer changing the coordinate context explicitly re-expresses the
copy through a bake or re-authors it under the model/measurement contract.
Coordinate declarations and required precision information remain available at
stable interfaces, including above payloads where the dependency summary is needed.
Keeping these declarations at stable interfaces
follows [asset-structuring principles](https://docs.omniverse.nvidia.com/usd/latest/learn-openusd/independent/asset-structure-principles.html)
without prescribing a universal hierarchy, naming scheme or asset kind.

For sampled output, the keys of the authored `timeSamples` record the actual exported
sample schedule, and the export authors the existing stage metadata `timeCodesPerSecond`
to record the time-code scale explicitly. Each exported sample equals the
requested resolved source result at that time, subject to the stated result
bound; export is not required to reuse only the source sample times.
Observation dates and measurement values
retain their own associations and are not inferred from USD time codes.

A reader evaluates the exported authored samples under Core value resolution
in their recorded output CRS. Evaluating exported samples differs from interpolating
the original source samples before CRS conversion. In the equatorial example in requirement
20, interpolating the source longitude samples produces a surface midpoint,
but interpolating two exported ECEF endpoints
produces a chord midpoint. An exporter that claims to preserve
the original trajectory between samples must provide sufficient samples to
meet a stated bound over that time range and identify the existing reader
interpolation setting covered by that bound. A claim for linear interpolation
does not establish the held result, or conversely. Recording two sample times
alone does not establish a between-sample preservation claim.

Core defines held and linear stage interpolation, with linear as the default,
but how a reader selects that stage setting is implementation-defined. This
proposal adds no authored interpolation-mode field. Sampling-policy provenance
or a requirement to force a reader's interpolation setting would be a separate
model decision; the proposed record here establishes the actual sample times
and time-code scale, not an unrecorded sample-generation history.

## Appendix: Distinguishing examples

These cases illustrate the proposed contracts; they add no normative fields.

| Case | Distinguishing result |
|---|---|
| Same physical tower re-expressed in geographic, CC49 and Lambert-93 coordinates | Geodetic model attitude and local lengths stay physical; output grid convergence and scale come from resolution, not stored output properties. |
| Tower attitude turns 90 degrees, then a descendant translates along working-grid X | The descendant translation follows the model's turned X, while an anchor adjustment follows working-grid X; interpreting both as raw working offsets loses local conformance. |
| Two independent origins, one at 100 and its directly bound child at 20 | Relative output-coordinate difference is 80; the child does not accumulate 100 or return a reference-model-local offset. |
| Project-adjusted satellite imagery | Original pixel values, indices and native coordinates remain unchanged; queries and visualization include the same working-frame adjustment even for another output CRS. |
| Global climate domain | Measurement times remain attached to the same samples; geographic coordinate queries and geocentric scene visualization use the same locations without a global flattened surface. |
| Independently bound point-instancer prototype | Each instance retains the prototype's source georeference and applies its per-instance adjustment once; the instancer does not add a second absolute anchor. |
| Linear mesh exported after a nonlinear map | Vertex and exported-polygon bounds alone do not certify the continuous image of the original face; a requested continuous guarantee needs separate evidence. |
| Scene with an unloaded geospatial payload | The published interface retains the conservative hard Profiles claim; a consumer need not load the payload to detect dependency. |
