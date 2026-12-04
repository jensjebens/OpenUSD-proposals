# Geospatial Coordinate Reference Systems for OpenUSD

## Contributors

- **Esri** (Tamrat Belayneh, Simon Haegler)
- **Nvidia** (Aaron Luk)
- **Trimble** (Sébastien Vielliard)
- The case study, the WKT encoding section and the runtime coordinate
  transformation section are Sébastien Vielliard's work.
- Also draws on work by David de Koning, Sébastien Vielliard, Simon Haegler
  and Tamrat Belayneh in the AOUSD AECO Interest Group.

## Introduction

This proposal introduces first-class support for
**Geospatial Coordinate Reference Systems (CRS)** in OpenUSD.
It proposes schemas for CRS definition, CRS binding and external association.
With these schemas, a USD scene can declare
*where on a celestial body* its 3D content is located.
That declaration makes the scene interoperable with
geographic information system (GIS),
architecture, engineering, construction and operations (AECO), digital twin
and simulation workflows that require real-world positioning.

In the proposed design,
a CRS definition is stored as an Open Geospatial Consortium (OGC)
Well-Known Text (WKT) string on a typed prim,
and an applied schema associates that CRS with content in the composed scene.
For model placement, the authored position and the geospatial model attitude
are the inputs to CRS resolution. Convergence, distance scale and distortion
are results that resolution computes. Ordinary USD transforms adjust the resolved placement.
A non-visual dataset associates its native coordinate domain with the same CRS
definitions, whether or not the dataset is also visualized.
Child prims inherit the CRS binding of their parent,
and a runtime reprojection pipeline transforms geometry
between different CRSs within a single composed stage.

This proposal comes from work
in the Alliance for OpenUSD (AOUSD) AECO Interest Group,
with contributions from Esri, NVIDIA and Trimble.

## Motivation

### The geospatial gap in OpenUSD

OpenUSD is a scene description framework
that supports geometry, materials, lighting and physics.
It has no mechanism to record
*where a scene is located in or on a celestial body*.

A building model authored in USD can describe its shape,
appearance and internal structure in detail,
but USD has no standard way to say
"this building sits at 34.0561°N, 117.1956°W"
or "these coordinates are in UTM zone 11N."

The requirement is common.
Every AECO project, every digital twin,
every GIS visualization and every urban simulation
needs to place 3D content at real-world coordinates.
Without a standard mechanism, each tool and pipeline
invents its own custom metadata.
That metadata is lost when a scene passes from one tool to another,
which prevents interoperability between the tools.

### The expanding scope of USD

USD was originally designed for film production workflows,
where scenes exist in an abstract coordinate space
and absolute position on the Earth is irrelevant.

Through the AOUSD, USD adoption is expanding into AECO, GIS, defense,
simulation and digital twin applications,
and these applications depend on geospatial positioning.
These industries routinely work with coordinate reference systems,
and their tools (ArcGIS, QGIS, FME, Bentley, Trimble, etc.)
all require CRS metadata on imported geometry.

glTF already has a proposal for its own geospatial extension.
USD is under evaluation as a potential foundation for
IFC 5 (Industry Foundation Classes).
OpenUSD must provide a standard answer
to the question "where is this scene?"

## Problem statement

### Placing 3D content on a celestial body

Placing a 3D model at a real-world location needs three things.

1. **A Coordinate Reference System (CRS)** that defines
   the mathematical relationship between coordinates and positions
   on the Earth's surface (e.g., "UTM zone 11N" or "WGS 84 geographic").

2. **Coordinates** in that CRS
   (e.g., Easting = 481,948.63 m, Northing = 3,768,393.52 m).

3. **A binding mechanism** that associates the CRS
   with the geometry in the scene graph.

USD currently provides none of these as first-class features.
Users fall back to custom metadata, primvars
or out-of-band sidecar files to record this information.
USD's composition engine, rendering pipeline and standard tooling
do not interpret the CRS information in any of these.

### Consequences of missing CRS support

1. **CRS metadata is lost at interchange boundaries.**
   Tools routinely strip CRS metadata stored in `customData`
   or in proprietary attributes
   during USD export and import cycles.

2. **USD has no standard for CRS inheritance.**
   Without a defined inheritance model,
   either every prim in a large scene holds its own copy of the CRS metadata,
   or each tool implements ad-hoc logic
   to resolve which CRS applies to a prim.

3. **Large coordinates lose precision in `float32` storage.**
   A Universal Transverse Mercator (UTM) easting of 481,948 m
   exceeds the useful range of `float32`,
   and implementations store it in a `point3f` array anyway,
   because USD has no rule against it.
   Scenes that look correct on paper
   then show visible jitter and drift.

4. **Multi-CRS composition is undefined.**
   For example, a cross-state pipeline spans UTM zones 11 and 12,
   and a regional twin draws on imagery, terrain and vectors
   that each arrive in their own CRS.
   Today the only way to put these datasets on one stage
   is to convert all of them first,
   and the largest projects cannot afford that cost.

5. **Industry adoption is blocked.**
   GIS vendors, AECO tool makers and digital twin platforms
   cannot fully adopt USD without a standard way to express a CRS,
   because CRS support is a foundational requirement of their workflows.

## Background: Coordinate Reference Systems

This section introduces geospatial concepts for readers who are new to them.

### Families of CRS

Every encoding used in this proposal is based on the model in
ISO 19111:2019 (*Referencing by coordinates*).
In that model, a CRS is a **coordinate system**, made of axes with directions
and units, attached to a **datum** that fixes those axes to the Earth.
OGC WKT 2 is the text serialization of the ISO 19111 model,
and EPSG codes identify well-known CRS instances.

| Family | Coordinate system | Origin | Typical use | Example |
|--------|-------------------|--------|-------------|---------|
| **Geographic** | `CS[ellipsoidal]`, angular + height | Ellipsoid | GNSS output, web mapping, global exchange | WGS 84 (EPSG:4979) |
| **Geocentric** | `CS[Cartesian, 3]`, linear | Earth's centre of mass | GNSS processing, datum transformation | ITRF2020 (EPSG:9988) |
| **Projected** | `CS[Cartesian, 2]`, linear | Projection false origin | National mapping, GIS, civil engineering | UTM zone 11N (EPSG:32611) |
| **Engineering** | `CS[Cartesian, 2\|3]`, linear | Arbitrary, stated by the datum | BIM and CAD authoring, plant layouts | Construction site grid |

A projected CRS always contains a base geographic CRS, a projection method
(e.g., Transverse Mercator, Lambert Conformal Conic) and its parameters.
An engineering CRS has no geodetic relationship of its own,
and gains one only when it is anchored.
Architects author in an engineering CRS from the first day of a project.

A **derived CRS** is a CRS of any of these families that is obtained
from another CRS by a named conversion.
Examples are a site calibration over a projected CRS
and a topocentric plane over a geographic CRS.
A derived CRS is a complete CRS,
not a transformation layered on another CRS.

#### Grid and ground coordinates

A projection cannot flatten a curved surface without distorting it.

The distortion affects distances. The **combined scale factor** is the
projection's **grid scale factor** times the **elevation factor**.
The elevation factor accounts for the survey being measured at the height
of the site, while the projection is computed on the ellipsoid.
A **grid** coordinate includes that distortion; a **ground** coordinate
matches a tape measure on site. For example, at control point 2 in the
supplied France sample (48.8193987692° N, 2.4702269726° E, ellipsoidal
height 81.0525 m), the grid scale factor of Lambert-93 is 0.999865792
and the elevation factor is 0.999987298.
These two factors give a combined scale factor of 0.999853092 (−146.9 ppm),
so a kilometre on the ground is about 999.853 m on the grid.

