# Subdivision surface

The `subdivisionSurface` Mesh3D modifier and the editable mesh's creases are part of the Tesseract CLI's stable project format.

It is Blender's Subdivision Surface (Catmull–Clark) at Blender's defaults, on the incoming polygons:

- `levels` (default 1): refinement levels in Playback, Apply and inspection (Blender's Levels Viewport). Zero is identity.
- `renderLevels` (default 2): refinement levels an export draws (Blender's Render).
- `boundarySmooth`: `"all"` (default, Blender's default) smooths open-boundary corners; `"keepCorners"` keeps boundary vertices of one face as sharp corners.

All three are plain, not animatable. Each level turns an n-gon into n quads, and Apply writes those quads as editable faces.

Example modifier: `{"type":"subdivisionSurface","id":10,"levels":2,"renderLevels":3}`.

The input must be polygons: an editable Mesh3D base (Make Editable a primitive first), and before it only modifiers that output polygons (point deformers, displace, vertex weight modifiers, data transfer, mirror, solidify, bevel, linear subdivide, Boolean, decimate and remesh). Otherwise drawing and Apply fail with `subdivisionSurface needs polygons`. The modifier is not available on Model3D nodes.

Vertices are joined by bitwise-equal position, not by mesh vertex identity. Coinciding but separate vertices are welded: a `mirror` without `merge` is smoothed across its seam (Blender keeps the seam open), and parts touching at one vertex share it as a pinned corner. Split copies of one vertex that a modifier moves apart even slightly (`displace` with `seamMode: "split"`) become an open, infinitely sharp boundary that cracks. Merge such seams before the modifier when you need Blender's result.

Creases: an editable Mesh3D record may list `edgeCreases` (`[{"edge":[a,b],"crease":0.5}]`) and `vertexCreases` (`[{"vertex":v,"crease":1}]`), each crease in `(0, 1]`. Edge crease and bevel weight entries must name existing face edges and are written with the smaller vertex index first. Set creases with the mesh edit operations `{"type":"setEdgeCreases","edges":[[a,b]],"crease":0.5}` and `{"type":"setVertexCreases","vertices":[v],"crease":1}` (0 removes). A crease of 1 is infinitely sharp at every level, as in Blender; 0.5 (sharpness 2.5) rounds it from the third. Other edit operations keep creases with their edges; point deformers, displace, data transfer, vertex weight modifiers, mirror and solidify carry them through the stack, and bevel, linear subdivide, `subdivisionSurface` itself, Boolean (target and operand) and decimate keep them with the edges they come from, as Blender does: every piece of a creased edge (also a decimate chord) and both boundary edges of a beveled creased edge's strip stay creased, and so do the creased vertices they keep (inner strip edges, subdivision inner edges and intersection curves are uncreased). New vertices take vertex creases like their other point data: a bevel's from the vertex it cuts them from, a linear subdivision's or subdivision surface's midpoints and centres the average of their edge's ends and their polygon's corners; Boolean cut points are uncreased. Remesh and Loop subdivision drop them.

UVs are smoothed inside their islands and kept linear along island boundaries (Blender's "Keep Boundaries"), and the UV where a seam ends inside an island stays put; colors and vertex-group weights interpolate linearly. Normals are smooth on the refined surface. Positions are not projected to the limit surface (Blender's Use Limit Surface is on by default), so they sit slightly inside Blender's at the same level.
