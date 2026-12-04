# Retopology

This native editable-mesh operation is part of the Tesseract CLI's stable project format.

`retopologize` replaces an editable Mesh3D with a new quad-dominant mesh over the same surface, as Blender's QuadriFlow Remesh does. Its quads follow the forms but make no deliberate edge loops: for a face that will deform (rings around the eyes and the mouth, as a Blender artist draws them), draw those loops yourself with [manual retopology](scene3d-manual-retopology.md#retopologize-a-head-with-a-mirror-modifier), or at least give `retopologize` `exact` guides along them (below). Apply it with `editFxScene3DMesh`; `tsrct project apply --dry-run` with the same operation reports what it would produce under `meshEdits` without changing anything.

```json
{"type":"retopologize","targetFaces":2000,"preserveSharp":true}
```

- `targetFaces` (required, at least 1): the face count to aim for. Results land within about 5% of it (up to about 6% on the sculpted heads measured). QuadriFlow's integer stage alone misses by 20 to 50% on sculpted input, so the remesher solves up to 16 layouts at nearby edge lengths and keeps the nearest; on dense input a remesh can take several seconds.
- `seed` (default 0): picks the random start of the field optimization. Equal seeds give equal meshes on every platform; try another seed for a different layout.
- `preserveSharp` (default false): quad edges follow edges whose faces meet at more than 60 degrees (box edges, creases).
- `preserveBoundary` (default false): quad edges follow the open boundaries.
- `symmetry` (default none): local axes, for example `["x"]`. The mesh is cut at each axis's plane through the origin, the positive part is remeshed with an equal share of `targetFaces` and mirrored back, so the result is exactly mirror symmetric. The cut is always kept straight; other openings follow `preserveBoundary` as without symmetry. Faces lying in a mirror plane (the flat cap of a half model) are dropped first, so a capped half becomes one closed whole. The cut seam is welded, also where it meets an open boundary that crosses the plane, so the output is closed wherever the input was.
- `guides` (default none): curves on the surface that the quad edges follow (below).
- `adaptiveDensity` (0 to 1, default 0): more faces where the surface curves; at 1, a feature about one target edge across gets up to four times the faces.
- `density` (default none): a density map from a vertex group or a mask (below).

## Guides

Guides make edge loops follow eyes, a mouth, a jawline or a panel line. A guide places one loop on its line; it does not build the concentric rings around an eye or a mouth. Draw those rings with [manual retopology](scene3d-manual-retopology.md). To keep openings such as eyes and a mouth, cut them before retopologizing and set `preserveBoundary`, as [recipe 24's low-poly step](scene3d-recipes.md#low-poly-copy-with-eye-and-mouth-openings) does. Each guide is one of:

```json
{"type":"curve","curve":{"vertices":[[-40,10,48],[0,14,52],[40,10,48]],"inTangents":[[0,0,0],[-15,0,0],[0,0,0]],"outTangents":[[0,0,0],[15,0,0],[0,0,0]],"closed":false},"follow":"exact"}
{"type":"edges","edges":[[12,40],[40,41],[41,77]],"strength":0.6}
{"type":"marked","mark":"sharp"}
```

- `curve`: a Bezier curve given inline, in the mesh's local pixels, the same shape `knifeProject` takes. Every point must lie on the surface (within 0.5% of the original mesh's largest bounding-box extent). To follow a Curve3D item, copy its points into the operation: the operation keeps its own copy, so editing the item later does not change what was applied.
- `edges`: existing edges as vertex pairs, in any order, forming one path or one loop.
- `marked`: the mesh's own sharp edges (`"mark":"sharp"`) or UV seams (`"mark":"seam"`). Each chain of them becomes an exact guide.
- `follow`: `soft` (default) turns the quad edges near the guide along it, by `strength` (more than 0, at most 1; default 1). `exact` puts an edge loop of the quads on the guide.

Refused, with the guide's index in `guides`: a point off the surface (the point index counts the points of the curve after its curved spans are split into 12 segments each, or the vertices along an `edges` chain), a guide crossing itself, two exact guides crossing at less than 30 degrees (straight end-to-end continuations are allowed), a strength outside the range, an edge that is not an edge of the mesh (named with the guide), edges that do not form one chain, and `marked` on a mesh that has none of those edges.

