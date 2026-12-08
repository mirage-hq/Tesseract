# Map bake: ambient occlusion, curvature, ID, height, material channels and vertex colours

A map bake writes per-texel maps of a surface onto a Mesh3D's UVs (Blender's Bake, with or without Selected to Active, and Bake from Multires):

- **ambient occlusion**: how much of the sky each point sees past the surface's own creases and contacts, so raster renders keep contact shadowing a low-poly mesh has lost;
- **curvature**: convex edges and concave recesses, for edge wear and dirt in a material graph;
- **ID mask**: a flat colour per material slot or face region, to mask materials in a material graph;
- **height**: how far a detailed surface stands out from the mesh, for bump or parallax shading;
- **material channel**: the value of one material input (base colour, roughness, metallic, emission, occlusion, or any input a material graph drives), so a procedural material becomes plain textures (Blender's Diffuse, Roughness, Emit bakes);
- **vertex colour**: the surface's vertex colours as a base-colour texture.

For a tangent-space normal map, use the [normal bake](scene3d-normal-bake.md); the two share their rays, image and refusal rules.

It runs in two steps, as every resource request does: `tsrct project prepare` bakes the maps into new PNGs and freezes an `applyFxScene3DMeshMapBake` action, and `tsrct project apply` publishes them at once.

```json
{"type":"prepareScene3dMeshMapBake","compositionId":"main","layerId":1,"itemId":30,
 "timeMs":0,
 "source":{"type":"item","itemId":20},
 "rays":{"extrusion":8,"maxRayDistance":0,"cage":"extruded"},
 "image":{"width":2048,"height":2048,"supersampling":2,"margin":16},
 "maps":[
   {"type":"ambientOcclusion","assetId":"rock-ao-1","samples":64,"distance":0},
   {"type":"curvature","assetId":"rock-curvature-1","radius":4,"contrast":1},
   {"type":"idMask","assetId":"rock-id-1","by":"materialSlot"},
   {"type":"height","assetId":"rock-height-1"}],
 "replaceExisting":false}
```

```sh
tsrct project prepare --project scene.tsrct --request bake.json --output-dir baked
tsrct project apply --project scene.tsrct --actions baked/actions.json --assets baked/assets.json --output scene.tsrct
```

`project prepare` changes nothing in the project: read its report (coverage, missed rays, warnings) first, as a dry run, and apply only when it is right.

## Request

- `itemId`: the Mesh3D the maps are for. Its UV0 lays them out; give it UVs first (`unwrapUvs` or a UV projection). Its whole modifier stack is baked, with subdivision and multires at their `levels`.
- `timeMs` (default 0): the composition time the surfaces are evaluated at.
- `source`: the surface the maps read.
  - `{"type":"target"}`: the mesh itself, each texel at its own point (Blender's Bake without Selected to Active). No rays: omit `rays`. A height map needs another surface and is refused.
  - `{"type":"multires","level":null}`: the mesh's own multires detail (Bake from Multires), as in the normal bake.
  - `{"type":"item","itemId":20}`: another item's drawn surface (a Mesh3D with its whole stack at its `renderLevels`, a Model3D or a Text3D), as in the normal bake. It may be hidden.
- `rays` (required for `multires` and `item`, refused for `target`): `extrusion`, `maxRayDistance` and `cage`, exactly as in the [normal bake](scene3d-normal-bake.md#request), in the target's local pixels.
- `image`: `width` and `height` in texels, `supersampling` (default 1: samples per texel along each axis) and `margin` (default 16: texels each map extends past its UV islands). All maps share them.
- `maps`: one or more of these, at most one of each type (`materialChannel`: one per `input`), each with a distinct `assetId`. An ID may be unused or name an image this bake supersedes. In the latter case, prepare adds `-2`, `-3`, etc. to find a fresh ID and reports the actual ID:
  - `{"type":"ambientOcclusion","samples":64,"distance":0}`: `samples` (default 64) rays per texel sample over the hemisphere, cosine-weighted; `distance` (default 0, unlimited) is the farthest an occluder counts, in the target's local pixels. Only the source surface occludes (with `target`, the mesh itself); other items do not.
  - `{"type":"curvature","radius":1,"contrast":1}`: the material graph `curvature` node's signed mean curvature, smoothed over `radius` (target local pixels, default 1), times `radius × contrast`, clamped to ±1. Both must be finite and positive, as for the node; radius 0 is refused. Like the renderer, a mesh with shape keys bakes its basis (unkeyed) curvature at any weight, unlike Blender, which reads the deformed shape; modifier stacks bake their output. The same holds for `materialChannel` inputs a `curvature` node drives.
  - `{"type":"idMask","by":"materialSlot"}`: `by` is `materialSlot` (default: one colour per slot the faces draw with, which needs a Mesh3D source or `target`/`multires`) or `region` (one colour per face region: a Mesh Data region, a Text3D's front or side, a model's primitive material).
  - `{"type":"height","range":null}`: `range` (target local pixels) is the distance stored at 0 and 1; omitted or null fits the largest distance baked.
  - `{"type":"materialChannel","input":"baseColor"}`: the value of material input `input` (its name as in `setFxScene3DMaterialInput`) of the material the surface draws each face with: with `target`/`multires` the mesh's own slot materials, with `item` the source item's. `baseColor`, `roughness`, `metallic`, `emissiveColor` and `occlusion` are evaluated whatever drives them (a constant, a texture through any UV set or mapping, or the graph); any other input only when the material graph drives it. `emissiveColor` bakes the emission (colour times `emissiveStrength`). Refused: inputs that read no texture (`ior`, `dispersion`, `alphaCutoff`, ...), `anisotropy` (its texture holds a direction) and `emissiveStrength` (bake `emissiveColor`).
  - `{"type":"vertexColor"}`: the surface's linear vertex colours (alpha dropped).
- `replaceExisting` (default false): see below.

## Result

Every map is an 8-bit PNG with no colour profile; colour maps are stored sRGB-encoded and read back as colour:

| Map | Image | Neutral value | Becomes |
| --- | --- | --- | --- |
| `ambientOcclusion` | grey: 1 sees the whole sky, 0 is enclosed | 1 | the `occlusion` input (red channel, data) |
| `curvature` | grey: 0.5 flat, toward 1 convex, toward 0 concave | 0.5 | nothing (packaged only) |
| `idMask` | RGB: one colour per slot or region | black | nothing (packaged only) |
| `height` | grey: `0.5 + d / (2 range)` | 0.5 | the `height` input (red channel, data), `heightDistance`, `heightMidlevel` 0.5 and `heightStrength` 1 |
| `materialChannel` | colour inputs: sRGB RGB (`interpretation` `color`); scalars: grey (linear, the input's native channel; `coverage`: grey and alpha); `subsurfaceRadius`: linear RGB; normals: a tangent-space normal map | a fixed value per input, such as white for `baseColor`, `occlusion` and `coverage`, 0.5 for `roughness`, and black for `metallic` and `emissiveColor`; flat for normals | that input, through UV0, with texture factor `factor`; `emissiveColor` also sets `emissiveStrength` to 1 |
| `vertexColor` | sRGB RGB | white | the `baseColor` input with the material's constant base colour as the factor, only when the mesh draws no vertex colours of its own (see below) |

The neutral value fills texels outside the islands and covered texels whose rays missed.

The apply sets those inputs on each material the mesh's drawn faces use, read through UV0. `heightDistance` is set to the world distance between the image's 0 and 1 (`2 × range`, times the mesh's scale in the scene, in metres by the scene's `pixelsPerMeter`), so the bump or parallax reproduces the baked distances. Bake again after changing the scene's `pixelsPerMeter` or the mesh's scale.

Curvature and ID maps are packaged but no input reads them: read them in the material graph (`editFxScene3DMaterialGraph`) with an `image` operation on the asset through UV0, `interpretation` `data`:

- curvature `v`: convex wear is `clamp(2 v − 1, 0, 1)` and concave dirt (cavity) `clamp(1 − 2 v, 0, 1)` (`multiply` by 2 or −2, `add` −1 or 1, then `clamp`); these are the `curvature` operation's two channels. The [edge wear recipe](#recipe-edge-wear-from-a-baked-curvature-map) wires it.
- ID mask: the report's `legend` lists each colour with its `slotId` or `region`; `step` operations on the channels isolate one colour.

`project prune` removes a packaged image nothing names, so connect curvature and ID maps before pruning.

### Material channels

A channel is the input's own value, averaged in linear over a texel's samples: before the vertex-colour tint, decals and the renderer's clamps. Inputs limited to 0–1 (base colour, roughness, metallic, occlusion, ...) are clamped there. Others (emission, `specularColor`, IORs, ...) are stored divided by the largest value baked when it exceeds 1, and that value becomes the texture `factor` (the report's `factor`), so an HDR emission keeps its strength.

A channel is baked only when every material the surface draws with can be evaluated everywhere; otherwise it is skipped, listed in the report's `skippedMaps` with the reason (and the first texel that failed), and the other maps are still baked. Reasons: the input is not driven by the graph (and is not one of the five evaluated natively), a texture reads a Layer as its source or an HDR image, a texture does not load, a value is not finite (where the renderer would fail too).

An item source needs addressable mesh material slots for `materialChannel`. A Mesh3D can be hidden. Model3D item sources can still be used for geometric maps, but their materials do not supply channel values here.

View-dependent graph operations are evaluated as seen along the surface normal: `facing` is 1, and parallax shifts nothing. A `curvature` node reads the drawn surface's curvature.

### Vertex colours

The renderer multiplies a mesh's vertex colours into its base colour. So a vertex-colour map becomes the base colour only when the mesh (the target) draws none of its own, as when baking a vertex-painted source onto a plain low-poly mesh; the texture factor is each material's constant base colour (refused for a material whose base colour is a texture or graph, `[mesh_bake_vertex_colors_base_not_constant]`). If `baseColor` is successfully baked in the same request, the vertex colours are multiplied into it instead (`multipliesVertexColors` in its report), and the vertex-colour map is packaged only.

When the mesh draws vertex colours of its own (baking from `target` or `multires`), the map is packaged but not assigned, with a warning `[mesh_bake_vertex_colors_tint]`: assigned, the colours would tint twice. To move them into the texture, clear the colours (`editFxScene3DMesh` with `clearCornerColors`), then set the materials' `baseColor` input to the image (`interpretation` `color`).

### What the height input does

Height changes shading only, never geometry or shadows, in both renderers:

- **raster** (playback and raster exports): a bump. The height's slope across each pixel's footprint tilts the normal (`heightStrength × heightDistance` scales it). Parallax (`height.mode` `pom`) renders as a bump.
- **path tracer**: the same bump, and with `height.mode` `pom`, parallax occlusion mapping (`height.steps` steps; `heightMidlevel` is the surface level), which shifts where the material's other textures are read.

The map has 256 levels across `2 × range`: detail much smaller than the range shows as contour steps under raking light. Bake fine detail into a normal map and use height for larger forms.

A height map and a normal map from the same source both carry the detail: the bump tilts the normal map's normals again. Bake one of them, or set `heightStrength` to 0 to keep the height for parallax only.

### Refusals

Applying is refused, with the reason and a code at the end of the message, when:

- a slot's material is a scene material another item (or a material variant) also uses, and a map sets an input: copy it with `makeFxScene3DMaterialUnique` first `[mesh_bake_shared_material]`;
- an input a map sets (`occlusion`, `height`, `heightDistance`, `heightMidlevel`, `heightStrength`, a material channel's input, `emissiveStrength` with `emissiveColor`, `baseColor` for assigned vertex colours) is connected to the material graph, unless `replaceExisting` is true `[mesh_bake_input_connected]`. Baking a procedural material's own channels replaces its graph-driven inputs, so it needs `replaceExisting`;
- a slot draws a model's native material rather than an authored one `[mesh_bake_slot_not_authored]`;
- the document changed after `prepare`: prepare again.

Maps that set no input (curvature, ID and unassigned vertex colours only) need no slot and change no material.

Preparing is refused as for the normal bake (`[mesh_bake_levels_differ]`, `[mesh_bake_target_without_uvs]`, `[mesh_bake_no_multires]`, `[mesh_bake_source_is_target]`, `[mesh_bake_source_empty]`), and for an ID mask by material slot whose source is not a Mesh3D `[mesh_bake_id_slots_need_mesh]`.

A re-bake replaces the images the inputs it sets read before; an image nothing else names leaves the package in the same apply, listed in `removedAssets`.

## Report

`project prepare` prints a `report`: `coveredTexels` (texels inside the UV islands), `bakedTexels`, `missedTexels` (covered texels no ray hit; they hold the neutral value), `missedRays` (texel samples whose ray found no source, also in texels other rays baked), `marginTexels`, `overlappingTexels`, `flippedUvTriangles` (triangles whose texture reads mirrored from outside: the triangles of the faces the UV report counts as `flippedFaces`, 0 on an upright layout), `degenerateUvTriangles`, `maxDeviation` and `meanDeviation`, `sourceTriangles` (0 with `target`), `targetTriangles`, `maps`, `skippedMaps` (maps not baked, each with its `reason`), `slots`, `replacedAssets`, `threads`, `bakeSeconds`, `encodeSeconds` and `warnings`.

Each `maps` entry has its `type` and `assetId`, and:

- `ambientOcclusion`: `meanVisibility`, the mean over baked texels;
- `idMask`: `legend`, each colour (`[r, g, b]`) with its `slotId` or `region`;
- `height`: `range` (local pixels), `clippedTexels` (beyond an explicit `range`, clamped) and `heightDistance` (metres, as applied);
- `materialChannel`: `input`, `factor`, `clippedTexels` (outside what the input holds, clamped) and `multipliesVertexColors`;
- `vertexColor`: `assigned` and `multipliedIntoBaseColor`.

Warnings end with a code: `[mesh_bake_rays_missed]` (raise `extrusion`), `[mesh_bake_uv_overlap]`, `[mesh_bake_nonuniform_scale]`, `[mesh_bake_material_variants]`, `[mesh_bake_height_clipped]`, `[mesh_bake_channel_clipped]`, `[mesh_bake_channel_not_evaluated]`, `[mesh_bake_vertex_colors_tint]`, `[mesh_bake_image_exceeds_webgpu_limit]` and `[mesh_bake_transferred_faces]`.

A Boolean with `materialMode` `transfer` on the target: its cut walls draw the cutter's materials, so the maps cover only the mesh's own faces and go into the mesh's own materials (`[mesh_bake_transferred_faces]`). The walls write no texel but still occlude the AO and shape a bake from the target itself. To bake the cut walls too, apply the Boolean first (`applyFxScene3DMeshModifiers`): the walls become the mesh's own faces, in regions bound to copies of the cutter's materials, so after `autoUnwrapUvs` the bake covers them and writes into those copies.

## Recipe: contact shadows for a retopologized asset

1. Retopologize the sculpt (item 20) into a low-poly copy (item 30) with UVs (see [retopology](scene3d-retopology.md)), and give item 30 its own inline material.
2. Bake `ambientOcclusion` (and a [normal map](scene3d-normal-bake.md)) onto item 30 from `{"type":"item","itemId":20}`, with an `extrusion` a little above the largest gap between them. Check `missedTexels`; raise `extrusion` if rays missed.
3. Hide item 20. In raster renders the occlusion map darkens the environment light in the creases the low-poly mesh no longer models. The path tracer ignores occlusion maps: it traces the occlusion itself.

## Recipe: a procedural material as textures

1. Give the mesh (item 30) UVs and a material of its own (`makeFxScene3DMaterialUnique` if it is shared).
2. Prepare from `{"type":"target"}` with `replaceExisting` true and one `materialChannel` per input the graph drives (for example `baseColor`, `roughness`, `metallic`, `normal`), at the resolution the asset needs. Check `skippedMaps` and the warnings.
3. Apply: each baked input now reads its image through UV0. Apply removes graph nodes that only fed replaced inputs and lists their IDs under `changes.removedMaterialGraphNodes`. Nodes still needed by a remaining binding, another retained node, or animation stay; unrelated disconnected nodes and library entries are not swept. The textures render alike in raster and the path tracer, and travel with the asset.

## Recipe: edge wear from a baked curvature map

The material graph `curvature` node reads the curvature of the mesh it draws on. On a light mesh that curvature spreads across whole faces, and the strips a `bevel` modifier adds read none, so wear from the live node needs a mesh subdivided only to feed it, which costs triangles and UV quality. Instead, bake the curvature once from a rounded or dense source, as Blender artists bake from a high-poly mesh, and drive the wear from that texture.

Here item 30 is the light mesh: a box of 6 quads with UVs (`autoUnwrapUvs`) and its own material 151 (its slot's `binding.id`). Item 20 is the hidden source: the same box with a `bevel` modifier (`width` 12, `segments` 4). A sculpt or another dense high-poly mesh works the same way.

1. Bake the curvature from item 20. Bake a [normal map](scene3d-normal-bake.md) from it too (same `rays`), so the light mesh's edges also shade rounded:

   ```json
   {"type":"prepareScene3dMeshMapBake","compositionId":"main","layerId":1,"itemId":30,
    "timeMs":0,"source":{"type":"item","itemId":20},
    "rays":{"extrusion":8,"maxRayDistance":0,"cage":"extruded"},
    "image":{"width":1024,"height":1024,"supersampling":2,"margin":16},
    "maps":[{"type":"curvature","assetId":"crate-curvature","radius":10,"contrast":3}],
    "replaceExisting":false}
   ```

   A `radius` near the bevel's width spreads the band a little past the rounded edge, and `contrast` 3 brings the edges close to 1.

2. Wire the wear. Break it up with a `noiseTexture` read at the object `position`: it is continuous across UV seams and does not repeat, so no noise needs baking. With `v` the curvature texel and `n` the noise, the mask is `smoothStep(0.63, 0.68, 0.75 v + 0.25 n)`. On flat faces (`v` 0.5) the sum is at most 0.625 whatever the noise, so they stay unworn, and the noise moves the edge of the worn band. The mask mixes paint to bare metal in the base colour and roughness, and is the metallic value itself:

   ```json
   [{"type":"editFxScene3DMaterialGraph","compositionId":"main","layerId":1,"itemId":151,"operations":[
     {"type":"setTexture","texture":{"id":2100,"texture":{"source":{"type":"image","assetId":"crate-curvature"}}}},
     {"type":"setNode","node":{"id":2001,"operation":{"type":"uv","set":0}}},
     {"type":"setNode","node":{"id":2002,"operation":{"type":"image","texture":2100,"uv":2001,"interpretation":{"type":"data"},"selection":{"type":"channel","channel":0}}}},
     {"type":"setNode","node":{"id":2040,"operation":{"type":"position","space":"object"}}},
     {"type":"setNode","node":{"id":2041,"operation":{"type":"constant","value":{"type":"scalar","value":0.05}}}},
     {"type":"setNode","node":{"id":2042,"operation":{"type":"noiseTexture","vector":2040,"scale":2041}}},
     {"type":"setNode","node":{"id":2043,"operation":{"type":"constant","value":{"type":"scalar","value":0.75}}}},
     {"type":"setNode","node":{"id":2044,"operation":{"type":"constant","value":{"type":"scalar","value":0.25}}}},
     {"type":"setNode","node":{"id":2045,"operation":{"type":"binary","operation":"multiply","a":2002,"b":2043}}},
     {"type":"setNode","node":{"id":2046,"operation":{"type":"binary","operation":"multiply","a":2042,"b":2044}}},
     {"type":"setNode","node":{"id":2047,"operation":{"type":"binary","operation":"add","a":2045,"b":2046}}},
     {"type":"setNode","node":{"id":2048,"operation":{"type":"constant","value":{"type":"scalar","value":0.63}}}},
     {"type":"setNode","node":{"id":2049,"operation":{"type":"constant","value":{"type":"scalar","value":0.68}}}},
     {"type":"setNode","node":{"id":2024,"operation":{"type":"smoothStep","edge0":2048,"edge1":2049,"value":2047}}},
     {"type":"setNode","node":{"id":2030,"operation":{"type":"constant","value":{"type":"color","value":[0.05,0.2,0.12]}}}},
     {"type":"setNode","node":{"id":2031,"operation":{"type":"constant","value":{"type":"color","value":[0.62,0.6,0.58]}}}},
     {"type":"setNode","node":{"id":2032,"operation":{"type":"mix","a":2030,"b":2031,"mask":2024}}},
     {"type":"setNode","node":{"id":2033,"operation":{"type":"constant","value":{"type":"scalar","value":0.55}}}},
     {"type":"setNode","node":{"id":2034,"operation":{"type":"constant","value":{"type":"scalar","value":0.3}}}},
     {"type":"setNode","node":{"id":2035,"operation":{"type":"mix","a":2033,"b":2034,"mask":2024}}},
     {"type":"setInput","input":"baseColor","source":{"type":"connection","node":2032}},
     {"type":"setInput","input":"metallic","source":{"type":"connection","node":2024}},
     {"type":"setInput","input":"roughness","source":{"type":"connection","node":2035}}]}]
   ```

   Object positions are mesh-local pixels: noise `scale` 0.05 gives features about 20 px across. Without the noise, drop nodes 2040, 2041, 2042, 2044, 2046 and 2047, set the `smoothStep`'s `value` to 2045, and lower its edges (for example 0.4 to 0.45) for an even band along every edge. In general keep the lower edge above `0.75 · 0.5 + 0.25` (0.625 here) so that flat faces stay unworn; lower both edges (or bake a larger `radius`) for wider wear, and raise the noise weight for more chipping. A `colorRamp` on the sum instead of the `smoothStep` gives a Color: take its `channel` 0 for the metallic mask.

3. Give every copy its own wear (optional). A texture at an object `position` lies the same way on every copy, so the copies of an array or duplicates share one wear pattern. Offset the texture's coordinates by `objectRandom` (a Scalar fixed per object and per array copy), as Blender artists add Object Info Random to the texture vector: multiply it by a distance much larger than the noise's features, `splat` it to a Vector3 and add it to the position. Insert these nodes and point the `noiseTexture` at node 2053:

   ```json
   [{"type":"editFxScene3DMaterialGraph","compositionId":"main","layerId":1,"itemId":151,"operations":[
     {"type":"setNode","node":{"id":2050,"operation":{"type":"objectRandom"}}},
     {"type":"setNode","node":{"id":2051,"operation":{"type":"constant","value":{"type":"scalar","value":1000}}}},
     {"type":"setNode","node":{"id":2052,"operation":{"type":"binary","operation":"multiply","a":2050,"b":2051}}},
     {"type":"setNode","node":{"id":2054,"operation":{"type":"splat","value":2052,"target":"vector3"}}},
     {"type":"setNode","node":{"id":2053,"operation":{"type":"binary","operation":"add","a":2040,"b":2054}}},
     {"type":"setNode","node":{"id":2042,"operation":{"type":"noiseTexture","vector":2053,"scale":2041}}}]}]
   ```

   The offset reaches 1000 px, about 50 noise cells. Any texture works the same way (`voronoiTexture`, `waveTexture`), and so does a UV-driven one with a Vector2 offset (`splat` to `vector2`).

4. Check the maps and the mask on the surface, then the lit result:
   - `--clay scene3d:main:1/30 --surface texture:crate-curvature`: a light line along every rounded edge, mid gray on the faces;
   - `--surface input:metallic`: the wear mask;
   - an ordinary preview with the final renderer. Bare metal reflects its surroundings; see [light reflective materials](scene3d-basics.md#light-reflective-materials).

## Check the UVs and the maps

Look at the layout and every map instead of reading only the report, and use the clay surface views rather than building unlit diagnostic materials. Here item 30 is the target and `rock-ao-1` a baked image:

1. Before baking, draw the target's UVs (no `--time`): `tsrct preview --project scene.tsrct --output .tesseract-work/uv.png --uv-layout scene3d:main:1/30`. Faces should be blue, with no magenta stripes (shared texels, `overlappingTexels` in the report), and islands of about the same texel size (`--uv-stretch area`). See [check a mesh's UV layout](scene3d-basics.md#check-a-meshs-uv-layout).
2. Show each map as stored, on the surface, whether or not an input reads it (curvature and ID maps included): `tsrct preview --project scene.tsrct --time 0 --output .tesseract-work/ao-map.png --clay scene3d:main:1/30 --surface texture:rock-ao-1`. Look for seams, smears and black gutters at island borders, and for neutral patches where rays missed.
3. Compare with what was baked:
   - ambient occlusion: `--surface ao` on the source item (traced from that item alone) against `texture:rock-ao-1` on the target;
   - a material channel: `--surface input:<name>` (for example `input:baseColor` or `input:roughness`) before applying, then the same view after applying, from the same views. Before applying the input is the procedural value; after applying it is the texture;
   - a normal map: `--surface normals`, as in the [normal bake](scene3d-normal-bake.md#check-the-uvs-and-the-map).
4. After applying, `--surface input:occlusion` or the channel's input (`input:baseColor`, `input:metallic`, ...) shows what the renderer reads from each image, factor included. A height map has no input view: check it with `texture:<assetId>`. Add `--wireframe` to see seams.

Clay views use the composition time (`--time`, in seconds; match the request's `timeMs`). They draw the item named in `--clay` even when it is hidden, so view a hidden source (`--surface ao` in step 3) by naming it; do not show it again for the views.

## Differences from Blender

- Ambient occlusion follows Cycles' AO bake (cosine-weighted, the hit's shading normal), but only the source surface occludes, not the rest of the scene, and there is no Only Local option to set.
- Blender has no curvature bake; this one is the material graph's `curvature` node (smoothed mean curvature), not Cycles' Pointiness.
- Blender's height bake (Displacement) stores raw distances in a float image; this one stores 8 bits around 0.5 and sets `heightDistance` to match.
- Bakes run on the CPU. The same request gives the same bytes at every thread count.
- Material channels bake one input each (Blender's Diffuse bake with Color only, Roughness, Emit, Normal of a graph); there is no Combined or lighting bake. Vertex colours are always multiplied into the base colour here (Blender reads them only where the shader graph does), hence the assignment rule above.
- Not supported: a cage object, thickness maps, lit (Combined) bakes, HDR (float) images and Layer textures in material channels.
