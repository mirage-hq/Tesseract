# Manual retopology

These native editable-mesh operations are part of the Tesseract CLI's stable project format.

Manual retopology draws a new, clean quad mesh over a reference surface (a sculpt, a scan, an imported model), as retopology snapping does in Blender. You place the new vertices, and they snap onto the reference; the reference itself is never edited. For an automatic quad remesh, see [retopology](scene3d-retopology.md). To keep openings such as eyes and a mouth while `retopologize` lays out the rest, cut them first and set `preserveBoundary`, as [recipe 24's low-poly step](scene3d-recipes.md#low-poly-copy-with-eye-and-mouth-openings) does; draw rings around them by hand with the steps below.

All three operations are `editFxScene3DMesh` operations on an editable Mesh3D. Each one names the reference item as its `target`, which must be another Mesh3D, Text3D or Model3D of the same Scene3D. Positions are in the edited mesh's local pixels. The reference is read as it is drawn at 0 s: with its modifiers (a `displace` included, its packaged image read from the project) and in its own placement. A Text3D is read with the project's fonts and a Model3D as its packaged model is posed (its clip, pose stack and constraints), so you can retopologize an imported scan or a posed character directly. `tsrct project apply` (with `--dry-run` too) and `tsrct evaluate` read them from the project; if the model or the text's font cannot be loaded, the edit is refused with the reason and changes nothing.

| Operation | Blender | What it does |
| --- | --- | --- |
| `snapVertices` | Snap to Face Nearest / Face Project | Moves the selected vertices onto the reference |
| `addGeometry` | Add vertices, then Fill (F) | Adds vertices (snapped when `snap` is given) and faces over them and existing vertices |
| `extrudeEdges` | Extrude (E) on boundary edges | Grows a strip of quads from boundary edges, snapping the new row |

The snap controls are the same everywhere:

- `mode` is `nearest` (the closest surface point), `alongNormal` (along the vertex's normal) or `alongDirection` (along `direction`, for example the front view's `[0,0,-1]`). The projection modes take the nearer hit in front of or behind the vertex. A vertex whose projection misses stays where it is.
- `offset` (px) keeps the vertex that far outside the surface.

`addGeometry` and `extrudeEdges` accept `nearest` or `alongDirection` in `"snap":{"target":…,"mode":…}`. To project along normals, create the faces first, then run `snapVertices` with `mode: "alongNormal"`. `snapVertices` takes the controls at its top level, with `selection` (vertices, edges, faces, or a `within` volume; omit it to snap every vertex) and `keepOnPlanes`.

## Retopologize a head with a Mirror modifier

The reference is a sculpted head, Mesh3D 40, symmetric across its local x = 0 plane. Build only its right half (x ≥ 0) and let a Mirror modifier draw the left half.

1. **Set up.** Add a Mesh3D at the head's origin with the same rotation and scale, so that its x = 0 plane is the head's mirror plane. Give it a small `plane` primitive and make it editable with `makeFxScene3DMeshEditable`. Its one quad is a seed that you delete later. Add the modifier `{"type":"mirror","id":31,"x":true,"merge":true}` to the new mesh. Hide the head when you judge renders, but keep it in the scene: the operations read it either way.

2. **Draw loops around the eye and the mouth.** Add each ring of quads in one `addGeometry`. List the ring's vertices in front of the face, then its quads. With `alongDirection` from the front, the vertices drop straight onto the face, so their x and y stay as given:

   ```json
   {"type":"editFxScene3DMesh","compositionId":"main","layerId":1,"itemId":30,"dataEditMode":"shared","operation":
    {"type":"addGeometry",
     "vertices":[[30,40,200],[50,40,200],[50,60,200],[30,60,200],[22,32,200],[58,32,200],[58,68,200],[22,68,200]],
     "faces":[[8,9,5,4],[9,10,6,5],[10,11,7,6],[11,8,4,7]],
     "snap":{"target":40,"mode":"alongDirection","direction":[0,0,-1]}}}
   ```

   Face indices count the mesh's existing vertices first and then the new ones: with the seed quad's vertices 0–3, the inner ring here is 4–7 and the outer ring 8–11. New faces that join existing faces are wound to match them. A ring that touches nothing yet is turned to face out of the reference. Put the mouth ring's inner and outer vertices on the center line at x = 0; snapping from the front keeps x = 0 exactly.

3. **Grow the surface.** Extrude rows from open edges and snap them. Describe the mesh to find edges: `boundaryEdges` lists every edge of one face, and `boundaryLoops` lists them in order.

   ```json
   {"type":"extrudeEdges","edges":[[8,9],[9,10]],"offset":[0,-15,0],
    "snap":{"target":40,"mode":"nearest"}}
   ```

   To close a gap between two rows, use `addGeometry` with only `faces` over existing vertices (Fill). A face that would put a third face on an edge, duplicate a face or have no area is refused.

4. **Settle onto the surface and keep the seam.** Snap everything once more, keeping the center-line vertices on the mirror plane:

   ```json
   {"type":"snapVertices","target":40,"mode":"nearest","keepOnPlanes":["x"]}
   ```

   With `keepOnPlanes`, a vertex within 0.005 px of the x = 0 plane, and any vertex the snap would carry across it, ends on the plane. Without it, the halves can open a gap or overlap at the seam. Delete the seed quad with `deleteFaces`.

5. **Check the result.** Run each batch with `tsrct project apply --dry-run` first. For these operations, `meshEdits` reports:
   - `snap`: how many vertices moved and missed, and the max and mean distance to the reference before and after.
   - `topology`: the new vertex and face counts.
   - `quality`: `interiorPoles` (interior vertices with other than four edges), `nonQuadFaces` and, when the edit snaps, `reference.flippedFaces` and `reference.distance`.

   For the whole mesh, run:

   ```sh
   tsrct evaluate --project head.tsrct --report scene3d.topology --report-arg scene3d.topology:reference=40
   ```

   Aim for:
   - no `nonQuadFaces`;
   - a few poles, only where loops meet (around the eye and mouth corners);
   - no `flippedFaces` (fix them with `flipFaces` or `recalculateNormals`);
   - a small `distance.max` compared to your edge length.

   A missed vertex or a large distance usually means that a row was extruded past the reference's silhouette; move it back with `translate` and snap again.

When the layout is done, you can add a `subdivisionSurface` modifier and a `shrinkwrap` modifier onto the head to fit the smoothed surface. Apply the mirror if you need one mesh.
