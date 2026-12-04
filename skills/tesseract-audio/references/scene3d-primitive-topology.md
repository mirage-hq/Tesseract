# Primitive topology

These native Scene3D geometry fields are part of the Tesseract CLI's stable project format.

Use these geometry records on `Mesh3D` layers, including when creating or replacing geometry through the normal typed Scene3D actions. Counts are static structural fields, not animatable properties. `radius` and the existing dimensional properties retain their normal animation behavior.

- `sphere`: `segments` (longitude, default 48, range 3–10,000), `rings` (latitude, default 24, range 2–10,000).
- `cylinder` and `cone`: `segments` (default 48, range 3–10,000).
- `torus`: `segments` (major ring, default 48, range 3–10,000), `tubeSegments` (minor ring, default 24, range 3–10,000).
- `lathe`: `segments` per full revolution (default 48, range 3–10,000); a partial authored `angle` keeps its share of those intervals.
- `icosphere`: `radius` and `subdivisions` (default 2, range 1–10). Each subdivision after the first splits every triangular face into four. Smooth output shares vertices except at UV seams and poles, with UVs in `[0, 1]`.

Example geometry: `{"type":"sphere","radius":100,"segments":12,"rings":6}`.

Example geometry: `{"type":"icosphere","radius":100,"subdivisions":2}`.

Make Editable uses the authored topology counts and bakes the same base geometry used for rendering. Omitting counts preserves existing primitive tessellation. Box and plane records are unchanged. An editable icosphere is all triangles, as in Blender (`20 × 4^(subdivisions − 1)` of them); the other primitives' quads stay quads.