With `symmetry`, a guide on the removed side of the plane is mirrored onto the kept side, a guide crossing the plane is cut there and only its kept part is followed, and a guide lying on the plane is dropped, or the chain of a `marked` guide that lies on it (the report's `notes` says so). Every guide point is checked on the whole mesh first, and the kept-side solve uses the same distance limit. Generated cut points are projected to the nearest point on the kept surface. A mirrored guide whose image misses the kept side's surface (the sculpt is not symmetric under it) is refused as such, with the guide and point. Symmetric guides work: sharp edges or seams marked on both halves, or an exact curve around each eye. A mirrored guide that lands on a kept-side guide with the same `follow` (within a sixteenth of a target edge along its whole length) is dropped, and the kept one, with its strength, is followed for both; `notes` names the pair when they are different guides. A mirrored guide that overlaps a kept one only partly is still refused as two exact guides crossing at less than 30 degrees.

## Density

```json
{"type":"retopologize","targetFaces":3000,"adaptiveDensity":0.5,"density":{"vertexGroup":"face_detail","range":[0.5,4]}}
```

- `density`: `{"vertexGroup": name}` or `{"mask": mask}` (the sculpt mask: `vertices` with optional `weights`, `faces`, `within`), exactly one, with `range` `[min, max]` (default `[1, 4]`, `0 < min <= max`). A vertex of weight 0 asks for `min` times the even face density and one of weight 1 for `max`, linearly between. An unknown vertex group is refused.
- `adaptiveDensity` and `density` multiply. The combined density is limited to a quarter to four times even and changes gradually between neighboring areas.
- Density only moves faces around: the total stays near `targetFaces`.
- Where the density changes, the remesher adds pairs of 3- and 5-edge vertices, so the quads shrink evenly in both directions, also along a `symmetry` seam and a preserved boundary.
- Density is a target, not a guarantee. On test shapes each density band gets within about 10 to 20% of the faces it asks for. Detail finer than about one target edge is averaged: `adaptiveDensity` gives a bumpy patch more faces overall, not a step at every bump. Check the report's `densityBands` with `--dry-run` and raise `max` if an area stays too coarse.
- With `symmetry`, the density is read from the whole mesh, so both sides follow the same map.

Omitting `guides`, `adaptiveDensity` and `density` gives exactly the result without them.

Input rules:

- The surface must be an oriented manifold: every edge on at most two faces, wound the same way on both, and the faces around each vertex forming one fan. Anything else is refused with the offending edge or vertex (your mesh's vertex indices, also with `symmetry`); run Repair first.
- Shape keys are refused (they would have no vertices to offset); apply or remove them first.
- A surface without area (for example every face collinear, or scaled to zero on two axes) is refused, and so is one far too thin for its length (a strip longer than about 4,000 times `targetFaces` times its width); dissolve degenerate faces or give the surface width first.
- A closed input gives a closed output. A gap the quads leave away from the input's own openings is closed by one polygon, or, where the quads fold over a small gap, merged shut.
- With `preserveBoundary`, each opening keeps its own outline: its boundary vertices return to their own opening, never a nearer one, so separate openings (two eyes, an eye and the mouth) stay separate holes.

What the result guarantees:

- The new vertices lie on the old surface, and quads facing against it or overlapping themselves (bowties) are removed. Exceptions: a concave quad can remain where a thin feature meets the surface (it draws as two outward triangles), and along a preserved boundary that crowds the quads (openings cut into a sculpt) a few slivers can still face the wrong way, at most 8 at 1,500 faces and none at 3,000 with `symmetry` on recipe 24's head. A boundary row squeezed to nothing loses its outer corner or is dropped, and a corner of a quad never piles up more than six quads.
- A feature about one target edge across (a sculpted ear) can leave a thin quad or two; raise `targetFaces` or `adaptiveDensity` for it.
- Each quad starts at a corner of its flatter diagonal, the diagonal renderers, bakes and the UV unwrap split it along, so a quad across a crease is drawn bent along the crease, not across it. The mirrored half of a `symmetry` result keeps the mirrored diagonals.
- With `symmetry`, the kept half is mirrored exactly, as in Blender. Where the sculpt is not symmetric (a stroke on one side only), the mirrored half sits off the surface by that difference; `maxDeviation` shows it.
- A crease narrower than about one target edge (a lip line, an eyelid) is followed only roughly. Give it an exact `curve` guide along the crease, or raise `targetFaces` or `adaptiveDensity`, so an edge loop runs along it.

What moves to the new mesh:

- Vertex groups (names, order, locks), UVs, corner colors and face regions, each from the nearest point of the old surface, interpolated over its triangle. A quad that would straddle a UV seam or a region boundary becomes the triangles it draws.
- Seams are rebuilt along the new UV islands when the old mesh had seams.
- Sharp edges, edge creases and edge bevel weights are kept where the new edges run along them. Old marked edges that share vertices form chains; a new edge takes the mark when both its ends and its midpoint lie within 0.3 of its own length of one chain, and it runs within 30 degrees of the old marked edge nearest its midpoint, whose crease or weight it takes. A vertex crease moves to the new vertex nearest the creased vertex, within 0.3 of the mean new edge length. Turn on `preserveSharp` so quad edges follow the hard edges: without it few new edges run along them, and few are marked. Both halves of a `symmetry` result and its welded seam are marked alike.
- Custom normals: each new corner takes the custom or shading normal of the nearest old corner whose face points the same way, so both sides of a hard edge keep their own normals. A corner keeps it as a custom normal only where it differs from the normal the new mesh would derive anyway (flat areas and edges already shaded hard by sharp edges store none). A quad that would read two different normals at one corner becomes the triangles it draws. The normals are copied, not interpolated: on a coarse, smooth mesh with custom normals they step at the old vertex spacing instead of following the curve.
- `smoothAngle` is kept.
- Every vertex is new. Per-vertex data that follows vertex identity (cloth pins) moves to the new vertices nearest each old triangle's corners.

The preview's `retopology` field reports `targetFaces`, `faces`, `quads`, `nonQuadFaces`, `meanDeviation` (mean distance from the old surface to the new, local pixels) and `maxDeviation` (largest distance either way). With guides or density it also reports:

- `guides`: one entry per followed guide line (a `marked` guide or a guide cut by a symmetry plane can give several), with `guide` (its index in `guides`), `follow`, `length`, `coverage` (the share of its length that a quad edge runs along, within 30 degrees and a tenth of an edge length), `meanDistance`, `maxDistance` and `meanAngleDegrees` (to the nearest quad edge). With `symmetry` they are measured on the remeshed half.
- `densityBands`: for the `low` (below 0.8 times even), `mid` and `high` (above 1.25 times) density areas, their `area`, the `targetFaces` the density asks for there and the `faces` it got. With symmetry, these are sector values multiplied by the number of copies `k`; band targets sum to `k × ceil(targetFaces / k)` and face counts omit seam edits. Use the top-level `faces` for the final count.
- `notes`: guides, or chains of a `marked` guide, dropped because they lie on a symmetry plane, and mirrored guides followed as the kept guide they land on.
