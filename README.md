Cofchy™

# Zero Circle Geometry Standard & STL Measurement Engine v2

Offline JavaScript STL measurement engine and draft geometry encyclopedia. Open `index.html` in a browser, select an ASCII or binary STL, choose input and output units, optionally enter density and target XYZ dimensions in mm, then click Measure STL. Print or export JSON. No dependencies or server required.

## Features
- Bounds, dimensions, area, conditional volume and mass, mesh edge diagnostics and Zero Circle index.
- Input/output units: micrometers, millimeters, centimeters, meters, inches and feet.
- Scale checks against target XYZ, per-axis correction factors and adjustable tolerance (default 0.05 mm).
- STL is unitless; warnings are advisory, not automatic unit detection. No automatic rescaling of source STL.
- Edge diagnostics are not full mesh validation; self-intersections and shell nesting are not checked.

## Files
- `index.html`: standalone application
- `src/zc_measure.js`: reusable JavaScript engine
- `docs/Zero_Circle_Geometry_Standard.pdf`: original standard draft (v1)
- `docs/scale-checks.md`: v2 measurement addendum
- `examples/test_cube_20mm.stl`: reference cube

## License
CC BY-NC-ND 4.0. See LICENSE. This is a source-available project, not an OSI open-source license. Redistribution of modified versions requires separate permission.