The distortion also affects directions. **Grid convergence** is the angle
between grid north, which is the northing axis of the projection, and true north.
At the same Lambert-93 control point, the sample gives a grid convergence of
−0.3844°, about 23 arcmin in magnitude.
Confusing grid north with true north there gives about 6.7 m of lateral offset
over a kilometre.
A bearing read off a national grid is a grid bearing.
Grid north and grid bearings are defined by the axes of the projected CRS.
They do not assign north to a particular USD stage axis,
and they do not redefine the geodetic attitude of a model.
This proposal specifies those mappings under
[geospatial model attitude and stage axes](#geospatial-model-attitude-and-stage-axes).

A project chooses between grid and ground coordinates according to the
distortion it can accept. Survey and construction work can use a national or
state grid directly where the grid's distortion is acceptable, and a ground
system, such as the Westminster site calibration, where it is not.
Regional GIS may use projected grids or geographic coordinates.
A CRS defines how coordinates are interpreted and the directions of its axes.
It does not give the position or geodetic attitude of an individual model.

### CRS encodings: OGC WKT, EPSG, and WKID

A CRS can be identified in several encodings.

| Encoding | Description | Example |
|----------|-------------|---------|
| **EPSG code** | Integer ID from the geodesy registry of the International Association of Oil & Gas Producers (IOGP) | `32611` |
| **WKID** | Well-Known ID: the same kind of integer ID, used by Esri, including Esri-specific codes beyond EPSG | `32611` |
| **OGC WKT** | Self-contained text string defining the full CRS (ISO 19162:2019) | `PROJCRS["WGS 84 / UTM zone 11N", ...]` |
| **PROJ string** | Compact string for the PROJ library | `+proj=utm +zone=11 +datum=WGS84` |

This proposal uses **OGC WKT 2** (ISO 19162:2019)
as the canonical CRS encoding,
with EPSG authority identifiers embedded within the WKT via `ID["EPSG", code]`.

### 3D CRS types

Under this proposal, a CRS used for 3D model placement must give three
coordinate components and a computable link to a geodetic datum, so that every
position recorded in the CRS can be converted to a geodetic position.
The definition of the third component depends on the CRS type.
It is an axis of the geocentric frame, an ellipsoidal height, or a height in a
declared vertical CRS. A 2D CRS is not a complete definition, although a reader
adapts a 2D CRS with the default vertical reference described below. A local
grid tied to the Earth only by text does not qualify. Supporting a CRS type also
requires the component and placement-basis conventions that this proposal
specifies in the [detailed design](#detailed-design).

The types below run from global to local.

| Type | WKT 2 | Components | Third component | Link to the geodetic datum | Coordinate space |
|------|-------|------------|-----------------|----------------------------|-------------------|
| **Geocentric (ECEF)** | `GEODCRS`, `CS[Cartesian, 3]` | X, Y, Z | Cartesian axis; no height | Direct | GLOBE |
| **Geographic 3D** | `GEOGCRS`, `CS[ellipsoidal, 3]` | longitude, latitude, height | Ellipsoidal height | Direct | — (angular) |
| **Geographic compound** | `COMPOUNDCRS` (`GEOGCRS` 2D + `VERTCRS`) | longitude, latitude, height | Gravity-related height | Direct; ellipsoidal height through the vertical datum's geoid model | — (angular) |
| **Projected compound** | `COMPOUNDCRS` (`PROJCRS` + `VERTCRS`) | easting, northing, height | Gravity-related height | Map projection of the base geographic CRS | GRID |
| **Topocentric** | Derived from a `BASEGEOGCRS`, EPSG 9837 | east, north, up | Up along the ellipsoid normal at the origin | Tangent plane at a stated latitude, longitude and height | GROUND |
| **Local site, calibrated** | `DERIVEDPROJCRS`, EPSG 9624 (+ EPSG 1046 vertical) | site X, Y, Z | Calibrated height | Affine fit over a projected compound CRS | GROUND |
| **Local site, engineering only** | `ENGCRS` with `EDATUM[ANCHOR[...]]` | site X, Y, Z | Arbitrary | Free text only: **not computable** | GROUND |

In the Coordinate space column, **GLOBE** means lengths in a single Cartesian
frame for the whole Earth, **GRID** means lengths in a map projection, and
**GROUND** means lengths measured on site
(see [grid and ground coordinates](#grid-and-ground-coordinates)). These labels
name interpretations of CRS coordinates; they do not define ordinary USD scene units.
The engineering-only local site CRS in the last row is the native state of a
BIM export. Content in that CRS can be placed once a site calibration derives
the CRS from a projected CRS, which is how ISO/TS 15143-4 models
a worksite localization (site calibration).

The kind of value that a CRS may describe depends on the property that holds
the value, not on the CRS type. Under this proposal, a source position may be
recorded in any of the computable types above, in the units that the WKT
declares, for example degrees and metres for a geographic CRS. Geometry
positions and ordinary xformOp translations are lengths in scene units.
Under proposed [requirement 12](#functional-requirements), an angular
coordinate is never read as a scene distance. Under proposed
[requirement 21](#functional-requirements), a resolution that cannot be
completed is a detectable failure and does not place content. This includes
an out-of-domain or non-finite result on a geographic path.

The 2D UTM examples in [Detailed design](#geospatialcrs-typed-schema) and
[Appendix A](#wgs-84--utm-zone-11n-epsg32611) illustrate horizontal CRS definitions,
which can be components of a complete 3D definition. Writers should author a
complete 3D CRS. When the vertical component is missing, as in these examples,
the proposed default vertical reference applies. A reader interprets the third
component as an EGM2008 gravity-related height (EPSG 3855) in the linear unit
of the horizontal CRS (metres for a geographic CRS), as if the WKT were the
compound of the horizontal CRS and EGM2008 height. The reader reports a warning
when it applies this interpretation, or fails visibly if it cannot honor this
interpretation. A reader must not infer zero height or an ellipsoidal height.
The default vertical reference does not define a separate 2D model-placement
mode; horizontal measurement domains are specified under
[external measurement association](#external-measurement-association).

#### Reported height model

Under this proposal, a consumer reports the height interpretation of a
resolved result, so that the client does not re-derive the interpretation from
the WKT. The reported height model is a query result, not an authored property.
The proposed `crs:wkt` attribute remains the only authored source of the
vertical reference.

| Reported field | Values | Meaning |
|---|---|---|
| `heightModel` | `gravityRelated`, `ellipsoidal`, `none` | How the third component is defined. `none` for a geocentric frame, which has no height axis. |
| `heightReference` | identifier or name taken from the WKT, or `EPSG:3855` when assumed | The vertical CRS or ellipsoid the height is measured from — for example `EPSG:3855` (EGM2008 height), or the base ellipsoid and its datum realization. |
| `heightUnit` | the WKT length unit, or the horizontal CRS's linear unit when assumed | Unit of the third component. |
| `heightReferenceSource` | `declared`, `assumed` | Whether the reference came from the authored WKT or from the default vertical reference above. |

The reported height model describes the source CRS.

A reader that applied the default vertical reference reports `assumed` and
emits the warning required above. A reader must not present an assumed
reference as a declared one. A consumer can always distinguish `declared`
from `assumed`.

The reported height model mirrors the coarse `heightModelInfo` metadata in
OGC Indexed 3D Scene Layers (I3S)
([17-014r9](https://docs.ogc.org/cs/17-014r9/17-014r9.html), 7.2 Height
Models). I3S defines `heightModelInfo` so that a client can decide quickly,
without parsing WKT, whether the vertical interpretation of a layer matches
a basemap. In this proposal the same information is computed, not authored,
so the reported height model cannot drift from the WKT that it describes.

For dynamic datums, a CRS definition can include a frame reference epoch in
`DYNAMIC[FRAMEEPOCH[...]]`. A coordinate epoch is a separate concept. The
`COORDINATEMETADATA` wrapper with `EPOCH[...]` illustrates
[roadmap question 15](#roadmap-question-15-coordinate-epochs),
which is outside the initial CRS-only scope.
## Case study for the WGS 84 approach

WGS 84 (EPSG:4326) became the dominant geographic CRS mainly because GPS uses it natively: every GPS receiver outputs coordinates in this datum. It is a global geodetic reference, so unlike national datums it works anywhere on Earth with one definition. Web mapping reinforced that position. GeoJSON mandates WGS 84, and most APIs and OGC standards default to it. Because WGS 84 is a simple longitude/latitude geographic CRS, its coordinates are human-readable and easy to re-project.

### Eiffel Tower example

OpenUSD currently relies on stage-level metadata to relate virtual space to physical space. Consider a high-fidelity model of the Eiffel Tower.

- The model is authored at a scale of `metersPerUnit = 1.0`.
- The model is Y-up, a common legacy default in many digital content creation (DCC) tools.
- Vertex positions use 32-bit single-precision floats (`float3`).
- The center of the square base is placed at `(0,0,0)`, to avoid the "floating-point jitter" that large coordinate values cause.

![Eiffel Tower](./eiffel_tower.png)

### WGS 84 georeferencing approach

NVIDIA Omniverse introduced the [omniGeospatial](https://docs.omniverse.nvidia.com/kit/docs/omni.usd.schema.geospatial/0.0.1/USD_SCHEMAS.html) schema and a [Hydra plugin](https://github.com/NVIDIA-Omniverse/OpenUSD-plugin-samples/tree/main/src/hydra-plugins#creating-a-custom-hydra-20-scene-index-for-geospatially-aware-transforms) for it. With them, a model such as this one is georeferenced by applying `WGS84ReferencePositionAPI` to a parent `Xform` prim.

The applied `WGS84ReferencePositionAPI` establishes a global anchor at the following position.

- Latitude: 48.8584 N
- Longitude: 2.2945 E
- Altitude: 33.0 m (height above the WGS84 ellipsoid)

A runtime engine then converts that position to Earth-Centered, Earth-Fixed (ECEF) coordinates and rotates the result into a Local Tangent Plane, such as East-North-Up (ENU).

### Limitations of only using a WGS 84 anchor point

A single WGS 84 anchor point is likely sufficient for visual effects work, but it is inadequate for high-precision survey and construction, for two main reasons.

1. The datum is ambiguous. The term "WGS84" technically denotes a datum ensemble, whose inherent accuracy is low, at approximately 2 meters. WGS84 coordinates are dynamic: they change over time with tectonic plate motion, by up to 10 cm per year. For WGS84 coordinates to be accurate, they must be provided with the corresponding realization and measurement epoch (e.g., "WGS 84 (G2296) at epoch 2026.25"). Standard USD schemas currently do not support recording that realization and epoch.

2. The axis orientation is imprecise. The current definition of "USD North" is not precise enough to align with the "True North" of a national geodetic Coordinate Reference System (CRS). Furthermore, AECO projects often require heights to be referenced to the geoid (orthometric height) for gravity-dependent systems, such as drainage. Current USD methods cannot align precisely with a local vertical system such as IGN 69, or with a map projection such as Lambert 93. IGN 69 and Lambert 93 are, for example, the official systems used for AECO projects in France.

## Encoding the CRS: OGC WKT 2 (ISO 19162:2019)

We propose adding support to the OpenUSD schemas for describing the Coordinate Reference System (CRS) as a self-contained [WKT v2.1.11](https://docs.ogc.org/is/18-010r11/18-010r11.pdf) string ("Well-known text representation of coordinate reference systems"). WKT v2.1.11 is equivalent to [ISO 19162:2019](https://www.iso.org/standard/76496.html).

This section covers the encoding only.
[Design overview](#design-overview) and [Detailed design](#detailed-design)
below describe the proposed schema that stores the WKT string,
and how a CRS is bound to the scene graph.

WKT 2 has three benefits for this purpose.

- WKT 2 is a mature, ISO-compliant format, widely adopted in GIS and engineering.
- WKT 2 is self-contained. A WKT 2 string encodes the CRS definition (ellipsoid, datum, projection, and units) in a single string, so reading that definition requires no registry lookup. Computing a transformation may still need the transformation engine's operation database or grids.
- WKT 2 supports an accurate definition of any Coordinate Reference System.

### WKT examples

The two examples below contrast a local tangent-plane CRS with a calibrated survey
grid. The coordinate axes in each example belong to the CRS and are independent
of the USD stage axes.
The build checks each example's grammar and its stated axis and unit meaning.
A successful parse alone does not prove that an engine can perform every
requested operation.
Reference encodings of common CRS types are in
[Appendix A](#appendix-a-wkt-examples).
These examples are formatted for readability, and that pretty-printing is not
the stored normal form. Conforming authored tokens use the proposed
[WKT string normalization profile](#wkt-string-normalization) under question 10.

#### WGS 84 ENU (east-north-up) local tangent plane

The following WKT string defines, as a shared coordinate system, the same
georeference that the [case study](#case-study-for-the-wgs-84-approach)
authors as a scene-level position with `WGS84ReferencePositionAPI`.
The CRS is a 3D local coordinate system centered at the Eiffel Tower,
with east, north and up axes.
The proposed CRS placement attributes on a model, which are separate from the
CRS definition, locate the model within that CRS.
Under the [decision on question 2](#decision-on-question-2-crs-placement-attributes),
ordinary USD transforms apply after CRS placement and resolution.
Under requirement 2, the CRS definition and the model placement keep their
distinct roles. The decision on question 4 governs conformance of authored
units and up axis. [Position components](#position-components) specifies the
proposed initial component profile and its extension boundary. See
[Stage metadata](#stage-metadata-metersperunit-and-upaxis).

```lisp
GEODCRS["Local Tangent Plane at Eiffel Tower",
    BASEGEOGCRS["WGS 84",
        DATUM["World Geodetic System 1984",
            ELLIPSOID["WGS 84", 6378137, 298.257223563, LENGTHUNIT["metre", 1]],
            ID["EPSG", 6326]],
        ID["EPSG", 4979]],
    DERIVINGCONVERSION["Topocentric at Eiffel Tower",
        METHOD["Geographic/topocentric conversions", ID["EPSG", 9837]],
        PARAMETER["Latitude of topocentric origin", 48.8584,
            ANGLEUNIT["degree", 0.0174532925199433], ID["EPSG", 8834]],
        PARAMETER["Longitude of topocentric origin", 2.2945,
            ANGLEUNIT["degree", 0.0174532925199433], ID["EPSG", 8835]],
        PARAMETER["Ellipsoidal height of topocentric origin", 33.0,
            LENGTHUNIT["metre", 1.0], ID["EPSG", 8836]]],
    CS[Cartesian, 3],
    AXIS["east (E)", east], AXIS["north (N)", north], AXIS["up (U)", up],
    LENGTHUNIT["metre", 1]]
```

#### Derived CRS with affine site calibration

This supplied Westminster survey example defines site easting, northing and
height in US survey feet. The horizontal affine calibration (EPSG 9624) derives
from NAD83(2011) / Colorado Central. The vertical offset and slope (EPSG 1046)
derive from NAVD88 height. The vertical operation includes the evaluation point,
and the horizontal CRS in which that point's latitude and longitude are given.
All of these values belong to the CRS definition. None of them is a USD scene
axis, an object placement or a computed projection property.
Under requirement 15, the writer handles stage units and up direction separately.

```lisp
COMPOUNDCRS["Westminster site grid + site height",
    DERIVEDPROJCRS["Westminster site grid",
        BASEPROJCRS["NAD83(2011) / Colorado Central (ftUS)",
            BASEGEOGCRS["NAD83(2011)",
                DATUM["NAD83 (National Spatial Reference System 2011)",
                    ELLIPSOID["GRS 1980",6378137,298.257222101,LENGTHUNIT["metre",1]],
                    ID["EPSG",1116]],
                PRIMEM["Greenwich",0,ANGLEUNIT["degree",0.0174532925199433]],
                ID["EPSG",6318]],
            CONVERSION["SPCS83 Colorado Central zone (US survey foot)",
                METHOD["Lambert Conic Conformal (2SP)",ID["EPSG",9802]],
                PARAMETER["Latitude of false origin",37.8333333333333,
                    ANGLEUNIT["degree",0.0174532925199433],ID["EPSG",8821]],
                PARAMETER["Longitude of false origin",-105.5,
                    ANGLEUNIT["degree",0.0174532925199433],ID["EPSG",8822]],
                PARAMETER["Latitude of 1st standard parallel",39.75,
                    ANGLEUNIT["degree",0.0174532925199433],ID["EPSG",8823]],
                PARAMETER["Latitude of 2nd standard parallel",38.45,
                    ANGLEUNIT["degree",0.0174532925199433],ID["EPSG",8824]],
                PARAMETER["Easting at false origin",3000000,
                    LENGTHUNIT["US survey foot",0.304800609601219],ID["EPSG",8826]],
                PARAMETER["Northing at false origin",1000000,
                    LENGTHUNIT["US survey foot",0.304800609601219],ID["EPSG",8827]],
                ID["EPSG",15314]],
            ID["EPSG",6428]],
        DERIVINGCONVERSION["Westminster site calibration (horizontal)",
            METHOD["Affine parametric transformation",ID["EPSG",9624]],
            PARAMETER["A0",503.9253920478007,LENGTHUNIT["US survey foot",0.304800609601219],ID["EPSG",8623]],
            PARAMETER["A1",1.000231041946945,SCALEUNIT["coefficient",1],ID["EPSG",8624]],
            PARAMETER["A2",-0.00020126312919239097,SCALEUNIT["coefficient",1],ID["EPSG",8625]],
            PARAMETER["B0",-546977.9701600745,LENGTHUNIT["US survey foot",0.304800609601219],ID["EPSG",8639]],
            PARAMETER["B1",0.00020126312919239097,SCALEUNIT["coefficient",1],ID["EPSG",8640]],
            PARAMETER["B2",1.000231041946945,SCALEUNIT["coefficient",1],ID["EPSG",8641]]],
        CS[Cartesian,2],
            AXIS["site easting (E)",east,ORDER[1],LENGTHUNIT["US survey foot",0.304800609601219]],
            AXIS["site northing (N)",north,ORDER[2],LENGTHUNIT["US survey foot",0.304800609601219]]],
    VERTCRS["Westminster site height",
        BASEVERTCRS["NAVD88 height (ftUS)",
            VDATUM["North American Vertical Datum 1988",ID["EPSG",5103]],
            ID["EPSG",6360]],
        DERIVINGCONVERSION["Westminster site calibration (vertical)",
            METHOD["Vertical Offset and Slope",ID["EPSG",1046]],
            PARAMETER["Ordinate 1 of evaluation point",39.89815166091368,
                ANGLEUNIT["degree",0.0174532925199433],ID["EPSG",8617]],
            PARAMETER["Ordinate 2 of evaluation point",-105.11508529887352,
                ANGLEUNIT["degree",0.0174532925199433],ID["EPSG",8618]],
            PARAMETER["Vertical Offset",1.7355492174519394,
                LENGTHUNIT["US survey foot",0.304800609601219],ID["EPSG",8603]],
            PARAMETER["Inclination in latitude",-18.196450752028323,
                ANGLEUNIT["arc-second",4.84813681109536E-06],ID["EPSG",8730]],
            PARAMETER["Inclination in longitude",-11.949966705964858,
                ANGLEUNIT["arc-second",4.84813681109536E-06],ID["EPSG",8731]],
            PARAMETER["EPSG code for Horizontal CRS",6318,ID["EPSG",1037]]],
        CS[vertical,1],
            AXIS["site height (H)",up,LENGTHUNIT["US survey foot",0.304800609601219]]]]
```

## Terms

The Background section above explains the geodesy.
This section defines the words this proposal uses for its own constructs,
and distinguishes several words that mean different things
in the industries this proposal serves.

### Terms this proposal defines

A **CRS binding** is a proposed association between a named CRS
and the content of a prim and its subtree, down to the next direct binding.
A CRS binding gives explicitly identified CRS positions their coordinate meaning.
It does not turn ordinary model offsets, or every vector-valued property,
into absolute CRS coordinates.

An asset's **native CRS** is the CRS in which the asset's currently authored
coordinates are expressed.
The native CRS gives those coordinate values their meaning.
It is not a record of earlier CRSs or of the asset's conversion history.

An **anchor** is the model-placement prim at which CRS coordinates enter a scene.
The anchor's own location is a position in the CRS bound to the anchor.
Model geometry beneath an anchor, up to but excluding any nested anchor,
has no CRS coordinates of its own.
That geometry is positioned relative to the anchor by offsets in ordinary scene units.
Under the [decision on question 11](#decision-on-question-11-coordinate-domains-and-property-roles),
measurement-coordinate properties have a separate role.
The constraints on which CRS an anchor may be bound to are a design question,
not part of the term.

A **position** is a coordinate in a CRS, and an **offset** is a distance
from another prim, in scene units.
An anchor's location is a position. Model geometry beneath an anchor,
up to but excluding any nested anchor, uses offsets.

**Resolution** is the proposed computation that takes a composed stage and
determines where each prim is located in one output CRS.
A runtime performs resolution.

The **target CRS** is the CRS in which a resolution produces its output.
How the target CRS is chosen is not part of the term.

An instance's **placement** is its position, its orientation and any
instance-specific scale within a CRS.
Placement records a real-world decision about an instance.
A placement may come from a survey or from adjustments that align the instance
with better-known features, and it can differ from instance to instance.

**Conformance** is a correction for the authoring conventions of a source asset,
which are its up axis, its units and the orientation in which it was modelled.
Conformance is not survey data.
Conformance is identical for every instance of that asset,
and the asset stays reusable because conformance is kept separate from placement.

### Terms that collide

The industries this proposal serves use the word **base** for three different things,
and this proposal never uses the word unqualified.

- In GIS practice, a **project's base CRS**
  is the CRS in which a project works and into which the project brings its data.
  When resolution produces that project's working coordinates,
  the project's base CRS is the target CRS.
  A consumer that selects another output CRS follows the
  [decision on question 8](#decision-on-question-8-consumer-selected-output-context).
- In WKT 2, **`BASEGEOGCRS`**
  is the geographic CRS from which a projected or derived CRS is built.
  It is nested inside a CRS definition, not above a project.
- In surveying practice, a **project base point**
  is a point on the ground, not a CRS.

The word **local** has two established and incompatible uses.

- In AECO, a **local CRS** is a project or construction grid.
  Such a grid is a flat Cartesian grid agreed for a site,
  with its own origin and with axes that follow the construction drawings.
  Distances on the grid can include scale distortion relative to ground distances.
  This proposal calls such a grid a **project grid**.
- In GIS, **local** often means a topocentric CRS such as
  east-north-up (ENU), whose horizontal axes define a tangent plane.
  The vertical component of a topocentric CRS retains the departure from that plane,
  and flattening the surface onto the plane discards that departure.
  This proposal calls such a CRS a **topocentric CRS**.

A topocentric CRS and a surface flattened onto its tangent plane
are different representations.

In ISO/TS 15143-4 and in construction machine control,
**site calibration** (**localization**) is the operation of relating
a site's working coordinates to a geodetic CRS.
The [decision on question 7](#decision-on-question-7-site-calibration)
sets how a CRS definition and binding represent site calibration.

The **reference epoch** of a dynamic datum is the date to which the datum's
defining parameters refer. A **coordinate epoch** is the date at which
the positions in a coordinate set apply.
Neither epoch is the time sample used to animate content in a scene.
Likewise, a measurement's observation or forecast time supplies neither epoch
unless that relationship is explicitly recorded.

## Design overview

### Principles

The proposed design follows eight principles.

1. The design is **industry-agnostic**.
   The CRS mechanism must serve GIS, AECO, media and entertainment (M&E), simulation,
   and defense equally — no single industry's conventions are privileged.

2. CRS definitions are **self-contained**.
   The composed scene must contain the CRS information needed to interpret its coordinates
   without relying on external registry lookups at runtime.

3. The design is **composition-friendly**.
   CRS definitions and bindings must compose correctly
   through all USD composition arcs (references, sublayers, inherits, etc.).

4. CRS bindings are **inherited**.
   A CRS binding applies to a subtree.
   Any prim that needs a different CRS has a binding of its own,
   and that binding applies to the prim's own subtree.

5. The design is **precision-aware**.
   Geospatial magnitude is never placed
   in storage that cannot hold it.
   Where a format constrains precision,
   the design keeps the large values out of that format,
   so authors are not asked to accept the loss.

6. The design causes **minimal disruption**.
   It makes no changes to existing USD schemas or core APIs.
   The proposed geospatial schemas are additive and optional.

7. The design is **extensible**.
   Third-party CRS libraries (PROJ, GDAL, Esri, Trimble)
   can supply coordinate operations. The proposal specifies data and observable
   runtime behavior, including validation and resolved queries. It does not
   prescribe callable interfaces or a particular implementation architecture.

8. The design is **interoperable**.
   The design should facilitate round-trip exchange
   with glTF (geospatial extension), IFC, CityGML, and OGC 3D Tiles.
### Functional requirements

<!--
Editing note for this section, for people and for agents alike.

Requirement numbers are identifiers, frozen at the review baseline of the pull
request that introduced this section. Other documents, comments and test
fixtures cite them.

- Do not renumber, and do not insert a requirement between two existing numbers.
- A new requirement takes the next unused number and is placed under
  the group heading it belongs to, even where that breaks the numeric sequence
  within that group.
- A withdrawn requirement keeps its number and its title; its sentence is
  replaced by "Withdrawn." and one line saying why.
- When citing a requirement anywhere outside this file, give number and title
  together: "requirement 21, Never placed by a guess".
- Each requirement is one sentence. The italic text after it is a case from
  practice and carries no requirement of its own. Requirements state observable
  outcomes; any required encoding constraint must be explicit and reviewed.
- Do not decide an open question in Terms or in a requirement. The table at the
  end of this section names the requirements each open question is decided
  against; the decision is made there, not here.

Existing identifiers remain unchanged through merge and the follow-up review.
-->

This section states what a solution has to do,
including the WKT encoding constraints that this proposal adds
in requirements 2 and 31.
An implementation is checked against these requirements,
and a design change is argued by whether the change serves one of them.
Questions left open by the discussion are decided the same way.
The table at the end of this section names, for each open question,
the requirements it is decided against.

Each requirement is one sentence.
The italic text that follows it is rationale or a case from practice,
and states no requirement of its own.

These requirements constrain the geospatial data model and normative runtime
behavior, including resolved queries; they do not prescribe callable APIs or
an implementation architecture. Retained design sketches and prototype code
later in this document do not settle the open questions or establish that
the model is complete. An applied API schema is a USD data-model category,
distinct from a callable programming interface.

#### Initial scope and roadmap

The initial scope of this proposal covers georeferencing, multi-CRS assembly,
CRS-aware model placement and non-visual measurement workflows.
Within that scope, this proposal uses CRS-only WKT as the
authored authority for each CRS definition. The Colorado
site-grid/State Plane + NAVD88 and France CC49/Lambert-93 examples illustrate
site calibration and assembly. The examples impose no limit on geographic extent or
dataset size; the city and global analytical cases under requirement 30 remain
part of the functional requirements.

The scene supplies the source CRS definitions and coordinate/placement data;
the consumer selects the output CRS under requirement 16. The transformation
engine chooses applicable geodetic operations and manages their resources,
including datum or height grids, while respecting the authored CRS definitions.
A non-epoch transformation is not excluded merely because it needs a grid or
an operation database. An engine unable to perform the requested transformation
reports failure under requirement 21; its operation choice and accuracy are
observable under requirement 28. This proposal does not require every engine to support
every CRS, and does not prescribe an engine's algorithms, catalog or resource distribution.

Coordinate-epoch representation, interpretation and epoch-dependent resolution
are deferred to roadmap question 15. CRS frame-reference-epoch information,
measurement/observation times and USD time-sampled content retain their distinct
meanings, and none of the three supplies a coordinate epoch that the scene does not record.
Epoch-dependent requests
are unsupported in the initial scope, even if an engine could compute them;
silently dropping epoch information or selecting a default epoch does not meet
requirement 21.

Authoring the selection or pinning of a coordinate operation, model or resource
in the scene is separate roadmap work; the initial scope adds no USD properties
for such a selection. Resources that an engine selects and CRS information
authored in the scene are separate authorities.
Choices made for the initial model must keep a path open to scene-authored
selection and pinning, and to coordinate epochs.
The epoch sketches retained in this document describe roadmap candidates,
not initial conformance obligations.
The placement fields and the WKT string normalization profile
later in this document are concrete proposals under review;
neither is a missing definition.
The question table identifies the complete proposed contracts
for frames, coordinate roles and declarations.
Proposing a definition and agreeing to it are distinct steps.

**The CRS itself**

1. **Self-contained definitions.**
   A CRS recorded in a scene can be read from the scene alone,
   without a lookup against an external registry.

   *A 2D State Plane zone has a registry code.
   The compound CRS of that zone, its current realization and its vertical datum
   often has none, so an identifier alone cannot name the system
   that the data is actually in.
   A code that does exist can be missing or differently versioned
   when the scene is next opened.
   This requirement applies to the CRS definition. The coordinate operation
   between two CRSs may need resources that the scene does not contain,
   such as a datum grid; requirement 21 defines the outcome in that case.*

2. **Defined once, and describing no object.**
   A complete CRS definition that is used in many places
   is authored once and referenced, describes no object-specific placement,
   orientation or scale, and has its authored WKT as the sole authored authority
   for the information that the WKT determines.

   *The unit of sharing is a complete WKT value within a layer stack.
   The components embedded in a WKT value do not compose independently.
   An override of the WKT replaces the complete value
   and can mask a later correction in a weaker layer.
   Extracting information for a query or cache does not create another authored
   authority, and normalizing the WKT text does not reveal which separate
   definitions were intended to change together.
   A site calibration and an asset placement can involve the same arithmetic —
   an origin, a rotation, a scale — so their roles must remain distinguishable.
   A calibration defines the shared coordinate system; a placement puts a
   particular object in it.*

3. **Datum, realization and epoch.**
   The datum realization, and any frame reference epoch that a CRS defines,
   can be identified from the scene without inferring a coordinate epoch
   for the coordinates.

   *The reference epoch of a dynamic reference frame and the coordinate epoch
   of a coordinate set expressed in that frame are different quantities.
   An ITRF2020 definition has a frame reference epoch of 2015.
   That epoch describes the frame; it is not the epoch of every coordinate set
   expressed in the frame.
   An observation timestamp or a USD time code does not by itself establish
   the coordinate epoch either. Representation and interpretation of coordinate
   epochs are roadmap work under question 15, outside the initial scope.*

4. **A site's own grid is a CRS like any other.**
   A project grid, agreed once for a site and defined by its origin, orientation
   and scale relative to a geodetic or projected CRS and, where applicable,
   by its heights relative to a vertical CRS, can be the CRS in which content
   is expressed, and content in a project grid needs nothing that content
   in a national grid does not.

   *Construction work uses a ground system.
   A ground system has an origin on the site,
   axes along the construction drawings instead of grid north,
   and a scale of one, so that a metre in the field is a metre in the system.
   Such a grid typically has the coordinates (1000, 1000) at its origin
   so that no coordinate on site is negative.
   These values are properties of the site, shared by every discipline on it.
   Placing the ground system in the world takes an affine adjustment
   horizontally and an inclined plane vertically.
   When the grid's definition includes that relation,
   a reader can tell grid distances from ground distances.
   Relating a site's grid to the world in this way is site calibration,
   sometimes called localization. A derived CRS for the site contains
   its base CRS and the conversion that defines the site's grid.
   An engineering CRS with no known relation to an Earth-referenced system
   does not establish an Earth location. Site calibration defines a shared
   coordinate system, not the placement of an individual model.*

<!-- Start a separate list so the new identifier renders as 31. -->

31. **Same definition, same meaning.**
    Writers author CRS definitions in the WKT string normal form that this
    proposal prescribes, in which the specified lexical variants normalize
    to identical text without loss of represented information or changed
    coordinate interpretation, while comparisons keep the identity of
    serialized definitions distinct from CRS equivalence, and different
    normalized text does not by itself establish a different CRS meaning
    or a necessary transformation.

    *One writer produces compact WKT and another adds indentation and line breaks;
    OGC WKT also permits keyword case and delimiter variants under its syntax rules.
    These differences need not imply different coordinate definitions.
    The proposed normal form makes identical serialized definitions comparable.
    Under the proposed normal form, valid WKT from other tools must be normalized
    before it is authored in a conforming scene.
    Under the proposed profile, a reader warns on a spelling that is not in
    normal form, and does not reject a valid definition that is otherwise supported.
    The normal form is an authoring constraint that this proposal adds;
    OGC does not impose it.
    The proposed profile is under review in question 10.
    Changing an axis order, unit or datum can change the meaning of a definition.
    Normalization cannot erase those differences, or discard names and remarks
    merely to make text equal. Identical text does not establish that a requested
    coordinate operation can be omitted.*

**Attaching a CRS to content**

5. **A discoverable CRS.**
   The CRS in which any authored position is expressed
   can be determined from the scene alone.

   *An easting of 481,948 with a northing of 3,767,521
   in metres is valid in all sixty WGS 84 northern UTM zones
   and names a different place on the Earth in each.
   Coordinates whose CRS must be supplied out of band
   are not approximately located. They are not located at all.*

6. **Declared for a subtree, not a prim.**
   A CRS declared once on a prim applies to the content beneath that prim,
   and a prim within that content can declare a different CRS.

   *Georeferenced data is nested when it is assembled.
   For example, an asset in its own CRS is inside a dataset in another CRS,
   which is inside a scene in a third.
   Each asset, dataset and scene keeps its own native CRS;
   its descendants share that CRS, and the surrounding content uses a different one.
   If the declaration is repeated on every descendant, an update can miss
   some of the coordinates that are intended to share the same CRS.*

7. **Composition agnostic.**
   CRS declarations and their scope are interpreted on the composed stage,
   following the composition and value-resolution rules of the
   [AOUSD USD Core Specification v1.0.1](https://github.com/aousd/specifications-public/blob/main/core/1.0.1/core_spec.md).

   *Equivalent composed stage data has the same geospatial interpretation,
   regardless of the layers or composition arcs used to produce it.
   The Core Specification defines how opinions compose and how values resolve;
   this proposal defines the CRS interpretation and scope applied
   to the composed result.*

8. **Brought-in data keeps its coordinates and its CRS.**
   Data authored in one CRS can be brought into a project that works in another CRS,
   and given a project-specific placement, with the data's authored coordinate values
   and CRS unchanged, and with that placement preserved in any requested
   output CRS that is supported.

   *A GIS works with a hierarchy of three things.
   Each asset has its own CRS, the project has a CRS,
   and each asset has a placement in the project's CRS.
   A copy reprojected on import is a second dataset to maintain,
   and replacing the original with the copy loses the native representation.
   In a GIS workflow, native coordinates are converted on demand into the
   project's CRS, then project-specific rotation, scale and translation
   adjust their placement in that CRS.
   The native CRS gives the coordinates still authored on the asset their meaning.
   Preserving the native CRS does not require tracking earlier CRSs or conversions.
   CRS conversion establishes a placement with known coordinate meaning.
   An intentional project adjustment is then applied to that placement, separately
   from the rotation or scale that the conversion itself requires.
   These instance-specific adjustments are separate from corrections
   to the conventions of the source asset, as required by requirement 15.
   If an imagery dataset is shifted to align with survey control in a project,
   a request for the dataset's locations in another supported CRS returns
   the adjusted placement, not the unadjusted locations.*

**Saying where content is**

9. **Positions, and offsets from them.**
   Content is placed by a position, orientation and scale with defined meaning
   in a named CRS, and the content beneath that placement is authored and moved
   as ordinary scene offsets in scene distances by someone who does not need
   to know geodesy.

   *A simulation team georeferences a road scene once, at its origin,
   and dresses the scene by moving props with the ordinary widget in ordinary
   units. No prop has a coordinate, and the people who dress the scene
   do not work with geodesy.
   A door is offset from the origin of its building in the same way.
   The position is the point at which those offsets meet the Earth,
   and the up direction at that position is up for all of the offsets.
   Converting the position alone, and leaving the orientation as authored,
   lays a building on its side at mid-latitudes.
   A scan records ground distances, while a projected grid may have a
   different distance scale and grid north.
   Converting the model's origin alone therefore does not align
   the model's geometry with survey control.
   A placement author enters and checks an origin and physical orientation,
   for example a surveyed position and heading/pitch/roll, then corrects those
   inputs without replacing them with projection results.
   Place a tower on a site and not one byte of the tower changes;
   move the position and everything beneath it moves with it.*

10. **Offsets along the axes of their position.**
    Offsets beneath a CRS placement have an orientation and scale that can be
    determined from the authored placement and its CRS without resolving into
    another CRS, and resolution accounts for changes in local axes and scale
    as well as in position.

    *The axes of a grid differ from true east and north by the grid's convergence
    and scale at a given point. Reading grid offsets as east and north
    misplaces content by an amount that grows with the distance
    from the position to the geometry.
    An editing tool that moves an object one metre east
    needs those axes without resolving the whole scene.
    The meaning of the source placement can be determined from the authored scene;
    orientation and scale in another output CRS are derived by resolution.
    When survey content with its own CRS binding is brought into the output
    context of the calibrated site, the conversion must account for the local
    rotation and scale between the two CRSs as well as converting the content's
    position. Requirement 10 does not establish that one local affine
    approximation suffices over an arbitrary extent; the result
    and approximation guarantees remain the subject of question 13.*

11. **Position or offset, and the scene says which.**
    Whether an authored location is a position in a CRS or an offset from the
    parent prim can be read from the scene, and a CRS position does not accumulate
    ancestor xformOps.

    *Two positions in one chain are two absolute statements,
    not a base and an offset.
    Authoring a building corner as an independent position,
    where an offset from the building was meant,
    misplaces the corner by the whole distance between the two positions.
    This error is the most common way to misplace a georeferenced scene,
    and the error can be detected only if the scene distinguishes
    positions from offsets.
    Excluding ancestor xformOps does not discard the enclosing CRS context,
    and does not prohibit intentional project placement under requirement 8.
    The anchor is the model-placement prim that this proposal defines.
    The coordinate context of the project adjustment on the anchor is defined
    under question 3, and the adjustment's ordinary transform stack applies
    after CRS placement and resolution.*

12. **No angle read as a length.**
    The unit of every coordinate, and the surface from which its height is measured,
    are unambiguous, and no reading of the scene treats
    an angular coordinate as a scene distance.

    *A latitude of 48.8584 read as 48 metres passes a numeric plausibility
    check, and so does a height whose reference surface was never stated.
    Ellipsoidal and gravity-related heights differ by tens of metres
    over most of the Earth. Geographic source positions are permitted under
    the decision on question 1, but their angular components are not ordinary
    length-valued translates. The distinct placement properties proposed under
    question 2 keep angular components separate from length-valued translates,
    including for consumers that ignore geospatial information.*

13. **One axis mapping.**
    For each supported CRS coordinate system, the semantic component order
    is specified once, independently of the storage order that the coordinate
    system declares, with easting/northing/up in that order where those
    components apply, and the scene representation of those components
    follows the common convention under requirement 14.

    *EPSG:3006 declares northing before easting. Reading that storage order as
    scene X/Y transposes the coordinates, and the transposed values still look
    plausible. Geographic and geocentric positions likewise need explicit
    semantic tuples; their components are not automatically easting/northing/up.
    Coordinate tuples and their representation in stage axes remain distinct.*

14. **Scene conventions stay the scene's.**
    A CRS binding changes neither the units nor the up axis of the scene,
    and where the units or axes of a CRS differ from those of the scene,
    the relation between the two is defined by this proposal once,
    not by each implementation.

    *A State Plane CRS in US survey feet can be bound under a scene declared
    in metres, and a Y-up asset from a graphics pipeline can be placed
    in a Z-up survey.
    Each case is a fixed relation, and an implementation that guessed the relation
    would place content at a scale or on its side.
    Under the decision on question 4, the writer or assembler authors
    the unit and up-axis correctives, following UsdGeom.*

15. **Placement separate from conformance.**
    The placement of an instance is recorded separately
    from the corrections that adapt the conventions of its source asset.

    *Placing the same tower fifty times across a site
    gives fifty survey records, all different,
    and one rotation that corrects the asset's up axis and is the same every time.
    Recording the rotation with the placements copies it into fifty survey records,
    where it cannot be told apart from a value that a surveyor measured.*
**Resolving a scene**

16. **One CRS out.**
    Content expressed in any number of CRSs resolves into one output CRS
    selected by the consumer, and the scene can name a default output CRS
    for consumers that make no selection.

    *A runtime can use data aggregated from several CRSs
    only once the data is converted into a single CRS.
    That CRS can differ from one resolution to the next,
    but each resolution has exactly one.
    A pipeline crosses UTM zones 11N and 12N.
    If the zone 12N coordinates are read as zone 11N coordinates without conversion,
    the 12N half of the pipeline lands away from the endpoints
    that the two halves share on the ground.
    A GIS host has a project CRS of its own and needs a scene
    authored elsewhere brought into that CRS without editing the scene.
    A viewer that does not select an output CRS needs the scene
    to name the output CRS it expects.
    Under the decision on question 8, the CRS that the consumer selects determines the output;
    the output is not a conversion of a result first resolved into a mandatory project CRS.
    Requirement 16 does not prescribe the internal computational path of the engine.
    Authored project-specific placement must still be preserved under
    requirement 8; the coordinate context of that project adjustment
    is proposed under question 3.*

17. **The same answer for every consumer.**
    World positions, bounds, instances, physics bodies and rendered images use
    the same resolution, which does not require a renderer, and a derived copy
    in ordinary USD that preserves resolved placement over a stated spatial and time
    coverage must be available for viewers that perform no geospatial computation.

    *If a building renders in the right place while a spatial query uses
    the building's unconverted coordinates, the renderer and the query
    are working on two different scenes. The same applies to image
    and grid samples. The source scene holds inputs only. Viewers without
    a geospatial library use an explicit bake into ordinary geometry and transforms;
    computed properties are not stored beside the source inputs.
    Such a bake must retain local detail at geospatial magnitudes under requirement 23
    and state its approximation coverage under requirement 24; an affine matrix alone
    is insufficient when the conversion is nonlinear over that coverage.*

18. **Coordinates back out.**
    Any resolved position can be reported as coordinates in any CRS
    the scene or the consumer names, and the placement of one prim
    relative to another can be queried in the output CRS.

    *A GIS needs a surveyed corner reported as latitude, longitude and height
    whether or not any content in the scene is expressed in those coordinates.
    An analytical product similarly needs its sample locations in the
    CRS of the receiving GIS, with each measurement and time still associated
    with its sample.
    A picking tool that computes the relative placement of two independently
    placed objects by walking the authored hierarchy across a position
    gets the wrong answer.
    For example, if one prim is at 100 and an independently placed child is at 20,
    accumulating the hierarchy gives 120, and the resolved scene places the child at 20.*

19. **Resolution leaves the scene as authored.**
    Resolving a scene writes nothing into the scene and leaves its
    authored coordinates, placement values, CRS definitions and bindings unchanged;
    writing out a resolved result is a separate, explicit operation
    that records the CRS the result is written in and,
    for content that varies over time, how that content was sampled.

    *Neither the coordinate conversion nor disregarding the transforms
    above a position requires the runtime to write into the scene.
    When the consumer chooses another output CRS, the runtime recomputes
    the resolved position, orientation and scale, and does not replace
    the source placement with those derived values.
    Baking a placement into a matrix loses the intent behind the placement
    and leaves no authored intent to check the matrix against.
    A written-out result that records its CRS resolves to the same place
    when it is resolved again, and the second resolution does not transform the result twice.
    Baking matrices at sampled times and interpolating them afterwards
    is a different operation from the one that requirement 20 describes,
    and a downstream tool cannot distinguish the two operations from the matrices alone.*

20. **Positions between recorded moments.**
    A position recorded as samples over time is interpolated on the recorded
    values, in the CRS they were recorded in,
    and converting the result to another CRS does not change the path.

    *Take two samples on the WGS 84 equator, one degree of longitude
    either side of the prime meridian, both at zero ellipsoidal height.
    Interpolating in the recording CRS puts the midpoint on the surface.
    Converting the samples to Earth-centered, Earth-fixed coordinates first
    and interpolating there puts the midpoint about 971 m inside the ellipsoid.
    Telemetry from GPS, AIS (the ship Automatic Identification System)
    or ADS-B (aircraft Automatic Dependent Surveillance–Broadcast)
    arrives as latitude, longitude and altitude over time.
    The decision on question 1 permits geographic source positions,
    and their placement encoding is proposed under question 2.
    A climate grid can instead have fixed positions and changing measurements.
    A new measurement time does not by itself move a sample, and requirement 20
    does not define interpolation or resampling of the measurement values.*

21. **Never placed by a guess.**
    A requested transformation that is outside the supported scope or cannot be
    computed — because no engine is available, a definition cannot be read
    or is unsupported, a grid is missing,
    a point lies outside the transformation's domain of validity,
    the placement data is invalid or the result is non-finite, including on a geographic
    path, or a coordinate-epoch operation outside scope is requested —
    never places content by a substitute; a result that could be only
    partly computed is a failure, not a partial placement;
    and each failure is reported where it can be detected: by validation,
    for failures visible in the authored scene, and by the engine,
    for failures that only resolution can discover.

    *Coordinate-epoch support is outside the initial scope even when an
    installed engine has a motion model. Using a grid for a supported non-epoch
    operation is the engine's responsibility, and needing a grid
    does not by itself make an operation an excluded capability.
    A substituted matrix is indistinguishable from a computed one.
    A silent fallback turns a missing grid file into content
    placed hundreds of metres from where it belongs, with no error reported.
    For a conversion that shifts by 1,000 m, take a two-point batch
    whose second point falls outside the operation's domain and is left in place.
    The batch returns a plausible number 1,000 m from the intended one,
    in an array that was reported to the caller as successful.
    An operation that ignores a requested coordinate-epoch change can likewise
    return plausible coordinates while failing to perform the requested operation.
    The CRS definitions and bindings remain in the scene after the failure,
    so a tool that has what was missing can still resolve the scene.
    A malformed definition, an invalidly authored placement field or a
    binding to no definition is detectable in the authored scene. A consumer cannot
    silently ignore such a field to produce a successful placement. Grid coverage and engine
    availability are checked at resolution; a non-finite engine result is a failure,
    whether or not the engine raises an exception.*

<!-- Start a separate list so the new identifier renders as 30. -->

30. **Measurements remain usable as data.**
    Georeferenced measurements remain accessible to consumers together with
    their associated positions and times, without requiring renderable geometry
    or a visualization, and coordinate resolution preserves measurement values
    and their associations by using explicitly declared coordinate domains and
    dimension order, not incidental array storage order.

    *An image, terrain model or climate grid holds values that a consumer
    can analyze to identify features or trends, not just colors to display.
    Adding or removing a visualization leaves those values and their
    associations intact.
    Derived products can be returned to a GIS with their coordinates,
    values and times still matched.
    A coordinate array can declare a different dimension order from the
    measurement variable, and matching the flattened indices of the two
    independently can attach a plausible location to the wrong measurement.
    The dimension declarations in the native format can supply that order,
    so requirement 30 does not require duplicating the order in USD metadata.
    Requirement 30 requires access to measurement values and their preservation;
    it does not require an analysis algorithm, a storage format
    or interpolation of measurement values.*

**Project extent and precision**

22. **A CRS suited to the project's size.**
    The scheme supports site, regional and global projects
    without requiring their geometry to be approximated
    by a single tangent plane.

    *Flattening a curved surface onto a tangent plane discards
    the surface's vertical departure from the plane.
    With a spherical radius of 6,371 km, the small-distance approximation
    gives a departure of about 8 cm at 1 km and about 785 m at 100 km.
    A full 3D topocentric CRS retains that vertical component.
    A construction grid can also have ground-to-grid distortion;
    choosing a construction grid does not guarantee undistorted ground distances.*

23. **Detail that does not depend on location.**
    Changing only an asset's geospatial placement does not reduce
    the precision of its asset-relative geometry as authored.

    *At a UTM easting of 481,948 m, adjacent float32 values
    are 3.125 cm apart, so millimetre detail cannot be reliably
    distinguished in an absolute float32 coordinate at that magnitude.
    The same detail can be represented as an asset-relative offset.*

24. **Extent under one position is bounded and stated.**
    Content beneath one position is placed within a stated distance
    of the location that placing each of its points individually would give,
    and the extent over which that distance holds is stated.

    *A map is curved and a placement about one point is flat,
    and the difference between the two grows with the square of the distance
    from the position.
    For example, for a UTM position resolved into geocentric coordinates,
    a point 1 km along the grid lands about 8 cm from the location
    that converting the point directly would give.
    A stated tolerance implies a maximum extent under one position,
    and content larger than that extent is split across several positions.*

**Interoperability and verification**

25. **Additive for consumers that ignore it.**
    A consumer that does not interpret the geospatial information
    reads the same scene as it would read if that information were absent.

    *Such a consumer does not get a correctly placed scene.
    It reads ordinary local geometry and xformOps with their existing meaning,
    and does not apply the separate CRS placement attributes that this proposal adds.
    Requirement 25 requires only that adding the CRS information
    changes nothing for that consumer.*

26. **Declares its dependency.**
    A scene whose correct placement depends on resolving CRSs declares that dependency
    in a form that a consumer can read without traversing the scene,
    and the declaration applies to every piece of placed content in the scene.

    *A consumer that ignores the geospatial information cannot distinguish
    a scene of bare offsets near the centre of the planet from a correct one.
    Each consumer decides whether to refuse, defer or warn
    when it reads the declaration. The dependency is a property of the data,
    so a scene whose author omits the declaration has a defect that a tool can find.*

27. **Checkable before use.**
    Conditions that the authored scene itself establishes — a position nested beneath another
    position, a binding to no definition, content outside any CRS,
    an invalid placement field, or a dependency declaration that is missing or
    that a written-out result has left behind —
    can be detected in the authored scene without computing CRS transformations.

    *If a scene is not validated against its CRS description,
    violations of that description appear at render time.
    Because resolution writes nothing into the scene,
    the CRS intent remains in the scene as data that can be checked.
    Detecting nested positions does not by itself make nesting invalid,
    because question 5 permits direct bindings that establish independent anchors.
    A validator cannot check what the scene does not record.
    For example, plausible offsets authored along the wrong axes
    are caught by comparison with survey control, not by inspecting the scene.*

28. **A result says what produced it.**
    A resolved result can identify the coordinate operation that produced the result
    and the accuracy attributed to that operation.

    *Two datum operations between the same pair of CRSs
    can legitimately place the same point metres apart.
    The engine chooses the operation and manages its grids;
    the resolved result identifies that choice and the accuracy attributed
    to the operation. Neither task requires duplicating the CRS definition or
    authoring the operation catalog and grid-management policy of the engine in USD.
    The accuracy attributed to an operation, the placement-approximation distance under
    requirement 24 and the agreement between implementations under requirement 29 are
    distinct quantities.
    A stated agreement between two implementations is meaningless
    until an adopter can distinguish an operation choice from numerical drift.
    A lower-accuracy operation silently substituted for an unavailable one,
    with success reported, is a failure hidden inside a result.*

29. **Implementable from the text alone.**
    Two implementations built from this proposal without consulting its authors
    give the same coordinate interpretation and, when they use equivalent coordinate
    operations, place the same scene within a stated agreement distance, measured with
    a specified distance measure and units at stated output coordinate magnitudes.

    *Exact agreement is not achievable, because engines differ in grid handling
    and in floating-point operation order.
    Two engines can also differ by metres because they have different
    datum operations available, with neither in error.
    Different operation choices are reported under requirement 28
    instead of being hidden inside a promise of identical engine results.
    The criteria for comparable operations and the measure of agreement
    remain under question 13. A count of matching digits is not comparable
    across CRS families, but a distance at a given magnitude is.
    The survey control from which georeferenced data derives is generally accurate
    to centimetres, so agreement at the millimetre scale is finer than
    the accuracy of the source data.*

**Illustrative geographic data workflows**

In the two workflows below, geographic datasets supply measurements
for analysis as well as optional visualizations,
and derived products are returned to a GIS:

- A city-scale satellite image has samples of longitude, latitude, height
  and measurement. A consumer identifies features from the measurement
  values and obtains their locations in a suitable project CRS;
  topocentric/ENU coordinates are one candidate.
- A global climate grid has samples of longitude, latitude, height,
  measurement and time. A consumer identifies trends while retaining the
  association between the measurements, sample locations and recorded times;
  ECEF is one candidate output for the global extent. Positions can stay
  fixed while measurements change.

Both cases need explicit coordinate units and height references, access to
the measurements independently of a visualization, and coordinates back
out in a named CRS. The two workflows illustrate requirements 8, 12, 17, 18, 19, 22 and 30
and support the geographic-source intent recorded in the decision on question 1.
Naming candidate output CRSs in these workflows leaves open how native
geographic positions are recorded and whether the Target CRS may be geographic.

**Functional decisions and remaining questions**

<!--
Editing note for this table, for people and for agents alike.

Open question numbers are identifiers, frozen at the review baseline of the
pull request that introduced this section, and "open question N" anywhere
outside this file means this table, not the older list under Design
rationale and risks.

- Do not renumber or reorder. A new open question takes the next unused number
  at the bottom of the table.
- A decided question keeps its number and its line; the "Decided against"
  column gains "Decided:" and a pointer to where the decision paragraph lives.
  Do not delete it.
- A decision is recorded in that paragraph and in the design or runtime text it
  changes. It is not recorded by rewording a requirement or a Term.
- When citing an open question anywhere outside this file, give number and a
  short name together: "open question 3, the asset's native CRS".
-->

An answer to any of these questions is argued on whether the answer meets the requirements named.
The decisions on questions 1 and 5 state design intent that already existed;
the October 2 discussion also illustrated geographic source placement.
The decisions on questions 7 and 8 record that discussion.
The rows for these decided questions remain for traceability
and do not reopen the answers. For questions 2, 3, 11, 13 and 14, the table separates
existing requirements or agreed behavior from the specific choices still to be made.
The proposal remains subject to author review.

| # | Question | Requirements and status |
|--:|---|---|
| 1 | May a model-placement position be recorded in a geographic CRS, or only in one with length axes? | 5, 8, 12, 17, 18, 19, 20, 22, 30; Decided: [geographic source positions](#decision-on-question-1-geographic-source-positions); encoding remains question 2 |
| 2 | What field definitions and conventions record source position and physical model attitude, with computed projection effects kept out of the source schema? | 9, 10, 11, 12, 20; Input-only meaning and authored heading/pitch/roll tuple agreed; detailed [field and evaluation conventions](#crs-association-and-model-placement) remain under review; no `crs:scale` |
| 3 | What coordinate context applies to project adjustments expressed as ordinary USD transforms when the consumer changes the requested output CRS? | 5, 6, 8, 9, 11, 15, 16, 19; Decided: working-CRS adjustment order and anchor/descendant distinction; [complete chart, reset and instance contract](#evaluation) remains a review candidate |
| 4 | Whose job is the up-axis and unit correction, the writer's or the reader's? | 14, 15; Decided: [writer or assembler](#decision-on-question-4-authored-unit-and-up-axis-conformance) |
| 5 | Does the scene record where CRS coordinates give way to scene offsets, or does the binding determine it? | 11, 19, 27; Decided: [direct binding establishes the anchor](#decision-on-question-5-the-position-and-offset-boundary) |
| 6 | What component order and scene-frame representation apply to the supported CRS coordinate systems? | 12, 13, 14; Decided: [semantic component order and reversible engine adaptation](#decision-on-question-6-coordinate-order); geographic scene charts remain question 9; south-oriented axes are a known extension |
| 7 | Does site calibration (localization) need a construct of its own? | 2, 4; Decided: [CRS definition and binding](#decision-on-question-7-site-calibration) |
| 8 | Is the consumer's chosen CRS the one the scene resolves into, or a conversion of a result resolved into the CRS the scene names? | 16, 17, 21, 23; Decided: [consumer-selected output context](#decision-on-question-8-consumer-selected-output-context) |
| 9 | May a geographic CRS be the resolved scene context for geometry, frames and bounds? | 12, 16, 17, 18, 22; Proposed [geographic tuples with associated geocentric scene chart](#queries-scene-charts-and-instances); angular Euclidean scene frames are unsupported |
| 10 | What WKT string normalization profile preserves the represented information, and what comparisons can its normal form establish? | 1, 2, 3, 21, 27, 28, 29, 31; [Proposed lexical profile and comparison contract](#wkt-string-normalization) are under review |
| 11 | How are a measurement dataset's source coordinate properties associated with its CRS, separately from model-placement properties and ordinary geometry offsets? | 2, 5, 6, 7, 8, 12, 18, 19, 21, 27, 30; Native dimension association and named-order alignment agreed; detailed [external association and adjustment](#external-measurement-association) remain under review; epochs remain question 15 |
| 12 | What authored declaration exposes the composed scene's CRS dependency without traversal, including referenced or unloaded content and explicit export? | 7, 19, 25, 26, 27; Decided: [Profiles carrier and conservative coverage](#decision-on-question-12-dependency-declaration); identity/versioning and approval ownership remain under review |
| 13 | How is placement-approximation error established for resolved frames, geometry and bounds, and how is cross-engine agreement measured for comparable operations? | 17, 18, 21, 22, 23, 24, 28, 29; Engine responsibility decided; proposed [extent and comparison rules](#extent-and-result-comparison) distinguish pointwise, polygonal and continuous guarantees |
| 14 | How does a time-sampled export record its sampling so a reader can distinguish it from resolution of the original authored samples? | 18, 19, 20, 27, 30; Required ordinary USD bake with a double-precision origin agreed; detailed [representation and sampling guarantees](#explicit-export-and-sampling) remain under review |
| 15 | How should a future extension represent and associate coordinate epochs, and what must it specify for epoch-dependent resolution? | 2, 3, 5, 7, 19, 21, 27, 28, 30; Roadmap: [coordinate epochs](#roadmap-question-15-coordinate-epochs), outside the initial scope |

The table separates recorded direction from complete proposed definitions.
Each runtime rule has one authoritative location, in the detailed design or in
[evaluation](#evaluation). Dataset descriptions and distinguishing counterexamples
in [Appendix C](#appendix-c-distinguishing-examples) are informative. Behavior pending
review is defined, not missing, and coverage by an implementation does not establish adoption by the group.

#### Decision on question 1: geographic source positions

Under this decision, a model-placement position may be expressed in a geographic CRS,
including as samples over time.
The decision makes explicit the geographic CRS support listed in the background
and the latitude/longitude/height anchor illustrated in the October 2 discussion.
Angular position components are distinct
from the model's ordinary length-valued transforms and offsets.
The placement encoding and component mapping are proposed below,
for review under questions 2 and 6.
Interpolation in source space follows requirement 20.
Permitting a geographic source position leaves open whether geographic coordinates
provide the scene context for resolved geometry, oriented frames or bounds;
question 9 covers that.

#### Decision on question 2: CRS placement attributes

In this proposal, source position and physical model attitude are authored inputs,
distinct from ordinary USD transforms.
Projection convergence, scale and resolved orientation are computed at runtime
and are not additional source properties.
The proposal adds no `crs:scale` property.
Intentional object scaling uses ordinary USD xformOps.
The input-only meaning of source position and attitude is agreed.

The proposed source representation records physical model attitude
as one heading/pitch/roll tuple. A placement author
can enter, inspect and correct the same physical angles supplied by a survey or
orientation measurement, with their north/up references stated.
A single tuple meets the workflow in requirement 9 directly.
Author feedback supports this representation,
and supports converting selected composed angle samples to poses before
interpolation. The detailed physical conventions and sample-evaluation rules,
proposed below, remain under model and runtime review.
The equivalent quaternion is computed from the tuple
and is not authored as a second source property.

#### Decision on question 5: the position and offset boundary

Under this decision, a direct CRS binding on model content
establishes an anchor on the composed prim.
The anchor's placement is expressed in the bound CRS.
Descendants of the anchor inherit its coordinate context and use ordinary scene offsets,
until another direct binding establishes a new anchor.
An inherited CRS does not make each child translation
a new absolute CRS position.
The terms Anchor and Position and offset, together with binding inheritance,
already define this boundary, so no second boundary declaration is required.
The proposed authored-properties table under CRS association and model placement
defines the authored position and attitude.
The decision on question 3 specifies the coordinate context of project adjustments,
which use ordinary USD transforms after CRS placement and resolution.

#### Decision on question 6: coordinate order

The semantic tuple order is agreed,
and so is the reversal of axis adaptation at the engine boundary.
The proposed [component profile](#position-components) and
[runtime coordinate transformation](#runtime-coordinate-transformation) specify
the rules. Engine-native array order does not define a second convention.
The interpretation of geographic scene charts
is reviewed separately under question 9.

#### Decision on question 11: coordinate domains and property roles

Requirements 6 and 7 already establish
composed subtree scope and independent source CRSs.
Model vertices are local offsets, not absolute coordinates.
The proposed [external measurement association](#external-measurement-association)
identifies a dataset, selected field and coordinate domain without introducing
a general measurement-storage schema.
The association uses an Xformable carrier prim, which preserves native values
and permits the project adjustments that requirement 8 already requires.
The association, dimensionality and consistency rules are proposed for review.

#### Decision on question 14: explicit export

Requirements 19 and 30 already specify the export obligations.
An explicit resolved export records its output CRS and,
for time-varying content, how that content was sampled.
The export preserves measurement values
and their associations with positions and times.
The export output is authored data in the recorded output CRS.
When the output is read back, the reader must not repeat
the original source-to-output placement conversion
or depend on a private "already resolved" flag.
Flattening the composed stage does not, by itself, perform this export.
The placement and measurement-coordinate encodings follow questions
2 and 11, and dependency-declaration maintenance follows question 12.
The [proposed export rules](#explicit-export-and-sampling) also specify
an explicit export origin that preserves precision,
the extent and error obligations,
and what the sampling record establishes.
These rules record the actual exported schedule
with existing sample keys and `timeCodesPerSecond`,
and distinguish that schedule from a guarantee
about the original trajectory between samples.
USD Core has no authored interpolation-mode field,
and the proposed rules do not introduce one.

#### Decision on question 4: authored unit and up-axis conformance

Under this decision, the writer or scene assembler authors the correctives
that bring model content into the units and up axis of the destination stage,
following UsdGeom.
Correctives may be authored at the assembly boundary without rewriting the
source asset. Readers honor those authored transforms.
Geospatial resolution does not automatically correct
a mismatch in the asset's units or up axis.
Unit and up-axis conformance is separate from instance placement under requirement 15.
It is also separate from interpreting the units that a CRS declares,
and from performing a requested coordinate conversion.

#### Decision on question 3: working context and placement order

An independently bound dataset retains its source CRS and coordinates.
In the agreed order, resolution converts the source placement into the working CRS,
applies the anchor's ordinary project adjustment in the working CRS,
and then converts the adjusted result to the requested output.
Descendant xformOps retain their model-local meaning.
The anchor's project adjustment includes its ordinary scale, rotation and translation.
Resolution adds no further implicit adjustment stack to the final result.
An inverse query reverses these steps when the required inverse is available.
Feedback also supports a working context taken from the enclosing binding,
with a fallback, and a pivot at the model origin.
Descendant offsets must remain reusable when an asset is
referenced into another project.
When the requested output CRS changes, the adjusted physical placement is preserved;
the raw adjustment numbers are not reused along different output axes.
The exact conventions for the chart, the complete stack, resets and instances
remain a follow-up candidate, proposed in [evaluation](#evaluation).

#### Decision on question 7: site calibration

Site calibration, also called localization, relates a site's local grid to a
known Earth-referenced base CRS. A derived CRS records the base and the supported
conversion defining that grid, including horizontal and vertical calibration
where applicable.
In this proposal, the shared CRS definition and its binding represent the calibration,
under requirements 2 and 4, so no separate USD localization construct is needed.
An unlocated engineering CRS on its own
does not relate a grid to an Earth-referenced CRS.
Individual asset placement remains separate under requirements 8 and 15.
This decision answers the functional question from the October 2 discussion.
It does not require an engine to support every calibration method,
and it does not remove the resource checks in requirement 21.

#### Decision on question 8: consumer-selected output context

Under this decision, the CRS that the consumer requests
is the resolved output context.
An enclosing project binding does not require
a result to be produced in the binding's CRS first.
The decision defines what the output means;
it does not prescribe the computation path inside an engine.
Authored project-specific placement must still be preserved under requirement 8.
The decision on question 3 proposes the coordinate context for its adjustment.
The October 2 discussion confirmed this behavior as intended;
it is not a new output mode to design.
The proposal under question 9 adds the associated Cartesian scene chart
for geographic output.

#### Decision on question 12: dependency declaration

The use of existing Profiles metadata,
and the three coverage meanings (complete-positive, complete-empty and unknown),
are agreed in substance.
The proposed [declaration contract](#dependency-declaration-with-profiles)
specifies conservative maintenance, entrypoint coverage above payloads,
and validation before publishing.
The versioned identities, and ownership of their approval, remain proposed.

#### Decision on question 13: operation and resource responsibility

Under this decision, the transformation engine selects applicable geodetic operations
between the authored source and selected output CRSs,
and manages the required grids or other resources.
The initial USD model need not mirror the engine's operation catalog,
download policy or grid interpolation algorithms.
CRS definitions remain self-contained under requirement 1
and authoritative under requirement 2.
Some transformations still need external resources to compute.

This decision records the responsibility agreed in the October 2 discussion.
It does not guarantee that every engine can perform every request,
or that engines produce identical results from different valid operations.
Requirements 17, 21 and 28 already require shared placement for
visual and non-visual consumers, detectable failure without a substituted or
partial placement, and operation/accuracy reporting. Those behaviors are not
additional open decisions.
Question 13 still covers two methods.
The first establishes the approximation distance and valid extent under requirement 24.
The second measures agreement between comparable operations under requirement 29.
Operation accuracy alone does not measure placement approximation
or supply a requested tolerance.
A comparison method must distinguish different valid operations from numerical drift,
and must specify a distance measure for geographic coordinate outputs.
Operation and resource controls authored in the scene,
and coordinate epochs, remain roadmap work.

#### Roadmap question 15: coordinate epochs

Coordinate-epoch representation, interpretation and epoch-dependent resolution
are outside the initial scope, but the initial scope does not foreclose them.
A future extension must answer two distinct questions:

- What is the authoritative epoch representation, which coordinate values does
  it describe, and how does the association behave through composition, reuse
  and export?
- What operation/motion-model information, resources and applicability are
  needed for a requested epoch-dependent result, and what must failure and
  result reporting establish?

COORDINATEMETADATA, an existing OGC representation, is a candidate to evaluate in that work.
Evaluating it does not require introducing a separate USD epoch property.
If distinct COORDINATEMETADATA values embed the same CRS,
sharing complete WKT can repeat that CRS in each value,
and an override that changes only the epoch
can mask a later correction to the CRS in a weaker layer.
The future model must expose that tradeoff
and comply with the authored-authority rule in requirement 2.
It must keep coordinate epochs distinct from frame reference
epochs, observation times and USD time codes.
The initial model must preserve a path to adding epoch support.
This proposal does not choose a future carrier or model.

### Schema design

This proposal adds three schemas:

| Schema | Type | Purpose |
|--------|------|---------|
| `GeospatialCRS` | Typed (IsA) | Defines a CRS as a first-class USD prim |
| `GeospatialCRSBindingAPI` | Applied (HasA) | Associates a CRS definition with model or external-data content |
| `GeospatialDataSource` | Typed, Xformable | Identifies an external absolute measurement domain |

Splitting the schemas this way separates the CRS *definition*
from the CRS *usage*,
so a single CRS definition can be shared
across many prims and scenes through USD references.

Property types, variability and fallbacks in the following tables are
conformance constraints.
A uniform property uses its composed default value.
An active time-sampled value source for a uniform property is invalid,
even if a default also exists.
Validation must report the time-sampled source,
and resolution must reject the affected association,
instead of ignoring the samples or varying the CRS or dataset selection.
Weaker value sources masked by Core composition do not affect this check.

### CRS library pattern

This proposal intends CRS definitions to be authored in shared **library layers**,
such as `crs_library.usda`, which any scene can reference:

```
crs_library.usda
├── /CRS/WGS84_UTM11N       (CoordinateReferenceSystem)
├── /CRS/NAD83_UTM11N        (CoordinateReferenceSystem)
├── /CRS/NAD83_CA_Zone5      (CoordinateReferenceSystem)
└── /CRS/WGS84_Geographic3D  (CoordinateReferenceSystem)
```

This pattern is analogous to shared material libraries
in media and entertainment (M&E) workflows.
Authoring tools can ship standard CRS libraries,
and users can create custom libraries for local or site-specific CRS definitions.

### CRS binding and inheritance

The proposed `GeospatialCRSBindingAPI` is applied to a `UsdGeomXformable` prim
and associates the prim with a CRS definition through a USD reference to a `GeospatialCRS`
prim, either in the same stage or in an external library layer.
This proposal describes the reference-based binding as a data representation.
It does not prescribe a callable binding interface or edits to the transform stack.

A prim has a **direct binding** when the composed prim itself has
`GeospatialCRSBindingAPI` applied.
The CRS definition of a direct binding is the associated composed `crs:wkt` value.
Whether a binding is direct does not depend on which source layer authored a
reference arc, or on whether the CRS definition is valid.
Equivalent composed prim data establishes the same binding whether supplied
by a reference, an inherit or another Core composition mechanism.
The reference serves to share the CRS definition
and is not a separate runtime coordinate-role marker.
A directly applied binding with an unavailable or invalid CRS definition is
an error, not an instruction to fall back to an ancestor's CRS.
A nested direct model binding establishes a new anchor,
even when the nested binding's CRS is the same as the parent prim's CRS.
Sharing a CRS does not turn an absolute position
into an ordinary relative offset.

Under this proposal, CRS bindings are inherited down the prim hierarchy.
For a prim without a direct CRS binding,
the CRS resolves to the CRS of the nearest ancestor that has a direct binding,
analogous to material binding resolution with `UsdShadeMaterialBindingAPI`.

A child prim may override the CRS of its parent
when `GeospatialCRSBindingAPI` is applied to the child with a different CRS reference.
Multi-CRS scenes are composed this way,
for example with one subtree in UTM zone 11N and another in UTM zone 18N.

For model placement, a direct binding establishes an anchor, and an inherited
binding supplies coordinate context for ordinary offsets below the anchor until the
next direct binding, as recorded in the decision on question 5.
The proposed authored position and geodetic attitude are defined
in the authored-properties table under CRS association and model placement.
They are separate CRS placement attributes, not ordinary translate xformOps.
This proposal does not prescribe, as part of the binding,
an authoring helper that rewrites the ordinary transform stack.

The proposed external measurement type identifies absolute coordinate domains; see
[external association](#external-measurement-association).

### Precision handling

USD mesh geometry uses `point3f[]` (float32),
which provides ~7 decimal digits of precision.
A UTM easting of 481,948.63 requires 8+ significant digits,
so storing geospatial coordinates directly in `point3f` causes visible artifacts.

This proposal separates the data into two tiers:

| Tier | Data | Type | Precision |
|------|------|------|-----------|
| **CRS placement** | Geospatial position | Proposed `double3 crs:position`, separate from xformOps | Precision sufficient for the stated extent and tolerance |
| **Detail** | Mesh vertices | `point3f[] points` | float32 (~7 digits) |

Under this proposal, large CRS coordinates are stored apart from
ordinary local geometry and its transform stack.
The permitted local extent follows the precision and approximation contract
required under question 13.
The proposal does not impose a universal 1 km limit
or change existing point storage types.
## Detailed design

### GeospatialCRS typed schema

Under the proposed schema, an author (the writer) defines one complete CRS
as a WKT value and shares that definition.

A consumer (the reader) uses the composed definition as the coordinate authority.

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

Under the proposed binding, an author (the writer) binds a model
and supplies the model's absolute position and physical attitude.

A consumer (the reader) computes placement from those inputs
and retains ordinary USD adjustments.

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
A 2D CRS acquires height only through the default vertical reference (EGM2008 height, with a warning); see [3D CRS types](#3d-crs-types).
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

Under the proposed association, an author (the writer) identifies
the native asset, the selected field and the coordinate domain.

A consumer (the reader) uses the declarations in the native format
to keep values, coordinates and observation times paired.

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

Under the proposed declaration contract, a publisher (the writer)
maintains conservative coverage declarations outside payloads.

A consumer (the reader) reads those declarations
without loading or traversing the published content.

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

#### What token comparison establishes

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
normalization. Resolution and normalization do not write source layers.
## Runtime coordinate transformation

An author (the writer) provides the source CRS and the placement or measurement inputs.

A consumer (the reader) evaluates the declared order and returns results in the requested output context.

The functional requirements and recorded decisions specify observable behavior,
including resolved coordinate queries and scene placement. They do not require
a particular library, callable API or rendering architecture.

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
Z-up; height, attitude and adjustments are illustrative. The heading/pitch/roll
conventions remain under review. The example does not demonstrate surveyed placement,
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
Author feedback supports this distinction between the anchor's stack and descendant stacks.
The distinction makes the broad
"transforms afterward" wording precise without changing the ordinary
local-frame hierarchy of an asset. The complete chart and reset convention remain a
candidate; agreement on the distinction is not adoption of the whole contract.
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

An author (the writer) preserves the input facts and corrects invalid authored associations.

A consumer (the reader) returns the requested result with its context, or reports the specified failure.

Under this proposal, resolution leaves source layers unchanged.
Unsupported requests, broken bindings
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

An author or a requesting client (the writer) states the extent and the required physical tolerance.

A consumer (the reader) reports the supported accuracy and compares results in a meaningful physical metric.

This section proposes a clarification of question 13.
The obligations below apply to observable results;
they prescribe neither callable interfaces nor the approximation algorithm of an engine.

Operation-attributed accuracy, model-placement approximation and agreement
between implementations are reported separately. An unknown operation accuracy
is reported as unknown, not as zero. Requirement 28 does not require a full propagation of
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
These comparison conventions are proposed; they are not an OGC-mandated metric
or a decision adopted on a call.
Geographic scene results use their identified Cartesian chart.
The request or a documented comparison case supplies the acceptance distance.
The acceptance distance is not guessed after seeing the results
or stored in an undocumented scene attribute.

### Explicit export and sampling

A publisher (the writer) explicitly bakes a derived copy and declares the sampling and coverage of that copy.

An ordinary USD consumer (the reader) uses the baked geometry and transforms without resolving source placement again.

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
but interpolating two exported ECEF (Earth-centred, Earth-fixed) endpoints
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

## Interaction with existing USD features

### Stage metadata: metersPerUnit and upAxis

Under requirement 14, the proposed CRS binding changes neither `metersPerUnit` nor `upAxis`.
Under the decision on question 4, the writer or assembler authors the
unit and up-axis correctives, and readers honor those authored transforms.
That conformance is separate from interpreting coordinates in the units
their CRS declares, and from performing a requested coordinate conversion.
Scene conventions do not relabel source CRS coordinates.

Requirement 13 fixes the component order of a coordinate tuple as easting,
northing and up, independent of the order in source storage.
The proposed stage/basis mapping defines how the placement basis
is represented in stage axes and units.
That mapping does not change stage metadata or repair source assets.
`metersPerUnit` applies together with the complete ordinary transform context.
It is not an automatic multiplier on every raw translate component,
because ordinary scales can change the distance that a translate represents.

### Transform stack and resetXformStack

Under the decision on question 5, a direct model binding with the proposed
`GeospatialCRSBindingAPI` establishes an anchor, which is the boundary for
geospatial resolution. Geospatial resolution excludes the ordinary transforms
of the anchor's ancestors, without authoring `resetXformStack` or changing any
source xformOp. The model's own ordinary transforms apply after the proposed
CRS placement and after resolution; descendant transforms keep their ordinary
USD semantics. Authored reset markers remain ordinary USD data, and consumers
that ignore the proposed geospatial fields retain the ordinary interpretation
required by requirement 25.

### Composition arcs

The proposed CRS bindings compose through the standard USD composition arcs.

- With `references`, a scene imports CRS library prims.
- A CRS library can be included as a sublayer.
- CRS class prims can be inherited,
  as the proof-of-concept (POC) implementations demonstrate.
- A binding authored inside a payload participates only while that
  payload is loaded, under [Core payload composition](https://github.com/aousd/specifications-public/blob/main/core/1.0.1/core_spec.md#payloads).
  A binding authored outside that payload remains available. The proposed
  [dependency summary](#dependency-declaration-with-profiles) must remain outside
  payloads; unloading content does not discharge the dependency declared for that content.

The standard USD composition order applies
(LIVRPS: local opinions, inherits, variant sets, references, payloads, specializes),
so a stronger arc can override the CRS binding from a weaker arc.

### Relationship to UsdGeom

This proposal leaves existing geometry schemas and ordinary local transform
semantics unchanged. The proposed CRS placement is authored separately and
records the model's geospatial meaning. A coordinate dataset can have its
coordinates interpreted in a CRS without being rendered geometry.
The proposed model binding still applies to `UsdGeomXformable` prims.
The proposed external measurement association identifies absolute measurement
coordinates and leaves the ordinary interpretation of geometry vertices unchanged.

## Industry use cases

### AECO

Building Information Modeling (BIM) workflows require
placing architectural models at surveyed site coordinates.
A hospital designed in Revit or ArchiCAD
must be positioned at its planned construction site
for clash detection, permitting, and construction coordination.

Under this proposal, a BIM model exported to USD
retains its real-world position in the proposed CRS metadata.
Consumers can then integrate the model with GIS site maps
and other geolocated assets.

### GIS and digital twins

Digital twin platforms aggregate data from dozens of sources
(LiDAR, photogrammetry, BIM, IoT sensors)
into a unified 3D view of a city, campus, or infrastructure network.
This data arrives in various CRS,
and the platform must reproject all of it into a common frame.

This proposal adds a standard mechanism
for composed subtrees to declare their CRS.
A digital twin platform can then compose and reproject those subtrees
automatically, without manual coordinate transformations.

### Infrastructure and utilities

Pipeline, rail, and utility networks span hundreds of kilometres,
often crossing multiple UTM zones or State Plane regions.
A single USD stage must compose assets from different CRS zones
and display them correctly in a unified view.

This use case needs the multi-CRS composition
and runtime reprojection that this proposal describes.

### Defense and simulation

Military simulation and training environments
require precise geolocation of terrain, buildings, and vehicles
in CRS tied to national geodetic reference frames.
Dynamic datums and coordinate epochs
(supported in WKT 2 by `COORDINATEMETADATA`)
are essential for high-precision positioning.
Coordinate-epoch support for these workflows is roadmap question 15;
CRS frame reference epochs remain in the initial scope.

## Interoperability

### glTF geospatial extension

The Khronos Group is developing a geospatial extension for glTF
that encodes CRS metadata on nodes.
Like this proposal, the Khronos extension defines a CRS
and binds it to scene graph nodes.
Aligning the USD and glTF approaches
would make round-trip exchange between the two formats easier.

### IFC and BIM workflows

IFC (Industry Foundation Classes) is the open standard for BIM data.
USD is under evaluation as a potential geometry backbone for IFC 5.
The IFC entities `IfcMapConversion` and `IfcProjectedCRS`
map directly to the proposed `GeospatialCRS` and `GeospatialCRSBindingAPI` schemas.
A standard USD CRS mechanism would simplify IFC-to-USD conversion.

### CityGML and OGC 3D Tiles

CityGML and OGC 3D Tiles both include CRS metadata.
Converting these formats to USD currently requires
discarding the CRS information or storing it in a side channel.
This proposal keeps that CRS information as first-class scene data.

## Design rationale and risks

### Why WKT and not bare EPSG codes

This proposal uses full OGC WKT 2 strings
instead of simple EPSG integer codes, for five reasons.

1. **A WKT string is self-contained.**
   It contains the complete CRS definition,
   so no external registry lookup is needed at runtime.

2. **WKT supports custom CRS.**
   Site calibration grids, local engineering CRS,
   and derived projected CRS have no EPSG code.
   WKT can represent any CRS.

3. **WKT embeds authority IDs.**
   The WKT clause `ID["EPSG", 32611]` gives
   the familiar integer code to tools that work with EPSG codes,
   so using WKT does not lose the EPSG code.

4. **WKT 2 represents dynamic datums.**
   WKT 2 records frame reference epochs in `DYNAMIC[FRAMEEPOCH[...]]`.
   Coordinate epochs use the separate `COORDINATEMETADATA` wrapper with
   `EPOCH[...]` and remain roadmap question 15, outside the initial scope.

5. **WKT 2 is an ISO standard.**
   OGC WKT 2 is formally standardized as ISO 19162:2019.
   That standardization gives it long-term stability and broad industry support.

### Why a typed prim and not stage metadata

CRS could theoretically be stored as stage-level metadata
(like `metersPerUnit`).
The authors rejected that option for three reasons.

1. **A stage often contains multiple CRS zones.**
   Stage metadata is a single value;
   a prim-based approach supports different CRS
   at different points in the hierarchy.

2. **A prim-level CRS composes through references and sublayers.**
   Stage metadata has limited composition semantics.

3. **A CRS prim can be referenced by many scenes.**
   Stage metadata must be duplicated.

### Alternate approaches considered

| Approach | Mechanism | Pros | Cons |
|----------|-----------|------|------|
| **A: Primvar** | `asset primvars:geolocation:crs` | Auto-inheritance via primvar system | Requires custom asset-path resolution; non-standard prim types |
| **B: String primvar + inherits** | `string primvars:geolocation:crs:wkt` + `inherits` | Simplest implementation; leverages both inherits and primvar inheritance | WKT duplicated on every inheriting prim in flattened stage |
| **C: Abstract class + plain attribute** | `class` prims with `crs:wkt` attribute | Idiomatic USD class usage | No automatic inheritance for plain attributes; requires manual parent-walking |
| **D: Typed prim + applied API (this proposal)** | `GeospatialCRS` prim + `GeospatialCRSBindingAPI` | Clean separation of definition and usage; reference-based binding and subtree CRS scope | Requires new schema registration |

The authors selected approach D because it gives the cleanest separation
of concerns, composes naturally through USD references,
and follows established patterns
such as `UsdShadeMaterialBindingAPI`.

Approaches A, B and C were explored in
[proof-of-concept implementations](https://github.com/mistafunk/aousd-geospatial-pocs),
and those implementations informed the final design.

### Status of earlier design questions

Each entry below states the status of an item from the earlier design list
against the functional decisions above. The entry numbers are local to this
list and are not functional question identifiers. Implementation choices and
additional interoperability work do not reopen settled coordinate behavior.

1. **Unit and up-axis conformance.**
   Under the decision on functional question 4, the writer or assembler
   authors the correctives. That decision does not change the coordinate
   meaning that the CRS declares.

2. **Axis mapping.**
   Requirement 13 fixes the easting/northing/up tuple order, independent of
   source storage order and of the axis order that the CRS declares. The
   decision on functional question 6 also requires an exact representation
   of the placement basis in stage axes and units.

3. **Third-party library abstraction.**
   Callable signatures and plugin registration are left to implementations.
   The runtime sketch in this proposal does not define a standard programming interface.
   Requirement 21 already requires detectable failure, with no substitute or
   partial placement, and requirement 28 requires reporting of the operation
   used and its accuracy.
   Coordinate-epoch representation is deferred under functional question 15;
   the `COORDINATEMETADATA` wrapper example does not settle that representation
   for the initial model.

4. **WKT validation.**
   Requirements 21 and 27 distinguish checks possible on authored data from
   failures discoverable only during resolution; requirement 31 also requires
   checking the prescribed normal form. These three requirements set observable
   validation obligations. They do not require the USD core parser to interpret
   WKT on every stage read. The proposed lexical profile and comparison contract
   are under review in functional question 10.

5. **Single-precision geometry.**
   The proposed anchor/detail design and requirement 23 already preserve
   authored local detail at geospatial magnitudes; requirement 24 bounds
   placement error over an extent. Double-precision geometry support is
   additional work. This proposal does not make it a prerequisite for every
   georeferenced asset.

6. **Reprojection performance.**
   Caching, level of detail (LOD) and batching are implementation choices.
   They must preserve shared placement, supported failure behavior and stated
   approximation limits under requirements 17, 21 and 24. This proposal selects
   no standard cache or Hydra strategy.

7. **glTF interop.**
   Alignment with the glTF geospatial extension remains interoperability work.
   This proposal does not define a formal USD/glTF mapping. Any such mapping
   must preserve the coordinate and placement meaning that this proposal
   establishes, and must not select a second geospatial model.

8. **IFC 5 requirements.**
   Additional IFC use cases can inform future requirements and mapping work.
   Mentioning IFC in this proposal does not supply missing model-placement,
   axis-mapping or sampling rules for the functional questions above.

### Risks

1. **WKT complexity.**
   WKT strings are verbose and easy to author incorrectly.
   Standard CRS library files and validation in authoring tools
   mitigate this risk.

2. **Third-party dependency.**
   Correct reprojection requires PROJ or an equivalent library.
   If no CRS library is available, the runtime cannot reproject.
   The mitigation is to preserve source data and to report visibly
   that resolution is unavailable.
   Consumers without a reprojection engine can use an explicit ordinary USD bake.

3. **Performance.**
   Per-prim reprojection at render time
   could be expensive for large scenes.
   The mitigation is to cache and batch queries, or to bake derived geometry
   explicitly, while preserving the specified results and the source data
   across consumer architectures.

4. **Adoption resistance.**
   M&E users who do not need geospatial features
   may perceive the proposed schemas as unnecessary complexity.
   As a mitigation, the schemas are optional and additive,
   and do not affect scenes that do not use them.

## Relationship to other proposals

- **[OpenExec](../openexec/README.md):**
  Geospatial reprojection could use the OpenExec framework
  for deferred evaluation of CRS transformations.

- **[Semantic Schema](../semantic_schema/README.md):**
  Geospatial prims could have semantic labels
  (e.g., "building", "road", "terrain") for GIS classification.

- **[Identifier Separation of Concerns](../identifier_separation_of_concerns/README.md):**
  BIM/GIS assets often have source identifiers
  (IFC GlobalId, GIS feature ID) that should survive
  a round trip through USD.

- **[Revise Use of Layer Metadata](../revise_use_of_layer_metadata/README.md):**
  That proposal is relevant to whether a CRS belongs
  at the stage level or at the prim level.

## Prototype implementations

Earlier prototype approaches informed this proposal. Listing them here does
not establish that they conform to the current candidate, or that the group
has adopted them.

| Implementation | Approach | Repository |
|----------------|----------|------------|
| **usdGeospatial schema** | C++ typed schema + applied API, PROJ integration | [mistafunk/USD (geospatial-prototype branch)](https://github.com/mistafunk/USD/tree/geospatial-prototype/pxr/usd/usdGeospatial) |
| **POC: Asset primvar** | Python + primvar with asset path | [mistafunk/aousd-geospatial-pocs (David de Koning)](https://github.com/mistafunk/aousd-geospatial-pocs) |
| **POC: String primvar + inherits** | Python + WKT in primvar + class inherits | [mistafunk/aousd-geospatial-pocs (David de Koning)](https://github.com/mistafunk/aousd-geospatial-pocs) |
| **POC: Class inheritance** | Python + abstract class with manual parent-walk | [mistafunk/aousd-geospatial-pocs (Simon Haegler)](https://github.com/mistafunk/aousd-geospatial-pocs) |
| **Esri HQ placement demo** | Python + usd-core + pyproj, USDA scene files | This proposal's accompanying files |

## Remaining review and later work

The terms and functional requirements are merged. Remaining review of the
proposed model and runtime covers these contracts:

- detailed orientation and interpolation
- WKT string normalization
- native association profiles
- chart, reset and instance conventions
- bake and sampling guarantees

With the dependency coverage rules agreed, the Profiles adoption questions
still in focus are identity/versioning and approval ownership. Selected
build-loop demonstrations and explicit counterexamples inform that review.
Whether a prototype succeeds or fails is separate from whether the group agrees.

Schema registration, consumer integrations, interoperability mappings and
additional geometry precision support are implementation work or later work.
This proposal does not prescribe an architecture for them or add them to the
initial scope as prerequisites.

## References

| Resource | Link |
|----------|------|
| AOUSD Geospatial CRS Working Document | [Google Doc](https://docs.google.com/document/d/1v9A5SCSz_yvoExFgb9kJ5qPo4CAAGZtXnvS2ZptfvXc) |
| OGC WKT-CRS Standard (ISO 19162:2019), used by the proposed lexical profile | [OGC 18-010r11](https://docs.ogc.org/is/18-010r11/18-010r11.pdf) |
| OGC Abstract Spec: CRS (ISO 19111) | [OGC 18-058](https://docs.ogc.org/is/18-058/18-058.html) |
| EPSG Geodetic Parameter Registry | [epsg.org](https://epsg.org/) |
| Esri: Coordinate Systems — What's the Difference? | [ArcGIS Blog](https://www.esri.com/arcgis-blog/products/arcgis-pro/mapping/coordinate-systems-difference) |
| PROJ Library | [proj.org](https://proj.org/) |
| usdGeospatial Prototype (C++) | [GitHub](https://github.com/mistafunk/USD/tree/geospatial-prototype/pxr/usd/usdGeospatial) |
| Geospatial POC Implementations | [GitHub](https://github.com/mistafunk/aousd-geospatial-pocs) |
| OpenUSD | [GitHub](https://github.com/PixarAnimationStudios/OpenUSD) |
| AOUSD Geospatial Presentation | [Google Slides](https://docs.google.com/presentation/d/13hVKSXQjJ1IAAj2ZLQL8klVAHC22GBcqNvV2WYqRWRY) |

## Appendix A: WKT examples

The examples below are expanded illustrations of common CRS types.
They are not pre-normalized authored tokens. Before authoring one in a
conforming scene, apply the proposed [WKT string normalization profile](#wkt-string-normalization).
The 2D UTM definition illustrates a horizontal
component, not a complete 3D model-placement CRS. The two examples worked
against the case study are in [WKT examples](#wkt-examples) above.

### WGS 84 / UTM zone 11N (EPSG:32611)

```lisp
PROJCRS["WGS 84 / UTM zone 11N",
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
    ID["EPSG",32611]]
```

### Compound CRS: NAD83 / California zone 5 (ftUS) + NAVD88 height

```lisp
COMPOUNDCRS["NAD83 / California zone 5 (ftUS) + NAVD88 height (ftUS)",
    PROJCRS["NAD83 / California zone 5 (ftUS)",
        BASEGEOGCRS["NAD83",
            DATUM["North American Datum 1983",
                ELLIPSOID["GRS 1980",6378137,298.257222101,
                    LENGTHUNIT["metre",1.0]]],
            ID["EPSG",4269]],
        CONVERSION["SPCS83 California zone 5 (US Survey feet)",
            METHOD["Lambert Conic Conformal (2SP)",
                ID["EPSG",9802]],
            PARAMETER["Latitude of false origin",33.5,
                ANGLEUNIT["degree",0.0174532925199433]],
            PARAMETER["Longitude of false origin",-118,
                ANGLEUNIT["degree",0.0174532925199433]],
            PARAMETER["Latitude of 1st standard parallel",35.4666666666667,
                ANGLEUNIT["degree",0.0174532925199433]],
            PARAMETER["Latitude of 2nd standard parallel",34.0333333333333,
                ANGLEUNIT["degree",0.0174532925199433]],
            PARAMETER["Easting at false origin",6561666.667,
                LENGTHUNIT["US survey foot",0.304800609601219]],
            PARAMETER["Northing at false origin",1640416.667,
                LENGTHUNIT["US survey foot",0.304800609601219]]],
        CS[Cartesian,2],
            AXIS["(E)",east,LENGTHUNIT["US survey foot",0.304800609601219]],
            AXIS["(N)",north,LENGTHUNIT["US survey foot",0.304800609601219]],
        ID["EPSG",2229]],
    VERTCRS["NAVD88 height (ftUS)",
        VDATUM["North American Vertical Datum 1988"],
        CS[vertical,1],
            AXIS["gravity-related height (H)",up,
                LENGTHUNIT["US survey foot",0.304800609601219]],
        ID["EPSG",6360]]]
```

### 3D Geographic with dynamic datum and epoch

This `COORDINATEMETADATA` example illustrates roadmap question 15. It is not an
initial-scope coordinate-epoch encoding, and not a conforming CRS-only value
for the proposed `crs:wkt` attribute.

```lisp
COORDINATEMETADATA[
    GEOGCRS["WGS 84 (G2296)",
        DYNAMIC[FRAMEEPOCH[2024]],
        DATUM["World Geodetic System 1984 (G2296)",
            ELLIPSOID["WGS 84",6378137,298.257223563,
                LENGTHUNIT["metre",1.0]]],
        PRIMEMERIDIAN["Greenwich",0,
            ANGLEUNIT["degree",0.0174532925199433]],
        CS[ellipsoidal,3],
            AXIS["geodetic latitude (Lat)",north,ORDER[1],
                ANGLEUNIT["degree",0.0174532925199433]],
            AXIS["geodetic longitude (Lon)",east,ORDER[2],
                ANGLEUNIT["degree",0.0174532925199433]],
            AXIS["ellipsoidal height (h)",up,ORDER[3],
                LENGTHUNIT["metre",1.0]],
        ID["EPSG",10605]],
    EPOCH[2026.0]]
```

### 3D Geocentric (ECEF) with dynamic datum

The example below is the CRS portion of the supplied ITRF2020 template (EPSG:9988).
`FRAMEEPOCH[2015]` describes the reference frame of the datum and is not a
coordinate epoch. The coordinate epoch 2026.5 in the supplied `COORDINATEMETADATA`
wrapper is roadmap material under question 15, not an authored field in the
initial scope.
Requests needing an epoch-dependent transformation remain unsupported.

```lisp
GEODCRS["ITRF2020",
        DYNAMIC[FRAMEEPOCH[2015]],
        DATUM["International Terrestrial Reference Frame 2020",
            ELLIPSOID["GRS 1980",6378137,298.257222101,LENGTHUNIT["metre",1]],
            ID["EPSG",1322]],
        PRIMEM["Greenwich",0,ANGLEUNIT["degree",0.0174532925199433]],
        CS[Cartesian,3],
            AXIS["(X)",geocentricX,ORDER[1],LENGTHUNIT["metre",1]],
            AXIS["(Y)",geocentricY,ORDER[2],LENGTHUNIT["metre",1]],
            AXIS["(Z)",geocentricZ,ORDER[3],LENGTHUNIT["metre",1]],
        ID["EPSG",9988]]
```

## Appendix B: AI-assisted drafting

This proposal was drafted with the assistance of Claude (Anthropic).
The AI was provided with the AOUSD Geospatial CRS working document,
the existing POC implementations, the usdGeospatial prototype README,
OGC standards documentation, and the OpenUSD proposals format guidelines.
All technical content was reviewed, verified,
and refined by the human authors.

## Appendix C: Distinguishing examples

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
