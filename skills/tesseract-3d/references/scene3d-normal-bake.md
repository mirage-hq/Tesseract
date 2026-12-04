# Normal-map bake

This Tesseract CLI preparation request is part of the stable project format.

A normal bake moves a detailed surface's shading onto a low-poly Mesh3D as a tangent-space normal map (Blender's Bake with Selected to Active, or Bake from Multires). The low-poly mesh then shades like the detailed one at a fraction of its triangles.

It runs in two steps, as every resource request does: `tsrct project prepare` bakes the map into a new PNG and freezes an `applyFxScene3DMeshNormalBake` action, and `tsrct project apply` publishes both at once.

```json
{"type":"prepareScene3dMeshNormalBake","compositionId":"main","layerId":1,"itemId":30,
 "timeMs":0,
 "source":{"type":"item","itemId":20},
 "rays":{"extrusion":8,"maxRayDistance":0,"cage":"extruded"},
 "normalMap":{"assetId":"rock-normal-1","width":2048,"height":2048,"supersampling":2,"margin":16},
 "replaceExisting":false}
```

```sh
tsrct project prepare --project scene.tsrct --request bake.json --output-dir baked
tsrct project apply --project scene.tsrct --actions baked/actions.json --assets baked/assets.json --output scene.tsrct
```

## Request

- `itemId`: the Mesh3D the map is for. Its UV0 lays the map out; give it UVs first (`unwrapUvs` or a UV projection). Its whole modifier stack is baked as Playback draws it.
- `timeMs` (default 0): the composition time both surfaces are evaluated at.
- `source`: where the detail comes from.
  - `{"type":"multires","level":null}`: the target's own multires detail (Bake from Multires). `level` picks a level; omitted or null reads every level. The target is baked at its modifier's `levels`.
  - `{"type":"item","itemId":20}`: another item's surface as drawn: a Mesh3D with its whole stack at its `renderLevels`, a Model3D or a Text3D. It may be hidden. To bake several items, join them first.
- `rays`, in the target's local pixels:
  - `extrusion` (required): how far out from the target's surface each ray starts before it is cast back toward it (Blender's Extrusion). Detail that stands farther out than this is missed; use about the largest distance between the two surfaces.
  - `maxRayDistance` (default 0, unlimited): the farthest a hit may lie from where its ray starts.
  - `cage` (default `extruded`): rays start out along the normal averaged over every face at a position, so the starting shell stays closed across hard edges and UV seams. `none` starts them along each face's own shading normal, as Blender does without a cage; texels along hard edges can then miss.
- `normalMap`: `assetId` (unused, or the ID of the image being superseded; prepare adds `-2`, `-3`, etc. to find a fresh ID and reports the actual ID), `width` and `height` in texels, `supersampling` (default 1: rays per texel along each axis, so 2 casts 4 per texel and smooths edges) and `margin` (default 16: texels the map extends past each UV island, so filtering at seams reads the island).
- `replaceExisting` (default false): see below.

## Result

The image is an 8-bit RGB PNG with no colour profile: `(x, y, z) × 0.5 + 0.5`, +Y up the image (glTF and OpenGL's convention, Blender's default). The action sets the `normal` input of each material the mesh's drawn faces use to that image, read as a tangent-space map through UV0 (`{"type":"texture", ... "interpretation":{"type":"normal","flipY":false}}`). Its factor is a unit tangent-space +Z, so the map is applied at full strength.

Applying is refused, with the reason and a code at the end of the message, when:

- a slot's material is a scene material another item (or a material variant) also uses: copy it with `makeFxScene3DMaterialUnique` first `[mesh_bake_shared_material]`;
- a material's normal input is connected to its material graph, unless `replaceExisting` is true `[mesh_bake_normal_connected]`;
- a slot draws a model's native material rather than an authored one `[mesh_bake_slot_not_authored]`;
- the document changed after `prepare`: prepare again.

Preparing is refused when the target's subdivision or multires modifier draws different levels in Playback (`levels`) and Export (`renderLevels`), since one map cannot fit both: set both to the level to bake for `[mesh_bake_levels_differ]`. It is also refused for a target whose UVs cover no texel `[mesh_bake_target_without_uvs]`, a multires source on a mesh without a multires modifier `[mesh_bake_no_multires]`, a source that is the target itself `[mesh_bake_source_is_target]` and a source without area `[mesh_bake_source_empty]`.

A re-bake replaces the image the normal input read before; that image leaves the package in the same apply when nothing else names it, and the apply lists it in `removedAssets`.

The project does not record how a map was baked. After changing the target's UVs or shape, or the source, bake again.

## Report

