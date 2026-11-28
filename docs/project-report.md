# Project Notes: Alternate Route Alignment Design

## 1. Project overview

This academic transportation-engineering project investigates a proposed alternate road alignment between Gujranwala and Sialkot in Punjab, Pakistan. The reported workflow uses terrain information and Autodesk Civil 3D to develop a preliminary horizontal alignment, vertical profile, typical cross-section, and corridor model.

The project is documented as a learning and portfolio exercise. It is not evidence of statutory approval, detailed design verification, or construction readiness.

## 2. Software and data workflow

The report identifies the following software:

- Autodesk Civil 3D 2022
- Google Earth Pro
- Global Mapper

The reported modelling sequence includes terrain/elevation-data preparation, creation of a TIN surface, route alignment development, profile generation, cross-section definition, corridor modelling, and earthwork quantity reporting.

The exact source datasets, acquisition dates, coordinate transformations, surface breaklines, and drawing settings are not fully documented in the available report text. These should be added when the original project files are available.

## 3. Reported design parameters

The following values are reported in the academic report and are reproduced as project-record values only.

| Parameter | Reported value |
|---|---:|
| Design speed | 80 km/h |
| Minimum horizontal curve radius (calculated) | 229 m |
| Adopted horizontal curve radius | 300 m |
| Maximum superelevation | 8% |
| Stopping sight distance | 130 m |
| Median width | 3.0 m |
| Shoulder width | 2.5 m |
| Lane width | 3.6–3.65 m |
| Road arrangement | Four lanes, divided |

The report also gives a terrain elevation range of approximately 221–262 m above mean sea level. The underlying surface and vertical datum have not been independently inspected.

## 4. Alignment length and geometry: unresolved discrepancies

The report gives multiple route-length values: approximately 50.650 km, 51.62959 km, 51.640 km, 51.650 km, and 54.16 km. These values cannot all describe the same final alignment without further explanation.

The vertical-curve information is also inconsistent. One section refers to eight vertical curves with a 150 m length, while another lists three curves with lengths of 23.60 m, 15.48 m, and 16.32 m. A separate note refers to a 240 m minimum curve length (3V). The source material does not establish which set represents the final design.

The coordinate reference system is described inconsistently as PAK-42 and WGS 84. The route endpoints and coordinates should therefore be checked against the native drawing and source data.

**Required verification before publication as a completed design:** inspect the final Civil 3D alignment, confirm stationing and length, review all horizontal and vertical entities, establish the drawing coordinate system, and reconcile the calculation sheets with the model.

## 5. Typical cross-section

The report describes a four-lane divided road, with two lanes in each direction, a 3.0 m median, and 2.5 m shoulders. Lane width is stated as both 3.6 m and 3.65 m.

The cross-section shown in any future portfolio image should be taken from the actual Civil 3D assembly or drawing. Do not use this text as a substitute for the project detail.

## 6. Design checks and limitations

The report references the AASHTO Green Book (2018), an NHA Design Manual, and the Highway Capacity Manual (7th edition). The exact provisions applied are not consistently identified in the available text.

A complete design review would need to verify, at minimum:

- Design criteria and road classification
- Horizontal curve geometry and transition design
- Superelevation rates and runoff/runout lengths
- Stopping sight distance and sight obstructions
- Vertical curve lengths and K-values
- Grade limits and coordination of horizontal/vertical geometry
- Lane, median, shoulder, and crossfall dimensions
- Drainage and roadside safety provisions
- Earthwork quantities and the assumptions behind volume calculations
- Survey control, coordinate reference system, and vertical datum

No independent compliance assessment has been completed as part of this repository documentation.

## 7. Portfolio presentation

Recommended figures to export from the original project:

1. Route location and overall alignment
2. Existing-ground TIN surface
3. Horizontal alignment plan
4. Profile view with existing ground and proposed grade
5. Typical road cross-section
6. 3D corridor model
7. Cross-section sheets or earthwork quantity summary, if available

Each figure should include a short caption, units, scale where applicable, and a note identifying whether it is a design output, analysis view, or illustrative rendering.

## 8. Author

**Ahmad Akram** — Civil Engineering

Other group-member names and personal registration numbers have intentionally been omitted from this public portfolio copy.

## 9. Source and scope note

This document is a cleaned portfolio summary based on the academic report text supplied for the project. It does not replace the original report, Civil 3D drawing, survey data, calculation sheets, or applicable design standards. Unresolved numerical conflicts have been retained as explicit limitations rather than silently reconciled.
