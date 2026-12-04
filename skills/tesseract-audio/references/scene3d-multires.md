# Multiresolution (multires)

The `multires` Mesh3D modifier and the editable mesh's `multires` record are part of the Tesseract CLI's stable project format.

It is Blender's Multiresolution modifier: an editable Mesh3D stores sculpt detail above its polygons, and the modifier draws it at a chosen level.

To sculpt a head or a face, block it out first with [recipe 24](scene3d-recipes.md#24-sculpt-a-stylized-head-from-a-blockout).

The detail lives on the editable mesh record, inline in the project:

```json
"multires": {"levels": 2, "displacements": [[0, 0, 0.5], ...]}
```

- `levels` (1 through 31): Catmull–Clark levels above the stored polygons.
- `displacements`: empty while nothing is displaced, otherwise exactly one `[tangent, bitangent, normal]` offset (local pixels) per top-level grid point. Every face corner owns a square grid of `side × side` points, `side = 2^(levels - 1) + 1`, from its vertex (`u = v = 0`) to the face center; `u` points toward the midpoint of the edge to the next corner and `v` toward the midpoint of the edge from the previous corner. Grids are listed for faces in order and corners in order, each row by row (`v` major).

The modifier is `{"type":"multires","id":10,"levels":1,"renderLevels":2}`. `levels` is drawn in Playback, Apply and inspection, `renderLevels` by an export; omit either to draw every stored level, and larger values are clamped. Level 0 draws the stored polygons. It must be the first geometry modifier (only `uvProject` may come before it) of an editable Mesh3D, so it is evaluated before an armature. Blender also allows deform-only modifiers before Multires; the importer reorders them and reports the approximation. It is not available on Model3D nodes.

Drawing refines the faces by the [`subdivisionSurface`](scene3d-subdivision-surface.md) rules (creases, Boundary Smooth "All", UVs "Keep Boundaries") to the drawn level, then moves each refined vertex by its grid point's displacement in that point's frame: the smooth normal, the grid's `u` direction along the refined edge, and their cross product. Below the top level each vertex takes the displacement of the top-level point it coincides with, a preview. Blender displaces the limit surface; this displaces the refined surface the `subdivisionSurface` modifier draws. Importing a `.blend` converts Blender's detail into these frames (decoded in Blender's skewed frame rebuilt on the refined surface), so imported detail matches Blender's up to the refined and limit surfaces' difference; a few points where Blender's frame degenerates are rebuilt from their neighbours and reported. Exporting to `.blend` writes the drawn detail back through the same frame, so Blender draws it as Tesseract does up to the same surface difference.

Mesh edit operations change the levels: `{"type":"multiresSubdivide"}` adds one (Catmull–Clark; the first creates `levels: 1`; with detail, it keeps every stored displacement where the new grid points coincide with old ones and gives the points between the mean of the old points around them in their grid, so every old level draws exactly as before and `multiresDeleteHigher` back to the old level restores the old detail; a level whose refined triangles need more than 32-bit indices is refused), `{"type":"multiresDeleteHigher","levels":n}` keeps the lowest `n` (0 removes the data), `{"type":"multiresUnsubdivide"}` rebuilds a base whose quads are one Catmull–Clark level of a coarser mesh one level lower and keeps the old surface as one more level of detail (one level per call), `{"type":"multiresSculpt","level":1,"samples":[...]}` sculpts the surface drawn at `level` (default: the top level) with the `sculpt` brushes (dabs at a `center` or `stroke` paths, so draw a groove or ridge as one stroke) and stores the result as detail (below the top level, each grid's change is spread bilinearly to the higher points; the mask takes base `faces`, `within` measured on the drawn sculpt surface, and the faces of a `select` resolved on the base mesh; a `select` with a vertex outside its selected faces, such as a vertex or edge selection that covers no whole face, is refused, since base vertices are not grid points), and `{"type":"multiresApplyBase"}` moves the vertices by the detail at their corners and re-stores it so the top level draws unchanged (Blender fits the base through its smoothing instead).

Skin-scale detail (pores, wrinkles, fine cracks) belongs on a high level whose points are a fraction of the detail apart, sculpted with a sample's `texture`, Blender's procedural brush textures (see Sculpt Mode in [Blender equivalents](scene3d-blender.md)). Pores: a `draw` stroke with positive strength and a tiled Voronoi texture leaves a pit at each cell's feature point; one texture unit is the sample radius, so `noiseScale` 0.05 at radius 30 spaces them about 1.5 px apart. Wrinkles: hard clouds (`noiseType` `hard`) fall to 0 along thin creases; stretch them with `scale` and turn them with `angle`:

```json
{"type":"multiresSculpt","samples":[
 {"brush":"draw","radius":30,"strength":0.3,
  "stroke":{"points":[[-40,0,48],[40,0,48]],"projectToSurface":true},
  "texture":{"procedural":{"type":"voronoi","noiseScale":0.05},"mapping":"tiled"}},
 {"brush":"draw","center":[0,10,48],"radius":12,"strength":0.4,"falloff":"smoother",
  "texture":{"procedural":{"type":"clouds","noiseType":"hard","noiseDepth":1,
   "noiseScale":0.3},"scale":[1,4,1],"angle":15}}]}
```

To stamp a logo, a decal or a scan detail, use an image as the texture. Import a white shape on a transparent background as an image (an 8-bit PNG), note its file's SHA-256 (`shasum -a 256 logo.png`), and press it in with one `draw` dab: `useAlpha` false makes the transparent background read 0 so only the shape moves, the `constant` falloff counts the whole image, the image spans two radii across the dab (`areaPlane`), `angle` turns it, `extension` `extend` stops it tiling, and a negative strength embosses inward. Run it with `tsrct project apply`, which reads the image from the project; a different file under the same asset ID is refused:

```json
{"type":"multiresSculpt","samples":[
 {"brush":"draw","center":[0,0,48],"radius":25,"strength":2,"falloff":"constant",
  "texture":{"image":{"assetId":"logo","sha256":"<the file's SHA-256>","useAlpha":false,
   "extension":"extend"},"angle":15}}]}
```

The texture's value is the luminance of the image's color (white 1, black 0), as in Blender. With `useAlpha` true (Blender's default) a partly transparent pixel reads its full color, so soft edges turn hard; keep `useAlpha` false for an alpha mask.

While a mesh has multires data, edit operations that change its vertices or faces (subdivide, delete, extrude, flip and the like), separate and join are refused (`multiresUnsubdivide` rebuilds them under a new level instead); moving vertices, sculpting and attribute edits keep the detail. Apply of the modifier bakes the drawn level into quads and drops the detail.

Size: the editable mesh record, detail included, is stored inline in the project, and each level multiplies the detail by about four. Mesh inspection (the editable mesh description) reports `storedBytes`, the exact bytes the whole record takes in the project, and `multires` with `gridPoints` (`null` when the count is beyond what the device addresses), `displacements`, `storedBytes` (the detail's share of the record) and `nextLevelGridPoints` (omitted at 31 levels). A dry run of `multiresSculpt` moves no base vertex; it reports `movedGridPoints`, how many top-level grid points the stroke moves, and `maxDisplacement`, the largest move, so a dab that misses the surface shows 0. `tsrct project apply --dry-run` reports every mesh edit's `storedBytes` under `meshEdits`: the record's size `before` and the size the edit would reach `after`. Check it before `multiresSubdivide` and before the first `multiresSculpt` of a level (which stores a displacement for every grid point at once): every device that opens the project loads, saves and syncs the whole record, so use the lowest level that holds the detail. `multiresDeleteHigher` removes levels you do not need. When the device cannot allocate the memory a `multiresSubdivide`, `multiresSculpt`, `multiresApplyBase` or `multiresUnsubdivide` needs, the edit is refused with an error naming the operation and the bytes it needed, and the mesh is unchanged; keep fewer levels or use a coarser base mesh.