`project prepare` prints a `report`: `coveredTexels` (texels inside the UV islands), `bakedTexels`, `missedTexels` (covered texels no ray hit; they are flat), `marginTexels`, `overlappingTexels`, `flippedUvTriangles` (triangles whose texture reads mirrored from outside: the triangles of the faces the UV report counts as `flippedFaces`, 0 on an upright layout), `degenerateUvTriangles`, `maxDeviation` and `meanDeviation` (distance between the two surfaces along the rays), `sourceTriangles`, `targetTriangles`, `slots`, `replacedAssets`, `threads`, `bakeSeconds`, `encodeSeconds` and `warnings`. Warnings end with a code: `[mesh_bake_rays_missed]` (raise `extrusion`), `[mesh_bake_uv_overlap]`, `[mesh_bake_nonuniform_scale]`, `[mesh_bake_material_variants]`, `[mesh_bake_image_exceeds_webgpu_limit]` (wider than 8192 texels) and `[mesh_bake_transferred_faces]` (a Boolean with `materialMode` `transfer` draws its cut walls with the cutter's materials: the map covers only the mesh's own faces and goes into the mesh's own materials; `targetTriangles` counts only those).

## Recipe: sculpt, then bake onto the base

1. Make two Mesh3D items over the same polygons, each with its own Mesh Data: the high one (item 20) with a `multires` modifier, the low one (item 30) with UV0 (author `uv0` on its faces, or `unwrapUvs`) and an inline material.
2. Sculpt item 20: `multiresSubdivide` a few times, then `multiresSculpt` (see [multires](scene3d-multires.md)).
3. Bake item 30 with `{"type":"item","itemId":20}` and an `extrusion` a little above the tallest detail. Check `missedTexels` and the warnings; raise `extrusion` if rays missed.
4. Hide or remove item 20. Item 30 now shades like the sculpt.

A [retopologized](scene3d-retopology.md) mesh works as the low one the same way: give it UVs and bake from the original.

To bake a mesh's own multires detail instead (Bake from Multires), set its modifier's `levels` and `renderLevels` to the low level, then bake with `{"type":"multires"}`.

Catmull–Clark rounds an open mesh's corners in, so texels at the low mesh's open corners can find no detail below them and stay flat; the report counts them in `missedTexels`.

## Check the UVs and the map

Look at the layout and the map instead of reading only the report. Here item 30 is the low mesh, item 20 the source and `rock-normal-1` the baked image; the views need no extra materials or lights.

1. Before baking, draw the low mesh's UVs (no `--time`): `tsrct preview --project scene.tsrct --output .tesseract-work/uv.png --uv-layout scene3d:main:1/30`. Faces should be blue, with no magenta stripes (two faces on the same texels become `overlappingTexels` in the report) and islands of about the same texel size (`--uv-stretch area`). See [check a mesh's UV layout](scene3d-basics.md#check-a-meshs-uv-layout).
2. After preparing and applying, show the image as stored, on the surface: `tsrct preview --project scene.tsrct --time 0 --output .tesseract-work/normal-map.png --clay scene3d:main:1/30 --surface texture:rock-normal-1`. Look for smears, black gutters at island borders and flat `128,128,255` patches where rays missed. A colour change along island borders is expected here: each island has its own tangent frame, so the same surface direction has different tangent-space colours on either side. Judge seams in the shading (step 3), not in this view.
3. Compare the shading: `--clay scene3d:main:1/20 --surface normals` (the source) against `--clay scene3d:main:1/30 --surface normals` (the low mesh with the map applied). The colour shapes should match; a jump at a UV seam means the map and the low mesh's tangents disagree there. `--surface input:normal` shows the tangent-space value the renderer reads from the map.
4. Add `--wireframe` to see the low mesh's seams (red) over either view.

Clay views use the composition time (`--time`, in seconds; match the request's `timeMs`). They draw the item named in `--clay` even when it is hidden, so view the hidden source by naming it; do not show it again for the views. The same checks for other maps are in [the bake check recipe](scene3d-basics.md#recipes-retopology-uv-and-bake-checks).

## Differences from Blender

- The map is in the frame Tesseract's renderers decode normal maps in: the tangent follows the UVs' U direction made perpendicular to the interpolated normal, and the bitangent points up the image. Blender uses MikkTSpace. Maps baked here and in Blender are not interchangeable; bake in the program that renders the map.
- Normals come from the source's geometry; normal maps on the source's materials are not baked in.
- Bakes run on the CPU. The same request gives the same bytes at every thread count.
- Ambient-occlusion, curvature, ID and height maps are a separate request: see [map bake](scene3d-map-bake.md).
- Not supported: a cage object. Colour maps (a material's base colour and other inputs, vertex colours) are a [map bake](scene3d-map-bake.md).
