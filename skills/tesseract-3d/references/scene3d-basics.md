# Scene3D basics

Scene3D is an editable 3D scene rendered as one ordinary layer in Tesseract's
composition. Its children are 3D items, not ordinary 2D layers. Cameras select the
view; lights and materials describe illumination and surfaces. Keep 2D titles,
footage and effects outside the scene when that makes the composition clearer.
These capabilities require a Tesseract CLI built with 3D support.

## Coordinates, clocks and identities

X points right, Y down and Z into the screen. Positions and sizes are pixels,
rotations are degrees and scale is a percentage. Imported models keep their own
up axis: a Blender or glTF model already stands upright, so do not add a
corrective 90° or 180° rotation. Material color inputs (`baseColor`,
`emissiveColor`, …) are scene-linear BT.709 RGB: convert a hex or sRGB picker
value with the sRGB transfer function first (#C0392B is about
[0.527, 0.041, 0.024]). Light, fog, world and 2D colors are extended sRGB.
Every Scene3D has one required `pixelsPerMeter`, the scene's only physical
calibration: imported GLB metres, physical-lens apertures, cloth, fog distances
(metres), volume density (per metre) and material lengths (metres) all use it.
It does not rescale authored pixel geometry. With `pixelsPerMeter` 100, one
Blender unit (one metre) is 100 pixels: a 1.8 m figure is 180 pixels tall.
Lights are physical: point, spot
and area lights author emitted `power` in watts; parallel lights author
`irradiance` in W/m². Exposure is in stops: the scene's owned `view` (with its
own item `id`) plus the active camera's `exposure`. An added light that
omits `castsShadows` casts no shadow; set it to `true` where shadows matter.
Meshes, models and text cast and receive shadows unless set to `false`.
Look up each property's range in the installed `project schema`; not every
numeric field animates.

The document duration is seconds. Layer windows and keyframe `layerTime` use
milliseconds. Scene3D has windowed playback; its content clock follows the
mapping and input offset, including ancestor group playback. Use content-clock
key times, not a guessed project-time offset. Preview timestamps are project time.

The owning `layerId` is an ordinary composition-layer identity. Child `itemId`,
material, environment and nested-control IDs are composition-wide item identities.
Choose unused integer IDs after inspection and preserve them during revisions.
A create or add that names an ID already in use fails, and the apply changes
nothing.

Scene contents are flat `scene: {items, data, materials}` tables. Objects carry a
required nullable `parentId`; Mesh/Text/Model/Curve objects reference a `dataId`.
Geometry and model assets belong to Data, while stable material slots belong to
objects. Publish dependent Data and objects atomically with `addFxScene3DFragment`.
References may name Data, parents or targets defined later in the same fragment;
validation checks the complete candidate, not intermediate prefixes. `toIndex`
positions the first object among its existing siblings; later objects append
under their own parents in fragment order. Invalid fragments publish nothing.

`styleProperty` addresses use the owning Scene3D `layerId`, the particular control's
`itemId`, and an exact `propertyName`. Geometry controls (the
[`GEOMETRY_CONTROLS3D`](scene3d-properties.md#geometry_controls3d) table, such as a box's `size` or a sphere's `radius`) belong to the mesh's Data, so
their `itemId` is the Data `id`, not the Mesh3D object's; pose and transform
controls use the object's `id`.

Text Data `bevelSize` rounds glyph edges inward by default, as Cinema 4D does:
the silhouette keeps the outline, the front and back caps shrink, and strokes
thinner than twice the size rise to a ridge. `bevelSegments` sets the profile's
smoothness (1 is a flat chamfer). Set `"bevelOutside": true` to keep the caps
and grow the walls outward instead; if any glyph's walls would touch, the whole
text is clamped to the largest size that clears them. The size is limited to
half `depth`.

## Axes in textures and deformers

Y points down, so "up" is negative Y in every record below. A wrong sign or end
does not reject an edit; it renders a mirrored, clamped or inverted result.

| Record | Convention |
| --- | --- |
| Texture image | V 0 is the image's top row. Outside 0–1, `clampToEdge` repeats the edge row or column, so a whole surface can take one color. |
| Mapping `coordinates` | `object`: mesh-local pixels. `world`: composition pixels. `generated`: rest position over the rest bounds, 0 at the minimum and 1 at the maximum of each axis (0 is the top on Y). |
| Mapping `transform` | Its inverse maps the coordinates before projection: subtract `position`, then divide by `scale` / 100. A negative scale mirrors that axis. |
| `planar` projection | U = x, V = −y. |
| `cylindrical` projection | U = atan2(x, z) / 2π + 0.5, V = −y, around the mapping origin. |
| `spherical` projection | U as cylindrical; V = acos(−y / r) / π, 0 at the top (−Y) and 1 at the bottom. |
| `box` projection | Uses the face's dominant normal axis; `side` is +1 when the normal points along +axis, otherwise −1. X faces: U = −side·z, V = −y. Y faces: U = x, V = side·z. Z faces: U = side·x, V = −y. `triplanar` blends the three by normal, raised to `sharpness`. |
| Bend `lower`, `upper`, `pivot` | Fractions of the incoming extent along the spine axis, from its minimum. On a Y spine, 0 is the top and 1 the bottom: `pivot` 1 keeps the base fixed. |
| Bend `angle`, `direction` | A positive angle with `direction` 0 curves toward the next axis in X→Y→Z→X order; `direction` 90 curves toward the remaining axis. On a Y spine: 0 → +Z, 90 → +X. |
| Lattice `point_<i>_<j>_<k>` | Index 0 on each axis is the minimum of the incoming bounds. On Y, `j` 0 is the top row. |
| Extrude `profile` | Local XY pixels with Y down; the profile is extruded symmetrically along Z. |

With `generated` coordinates, a planar V runs from 0 to −1 and clamps to the
image's top row. Mirror Y to map the image top to the rest top, for example
to put horizontal bands on every side of a box that stay attached as the mesh
deforms: give the texture
`"mapping":{"coordinates":"generated","projection":{"type":"planar"},"transform":{"position":[0,0,0],"scale":[100,-100,100]}}`.

Cylindrical and spherical projections wrap around the mapping origin. With
`generated` coordinates that origin is the bounds' minimum corner, so center
it. For cylindrical, center X and Z only and keep the Y mirror of the planar
example: `"transform":{"position":[0.5,0,0.5],"scale":[100,-100,100]}`. For
spherical, whose V is 0 at the top already, center all three axes:
`"transform":{"position":[0.5,0.5,0.5],"scale":[100,100,100]}`.

## Create a scene and animate a mesh

Start a new document and save the following batch as `scene.json`. It assumes
composition `main` and an otherwise empty document with at least three seconds.
The camera looks along +Z at the box; its orthographic view is 640 pixels wide (`scale` is the span along the camera's sensor-fit axis,
which defaults to horizontal here). Every camera requires a tagged `lens`:
Angle owns its projection and artistic aperture controls; Physical owns focal
length, sensor dimensions and f-number. Animate controls on the camera's item ID.
The layer renders through its active camera, which `setFxScene3DActiveCamera`
selects. Without one (`activeCamera` is `null`), it frames the canvas and ignores
its authored cameras, so camera edits change nothing. Replacing or clearing an
existing selection drops a camera selection, so that action needs
`pruneStructure: true`; selecting the first camera does not.
Replacing the lens retains compatible channels; incompatible animation losses
require explicit `pruneAnimation` consent, otherwise the edit rejects atomically.

Destructive Scene3D edits take two independent consent flags.
`pruneAnimation: true` authorizes only lost animation (tracks, keys,
dependencies, property-source outputs, animation layers and masks, model
pose-stack entries, and the unrebased keys of an animated binding the action
retargets). `pruneStructure: true` authorizes only lost structure: items,
camera selections, and references or bindings that other items hold, such as
a camera's focus or a light's group. Retargeting a static binding the action
addresses needs no flag. Neither implies the other; an edit that
loses both needs both. What the action itself asks for (the item it removes and
what that item owns, or what a replacement record drops of its own) needs no
flag.

```json
[
  {"type":"createFxScene3DLayer","compositionId":"main","layerId":1,"name":"Product scene","pixelsPerMeter":100,"view":{"id":9,"exposure":0},"activeRange":{"start":0,"duration":3000},"transform":{"anchorPoint":[0,0],"position":[0,0],"scale":[100,100],"rotation":0,"opacity":100},"world":{"id":2},"renderSettings":{"id":97,"filmGate":null,"overscan":null,"lightGroups":[],"lightCollections":[],"lightLinks":[],"outputs":[],"previewOutput":null}},
  {"type":"addFxScene3DLayer","compositionId":"main","layerId":1,"item":{"type":"Camera3D","id":3,"parentId":null,"name":"Front camera","transform":{"position":[540,960,-1200],"relationships":{"constraints":[{"type":"aim","id":80,"target":{"id":800,"target":{"type":"world"},"offset":[540,960,0],"offsetSpace":"local"},"upSpace":"local","forwardAxis":"positiveZ"}]}},"lens":{"type":"angle","projection":{"type":"orthographic","scale":640}}}},
  {"type":"setFxScene3DActiveCamera","compositionId":"main","layerId":1,"cameraItemId":3},
  {"type":"addFxScene3DLayer","compositionId":"main","layerId":1,"item":{"type":"Light3D","id":4,"parentId":null,"name":"Key light","emitter":{"type":"parallel","irradiance":3}}},
  {"type":"addFxScene3DFragment","compositionId":"main","layerId":1,"data":[{"type":"mesh","id":100,"name":"Box geometry","geometry":{"type":"box","size":[180,180,180]},"regions":[{"key":"primary","name":"Primary"},{"key":"side","name":"Side"}]}],"items":[{"type":"Mesh3D","id":5,"parentId":null,"name":"Box","dataId":100,"packing":"whole","transform":{"position":[540,960,0]},"materialSlots":[{"id":101,"name":"Blue","binding":{"id":6,"inputs":{"baseColor":{"type":"constant","value":[0.010022825574869039,0.21404114048223255,0.7874122893956174]},"roughness":{"type":"constant","value":0.4}}}}],"regionSlots":[{"region":"primary","slotId":101},{"region":"side","slotId":101}]}]},
  {"type":"setFxPropertyValue","compositionId":"main","target":{"type":"styleProperty","layerId":1,"itemId":5,"propertyName":"rotationX"},"value":{"type":"float","value":-20}},
  {"type":"setFxAnimator","compositionId":"main","target":{"type":"styleProperty","layerId":1,"itemId":5,"propertyName":"rotationY"},"animator":{"type":"keyframes","enabled":true,"keyframes":[{"id":"box-start","layerTime":0,"value":{"type":"float","value":-25},"easing":{"type":"linear"}},{"id":"box-end","layerTime":2500,"value":{"type":"float","value":65},"easing":{"type":"linear"}}]},"dependencies":[],"layerRefBindings":[]}
]
```

```sh
mkdir -p .tesseract-work
tsrct project create --project scene.tsrct
tsrct project apply --project scene.tsrct --actions scene.json
tsrct project inspect --project scene.tsrct --pretty > .tesseract-work/project.json
tsrct preview --project scene.tsrct --time 1 --output scene.png
tsrct filmstrip --project scene.tsrct --timestamps-ms 0,1000,2500 --output scene-filmstrip.png
```

`setFxScene3DAim` accepts `aim.upSpace: "world" | "local"` to choose the
space of its `up` vector on creation or update. Omitting `upSpace` preserves an
existing Aim's space; a new Aim defaults to world space. Supply it explicitly
when the same payload must have the same up-vector interpretation on any Aim.

## Animate with scripts

Use keyframes for poses you place: they are the editable default, and a user
retimes them by moving keys. Use a `jsScript` animator only for continuous
secondary motion that a formula describes better than keys: a settle or
overshoot after an arrival, sway, bobbing, or the wobble of a soft object.
A script works on the same `styleProperty` targets as keyframes. The body
reads `input.time.seconds` (the content clock) and returns a number for a
scalar target, or an array of three numbers for a vector target such as
`position`, `scale` or a lattice `point_<i>_<j>_<k>`.

Scripts have costs. Each script runs every frame, and many scripts
slow playback in the editor and the players. A user changes a script as code,
not by moving keys. Keep scripts few and short.

The script must be a pure function of time: compute each frame from
`input.time`, and do not keep state between frames. A damped spring that
settles at 1 is `1 - exp(-decay * t) * cos(2π * frequency * t)`, with `t`
from the moment of the event. This pops the box above in at 0.3 s with an
overshoot, and lets it settle:

```json
[
  {"type":"setFxAnimator","compositionId":"main","target":{"type":"styleProperty","layerId":1,"itemId":5,"propertyName":"scale"},"animator":{"type":"jsScript","layerTimeJsCode":"const t = input.time.seconds - 0.3; const s = t < 0 ? 0 : 1 - Math.exp(-6 * t) * Math.cos(2 * Math.PI * 2 * t); return [100 * s, 100 * s, 100 * s];"},"dependencies":[],"layerRefBindings":[]}
]
```

Raise `decay` for a stiffer settle and `frequency` for a faster one. An
object scales about its origin: to keep a base on its support, scale a parent
`Group3D` whose origin is at the contact point. Check the result with a
filmstrip of consecutive frames after the event; the frames must differ and
settle.

## Model constraints and node selectors

Model constraints are authored with `addFxScene3DModelConstraint`, using the
owning Scene3D `layerId` and Model3D object's `itemId`. Each constraint needs its
own unused `id`; target bindings also need distinct IDs. `lookAt` selects `node`
and an `aimAxis`, while `twoBoneIk` selects `tip` and optionally `mid` and `root`.
Both take a `target` binding (for example a world target with an `offset` and
`offsetSpace: "world"`). IK optionally takes a `pole` binding and
`keepTipRotation`; `influence` blends the result from 0 to 1.
A static model gets joints first with a `prepareScene3dModelRig` request to `tsrct project prepare`;
the [character recipe](scene3d-recipes.md#8-rig-a-static-character-and-place-its-hand-with-ik)
rigs a body and keys an arm's IK onto its own chest joint, named by its key in
the preparation output's `importManifest`.
A character modeled as an editable Mesh3D is rigged with an `Armature3D` instead;
see [Mesh3D rigging](scene3d-rigging.md).

These numeric selectors are **zero-based glTF node indices in the model asset**,
not the IDs in the object's `nodes` overrides, nor positions in a skin's `joints`
array. Use the import report's `model.nodes[].index` alongside its node names and
parents. A non-skin node is not invalid: ordinary node hierarchies work too.
IK requires `mid` to be a proper ancestor of `tip`, and `root` a proper ancestor
of `mid`; an omitted selector uses the next node's immediate parent. For the
in-repo limb rig, mesh node 0 has no chain, whereas shoulder 1 → elbow 2 → wrist 3
supports `tip: 3, mid: 2, root: 1`. An override with `id: 7000` for wrist 3 does
not make `tip: 7000` valid.

Run `tsrct project check --project scene.tsrct` after authoring constraints.
It resolves packaged GLBs and reports invalid selectors with the constraint ID,
field, JSON pointer, and valid node range or ancestry requirement. It does not
require a skin joint and does not reinterpret selectors as override IDs. Check
is read-only; it diagnoses invalid addresses even in an already-saved project.

## Rules the validator enforces

Every batch is atomic: a rejected batch changes nothing, and `project apply`
exits non-zero. Chain the following render with `&&` (or check the exit
status) so that a rejection is not followed by a preview of the unchanged
document. Most rejections in practice come from these rules:

- Enum values are exact and case-sensitive. A rotation is tagged:
  `{"type":"euler","order":"XYZ","orientation":[0,0,0],"rotationX":-20,"rotationY":30,"rotationZ":0}`
  (`orientation` is a static base, the three channels animate) or
  `{"type":"quaternion","value":[x,y,z,w]}` with a unit quaternion. Its length
  must be within 2e-6 of 1, so float32 values (for example from a glTF file) and
  values with at least six decimal places are accepted. The document stores
  such a value as its unit form, which is the same rotation. Normalize values
  with fewer decimal places in double precision first. A rejection reports the
  measured length.
- Mesh, Text and Model objects take `{position, rotation, scale, anchorPoint}`;
  cameras and lights take only `{position, rotation}` and optional
  `relationships`.
- `setFxPropertyValue` and `setFxAnimator` have no top-level `layerId`; the
  layer, item and property belong inside `target`.
- Mesh Data `regions` start with `{"key":"primary","name":"Primary"}` then
  `{"key":"side","name":"Side"}` (every region needs a `name`); custom regions
  follow. Text Data regions are exactly `front`, `back`, `side`. The object's
  `regionSlots` map every declared region exactly once; `"packing":"whole"`
  needs every region bound to the same slot, otherwise use `"regions"`.
  Packing covers only the mesh's own regions: a Boolean with
  `"materialMode":"transfer"` draws its operand's materials with either.
  `applyFxScene3DMeshModifiers` turns those transferred slots into regions of
  the mesh (`boolean_<modifier id>_<operand region>`) bound to new slots with
  the operand's materials (inline ones copied), and switches `whole` packing
  to `regions` where it would otherwise bind two materials.
- Actions apply in order, so an object can reference only objects that an
  earlier action or the same fragment adds (an aim, follow or path target, a
  scatter target). Within one fragment, list a modifier's operand (a
  shrinkwrap, boolean or data-transfer target) before the mesh that uses it.
- Look up a definition instead of guessing its fields:
  `tsrct project schema setFxScene3DTiltShift JBFollowPath3D` prints both and
  accepts any `JB…` name that an error or another definition references.
  A union such as `JBMeshEditOperation3D` is not a definition: look up the
  action that holds it, which lists the members, or find a member by its
  `type` value with `tsrct project schema --find sculpt` (see
  [local operation](local-operation.md)).
- `editFxScene3DMaterialGraph` edits one material: its `itemId` is the
  material's ID (a slot's `binding.id`), not the mesh's. Graph nodes own
  composition-wide item identities like items, materials and controls, and
  node fields such as `a`, `b`, `value` and `mask` hold node IDs, never
  numbers: put a value in a `constant` node. A node ID already used
  anywhere in the composition is rejected (`item_id already exists`, or
  `Scene3D identity N is owned more than once`). Inspect the project and give
  graph nodes their own unused range, for example 2000 and up.
- Graph sockets have exact types, `scalar`, `color`, `vector2`, `vector3` and
  typed normals, and nothing converts implicitly. The error names the node
  whose operands disagree and each operand's node and type
  (`a is node 8 (color), b is node 7 (scalar)`):

  | Error | Cause | Fix |
  | --- | --- | --- |
  | `binary socket type mismatch` (also for `step`, `subtract`, `divide`, `power`), `smooth step ...`, `map range ...`, `mix socket type mismatch`, `clamp socket type mismatch` | operands of different types, such as a `colorRamp` (a Color) times a Scalar mask, `curvature` (a Vector2) used as a Scalar, or a Vector3 `position` plus a Scalar | Make both the same type: `{"type":"channel","value":N,"channel":0}` takes one component as a Scalar (`colorRamp` channel 0 for a grey ramp; `curvature` channel 0 is convex, 1 concave); `{"type":"splat","value":N,"target":"color"}` widens a Scalar to `color`, `vector2` or `vector3`. A `mix` mask is always a Scalar. |
  | `normal arithmetic` (`... requires an explicit normal operation`), `absolute value of a normal ...` | arithmetic on a typed normal | Combine normals with `normalCombine`; build one from a Vector3 with `normalFromVector`. |
  | `splat cannot implicitly construct a normal` | `splat` with a normal `target` | Splat to `vector3`, then `normalFromVector`. |
  | `splat value must be Scalar`, `color ramp value must be Scalar` | a Color or vector into `splat` or `colorRamp` | Take a `channel` first. |
  | `texture vector must be Vector2 or Vector3`, `texture controls must be Scalar` | a Color as a texture's coordinates, or a non-Scalar `scale` or `detail` | Use `uv`, `position` or `generatedCoordinates` as the vector and Scalar `constant` nodes as controls. |
  | `missing local input node` | a literal number in an operand or control field | Put the value in a `constant` node and reference its ID. |
  | `missing or incorrectly typed surface output` | a material input connected to a node of another type (a Vector3 into `baseColor`), or to a node that does not exist | Colour inputs (`baseColor`, `emissiveColor`, `specularColor`, ...) take a Color, the others a Scalar, and `normal` a typed normal; convert first. |
  | `surface input BaseColor does not support this texture interpretation or selection` | a `data` texture into a colour input | Use `interpretation` `color` for colour inputs; data maps go to scalar inputs. |

[Scene3D properties](scene3d-properties.md) lists every `propertyName` each kind
of scene item accepts, including the ones that exist only while a control such
as depth of field or fog is present. Names outside that list are rejected.
Search it rather than reading it whole; the section headings in the output show
the kind each hit belongs to:

```sh
grep -n -e '^## ' -e '`<propertyName>`' <skill-root>/references/scene3d-properties.md
```

A repeated name is a separate mode-specific row, possibly with another value
type or unit; if it repeats within one section (modifiers, geometry), read that
section before choosing. Texture, indexed and font-axis names
(`baseColorTextureOffset`, `curveVertex_3`, `opsz`) have no rows of their own:
they are a slot prefix plus a suffix row (`Offset`) or a pattern, all explained
in the file's last section.

`subsurfaceColor` replaces `baseColor` in the subsurface share rather than
tinting it (OpenPBR). Leave it unset to scatter with the base color. Change an
existing input with `setFxScene3DMaterialInput`, which replaces that input's
source; `tsrct project schema` shows its fields.

`setFxPropertyValue` also edits 2D layer, effect and style targets.

`setFxPropertyValue` changes the static base without detaching animation. Existing
animation can still determine the sampled value. For style targets use
`setFxAnimator` with an editable keyframe animator, as above. Preserve key IDs when
revising motion; do not inadvertently replace a useful animation stack.

## Physical tilt-shift setup

Use the single `setFxScene3DTiltShift` action on a Camera3D, not a 2D blur.
Give the camera a 200mm Physical lens with a 36×24mm sensor, then apply it:

```json
[
  {"type":"updateFxScene3DCameraControls","compositionId":"main","layerId":1,"itemId":3,"changes":{"lens":{"type":"physical","focalLengthMm":200,"sensorMm":[36,24],"fNumber":8}}},
  {"type":"setFxScene3DTiltShift","compositionId":"main","layerId":1,"itemId":3,"focusPlaneTiltDeg":8,"tiltDirectionDeg":90,"focus":{"type":"distance","distanceM":30},"aperture":{"type":"inFocusDepth","inFocusDepthM":4},"circleOfConfusionMm":0.03}
]
```

This writes existing camera controls: focus-plane Euler tilt [8,0], focus
30 metres, f-number about 2.94991, and circular bokeh. The axial near/far depths
are about 28.13275–32.13275m, not 28–32m. The 8° is the **focus plane**, not
mechanical lens tilt. The sharp region is a tilted wedge, not a horizontal band.
`shiftMm` defaults to [0,0]; positive axes frame right/down. A fixed-aperture
request uses `{"type":"fNumber","fNumber":2.8}` instead. Default CoC criterion
is sensor diagonal / 1500 when omitted.

The action never guesses physical dimensions. Switch an Angle camera to a
Physical lens first with `updateFxScene3DCameraControls`, as above; the
action's own `physicalLens` conversion needs a precomputed consent plan that
the CLI cannot produce. To focus on an object instead of a distance, use
`"focus":{"type":"target","itemId":5,"fallbackDistanceM":30}`; the target
must be an existing object of the same scene. Read the resulting
`focusPlaneTilt`, `focusDistance`,
`fNumber` and `lensShift` from `project inspect` and judge the sharp region in
a preview.

Zooms and moving shots are supported directly: key `focalLengthMm` (and any
camera or target motion) **before** applying the action, and do not remove the
zoom to apply it. An `inFocusDepth` request holds that depth over the whole
shot: when the zoom or focus distance changes it, the action writes `fNumber`
keyframes solved from the evaluated focal length and focus distance at each
time (report `shot.fNumberKeys`). Never pick one focal length (for example the
median) and solve the aperture yourself. An `fNumber` request stays constant, so
the depth then changes with the zoom, as with a real lens. Do not combine
`physicalLens` with an animated `focalLengthMm`; it is rejected. With
`inFocusDepth`, author the zoom and the camera/target motion as ordinary
keyframes: scripts and animation-layer (property source or model clip) motion
of the camera or target are rejected.

After editing the zoom or motion, rerun the action. An unchanged rerun is a
no-op; replacing different `fNumber` keys needs a consent plan that the CLI
cannot produce, so first clear the camera's `fNumber` animator with
`clearFxAnimator`, then rerun.

The action resets blades/rotation/ratio to a circular pupil and rejects other
affected camera animation, including disabled tracks. Follow up with ordinary
`focusPlaneTilt`, `focusDistance` or `lensShift` keyframes when needed.
The action stores only the resulting camera values, so a later edit does not
keep the requested depth. Exports integrate the blur over the aperture;
playback approximates it.

## Structural edits

`moveFxScene3DLayer` retains item IDs and animation. `toIndex` is an insertion
slot **after removal**; `parentItemId` names a destination Group3D, or omit it for
the scene root. Reparenting normally retains local values and therefore changes
world placement. Request `preserveWorldTransform` only when its supported static
transform can represent the result; unsupported animation or shear rejects.

`duplicateFxScene3DLayer` takes `itemId` and `newItemId`. It copies geometry
independently, with fresh identities for owned children, slots, controls and
animation. Inspect references after copying:
light-link remapping has a known limitation. Shared material definitions are not
necessarily made unique merely by duplicating geometry.

`realizeFxScene3DArray` turns a Group3D's array into ordinary editable copy
groups at content time `time` (default 0); copy 0 keeps the original IDs, for
example `{"type":"realizeFxScene3DArray","compositionId":"main","layerId":1,"itemId":8}`.
It needs `pruneAnimation` only when it would drop animation (animated counts or
seeds, or animation of an inline material the array's per-copy paint replaces).
It refuses some arrays, and its error says why: for example, other animated
array controls reject, and since it cannot read Text3D or Model3D surfaces, a
scatter onto one, or paint on Model3D copies, rejects. A model bake refuses a
model item whose array copies pose differently
(`[model_bake_array_copies_differ]`, naming each array); realize those arrays,
then bake each copy's model item.

Actions with an explicit `consent` field take `{"type":"reject"}`, an exact
`{"type":"plan","digest":...}`, or `{"type":"losses","pruneAnimation":...,"pruneStructure":...}`
with the same two categories.

`removeFxScene3DLayer` removes the item/subtree with everything its objects own
and prunes their animation and dependencies. It needs `pruneAnimation` only when
it would drop animation (of the removed items or what they own, or
animation-layer uses and masks naming them), and `pruneStructure` only when it
would drop a reference a surviving item holds to them, such as a camera's
focus; removing static, unreferenced content needs no flag.
Current removal is not uniformly reference-preserving: some references reject,
others are cleaned up or can remain dangling. Inspect dependent items before
removal; retain a backup. Whole-item `updateFxScene3DLayer` can also
prune tracks for omitted controls. Prefer the focused actions listed by
`project schema`; when replacing a whole item, preserve the complete payload and
all unrelated IDs.

For the scene above, save this as `duplicate-move.json`. The original and copy are translated
left and right so both boxes fit; moving changes stack order, not position.

```json
[
  {"type":"duplicateFxScene3DLayer","compositionId":"main","layerId":1,"itemId":5,"newItemId":7},
  {"type":"moveFxScene3DLayer","compositionId":"main","layerId":1,"itemId":7,"toIndex":0},
  {"type":"setFxPropertyValue","compositionId":"main","target":{"type":"styleProperty","layerId":1,"itemId":5,"propertyName":"position"},"value":{"type":"vector3","value":[400,960,0]}},
  {"type":"setFxPropertyValue","compositionId":"main","target":{"type":"styleProperty","layerId":1,"itemId":7,"propertyName":"position"},"value":{"type":"vector3","value":[680,960,0]}}
]
```

```sh
tsrct project apply --project scene.tsrct --actions duplicate-move.json
tsrct project inspect --project scene.tsrct --pretty > .tesseract-work/project.json
tsrct preview --project scene.tsrct --time 1 --output duplicate.png
```

Then save this as `remove-copy.json` and remove only the copy. Its copied
rotation keys need explicit `pruneAnimation` consent; without it, the action
rejects atomically rather than losing those tracks:

```json
[
  {"type":"removeFxScene3DLayer","compositionId":"main","layerId":1,"itemId":7,"pruneAnimation":true}
]
```

```sh
tsrct project apply --project scene.tsrct --actions remove-copy.json
tsrct preview --project scene.tsrct --time 1 --output removed.png
```

## Document edits and resources

Use `project checkout --project scene.tsrct --output editable.json`, edit the
canonical document without discarding unrelated fields, then
`project commit --project scene.tsrct --file editable.json`. Document-level edits
are useful for blocks without scoped actions. Start from the
checked-out Scene3D JSON rather than a schema; commit validates it. Reload and inspect after commit;
valid JSON alone does not prove the intended picture. Saved JSON omits fields
that equal their default (for example `bevelSegments` 3), so a value you
authored can be absent from readback without being lost.

Inline mesh geometry and baked animation data are stored as text in the document,
so they dominate the size of a detailed scene; each full copy of one, including a
checkout or inspection dump, can take hundreds of megabytes. Keep checkpoints,
checkouts and inspection dumps as described in [storage](local-operation.md#storage).

Import assets before referencing their IDs:
`tsrct project import-asset --project scene.tsrct --file bottle.blend --asset-id bottle --kind model3d`.
You choose `--asset-id`; items then reference that ID. Images must be packaged
as images (a Radiance `.hdr` is accepted for environments); Model3D uses
`--kind model3d` with a glTF `.glb`, a `.gltf` (its buffers and images must be
data URIs or files in its folder or below) or a Blender `.blend` (see
[imported models](#imported-models)). IES photometry uses `--kind ies` and a
prepared cloth point cache `--kind point-cache`. Arbitrary paths,
network IDs and wrong-kind assets do not substitute for imports. Fonts use the
ordinary `import-font` workflow. See `project import-asset --help` for the other
asset kinds. Layer-source textures must name
an existing layer in the same composition, not a file path or a 3D item ID.

## Imported models

A `.blend` is converted natively without Blender. The import result lists the
model's nodes, materials, clips, `sourceRevision` and bounds, plus
`conversion.diagnostics` for everything that did not carry over. Read the
diagnostics and tell the user about each loss. Typical losses: unapplied
modifiers (Bevel, Subdivision, Cloth; apply them in Blender to keep the
result), Principled features outside glTF's metallic-roughness model
(transmission, coat), area lights, light and shader node trees, drivers and
constraints. A missing glass or coat can be rebuilt as an authored material on
the affected region (`modelRegionSlots`). An imported model is one Model3D
object: it cannot be turned into an editable mesh or take a cloth simulation.

Importing packages the asset only. Add a Model3D object (and its Data) to show
it. Cameras and lights inside the file are listed as model nodes; they are
not scene cameras or lights. Recreate them as Camera3D and Light3D items from
the reported transforms when the user wants the file's framing or lighting, and
say which values (sensor fit, shift, area lights) you had to assume.

To stand a model (or any item) on a floor item, measure it at one time and
write ordinary values. Write `scale` and `position` as whole vectors, starting
from the stored values that `project inspect` shows:
`{"type":"setFxPropertyValue","compositionId":"main","target":{"type":"styleProperty","layerId":1,"itemId":20,"propertyName":"position"},"value":{"type":"vector3","value":[0,74.05,0]}}`.

1. For a real height, read the item's `worldBounds` in `scene3d.items`
   (`tsrct evaluate --project scene.tsrct --time-ms <t>`). Multiply each
   `scale` component by `metres × pixelsPerMeter / (max[1] − min[1])` (the
   height must be above 0) and apply it before you measure the gap.
2. Check the gap to the floor:
   `tsrct evaluate --project scene.tsrct --time-ms <t> --checks scene3d.grounding --check-arg scene3d.grounding:pair=<itemId>=<floorId>`.
   Add the `measured` gap of a `floating` or `penetrating` issue to the
   item's `position` Y (+Y is down). `notOverSupport` means the item is not
   above the floor.
3. Run the check again. The item is grounded only when there is no issue
   and the summary's `notEvaluated` is empty; a pair listed there (a wrong
   ID, or an item that is not drawn at that time) was not measured.

The gap is in world pixels, so under a parent convert it to the parent's
space. `setFxPropertyValue` writes only the base value under an animator. If
`project inspect` shows an animator on `position` or `scale` (constant,
keyframes, a disabled track with a parked value, or a script), change that
animator instead, then measure the height and the gap again. A Mesh3D floor is measured by its box corners (`approximate`), so use
a flat floor such as a box or plane.

A Model3D's stored controls do nothing until its ordered `poseStack` lists
them. A bound `clip` plays only with `{"type":"clip","source":{"type":"primary"}}`
in `poseStack`; a cross-fade `blend` needs `{"type":"clip","source":{"type":"blend"}}`;
a morph (shape key) control needs `{"type":"morph","control":<id>}` and a node
(bone) override `{"type":"localTransform","control":<id>}`. Without these
entries the model renders its rest pose with no error. Check animation with a
filmstrip whose frames must differ.

## Choose the renderer

`preview`, `filmstrip` and `export` render Scene3D layers with `raster` unless
you pass `--renderer path-tracer`. The path tracer traces light paths, so soft
shadows, bounced light, glass and metal reflections and refraction, and media
come from the physics rather than from raster's helpers. It is much slower, and
far slower again without a hardware GPU. The first denoised render downloads
the denoiser's weights. The renderer is a flag of the command, not part of the
document, and it applies to every Scene3D layer that the command renders.
Browser and iOS playback use raster even when a CLI export used the path tracer.

```sh
tsrct preview --project scene.tsrct --time 2 --output frame.png --renderer path-tracer --samples 16
tsrct export --project scene.tsrct --output scene.mp4 --renderer path-tracer --json
```

Choose the path tracer for explicit path-traced requests. Prefer it for realism,
photorealistic product imagery, bounced lighting, glass refraction and metal
reflections. Use raster for stylized graphics and fast layout or motion checks.

Use `--samples 16` with denoising for drafts and the default 32 for delivery.
Check noise at full size. Judge shimmer on a short export at final settings:
previews and filmstrips denoise each frame alone. If noise or shimmer remains,
raise `--samples`; halving noise takes four times the samples and about four
times the render time.

Keep the default `--temporal-frames 3` when it fits. Use 2 or 1 to save GPU
memory. If a shot shimmers at radius 1 or 2, compare the same short export
with `--temporal-frames 0` (each frame denoised alone). On some slow pans,
radius 1 or 2 gives cleaner stills but more shimmer in motion than radius 0.
Use 0 if a `temporal work` buffer still exceeds the device limit. For a
`temporal frame` buffer limit, use 0 directly: switching from radius 3 to
radius 1 or 2 keeps fewer frame buffers but does not shrink each one.

`--caustics` adds the light that glass, water or polished metal focuses onto
nearby surfaces (spot under a glass ball, pool floor, cardioid in a ring).
Enable it when the brief asks for that level of realism: hyperreal or
cinematic product shots, drinks, jewelry, water, or caustics by name, and
caustics would be visible in the frame. Leave it off for drafts, stylized
looks and scenes where no focused light would show. It adds a photon pass to
each frame, so tell the user when it raises the expected time.

- No caustic? The light must cast shadows (lights omit them by default);
  the caster must cast shadows, be solid glass (not thin-walled, not a slab)
  or metal at most 0.3 rough; the receiver must receive shadows; the
  renderer must be `path-tracer`.
- Grainy caustic: raise `--caustic-photons` (default 1M; try 4M).
- Dispersive glass (rainbow speckle) or moving glass/lights (shimmer): needs
  far more photons (100M+); noise halves per 4x photons. Tell the user the
  expected time.
- `--caustic-blur` >1 is smoother and softer, <1 sharper and noisier.
  `--caustic-strength` only grades brightness.

Verify representative times with the intended final renderer and settings;
a raster/path-tracer comparison is not required. Preview uses the document's
authored size and a 30 fps shutter cadence. For another export size or frame
rate, check a short export with the final resolution, fps and renderer flags.

Preview reports `renderSeconds`; filmstrip and `export --json` report
`renderSecondsPerFrame`. These measure the render call, including scene building
and first-use shader compilation, but not readback, encoding or file writing.
Filmstrip timing is per rendered thumbnail, not a full-size export estimate.
Export progress also reports `elapsedSeconds` and `etaSeconds`; the ETA updates
when frames complete, not while a frame is still rendering. Use a short export
to estimate a long export's cost and tell the user the expected time. Cold
compilation and different scene content affect timing; an estimate is not an
upper bound.

A path-traced frame fails rather than silently switching to raster. Report
any failure diagnostic; do not change the requested renderer without the
user's approval. `export --json` puts the failure's `code` on its error event:

- `scene3d_device_limit`: the scene's data exceeds one GPU buffer; the message
  names the buffer and both sizes. Reducing copies or subdivision may help.
- `scene3d_path_tracer_frame`: the path tracer could not finish the frame (its
  posed geometry could not be read back, a GPU round or the denoiser failed).
  A retry may succeed, and renders only the images the failed export did not
  finish.

Both renderers carry light as RGB, not as full spectra. Thin-film
iridescence (`iridescence`) takes its colors from the film's reflectance
integrated over the visible spectrum, so a thick film reflects neutrally
rather than in false colors. Dispersive glass (`dispersion`) shows color
fringes in both: the path tracer refracts each sampled wavelength by its
own index, so its fringes are continuous rainbows; raster refracts each
color channel by one index, so its fringes have three color edges.

The path tracer renders like `raster`, except:

- subsurface scattering is a random walk: light crosses thin objects, and base
  color maps stay sharp where raster blurs them;
- glass shadows take the glass's base color and Fresnel;
- without `--caustics` there are no caustics: point, spot and sun lights
  without a size shadow through rough glass and refracting solids by the
  light that passes straight through, and a prism does not throw a rainbow
  onto a wall; area lights and lights with a radius or disk reach through
  glass only along refracted paths. With `--caustics`, glass (not
  thin-walled, not a slab) and metals at most 0.3 rough that cast shadows
  focus every light into caustics by caustic photons (slightly blurred).
  The photons are divided among the samples, so raise `--caustic-photons`
  by the same factor as `--samples`; more samples alone make caustics
  grainier. Fog takes no caustics; raster ignores the flag;
- a smooth slab shifts what is behind it along the refracted direction and,
  when dispersive, shows rainbow fringes; a rough slab does not shift it;
- a blended caster shadows with its alpha, so a zero-opacity caster casts none;
- material occlusion maps, reflection probes, the indirect-light grid and
  soft-shadow sample counts are ignored (the tracer computes these effects).
  `ReflectionProbe3D` and `IrradianceVolume3D` are deprecated: do not author
  new ones; existing projects still load and render as before;
- a light-group output includes the indirect light of its lights.

Rendered alpha is coverage: glass over a transparent background is opaque
where it covers, so footage composited behind a transparent render is not
refracted. Place the footage inside the scene (for example as a layer-source
texture) when refraction of it matters.

In the delivery, say which renders used `--renderer path-tracer` and with
which flags, and name any of these differences that affect the scene.

## Light reflective materials

Metal and glossy surfaces show what they reflect. Under a world of one flat
color they reflect one tone: a smooth metal then reads as glass, and a rough
metal as gray plastic. Give them something to reflect:

- An HDR image world (see [HDRI background and illumination](scene3d-recipes.md#9-hdri-background-and-illumination))
  gives the most natural reflections when the user supplies one.
- Without one, add emissive cards (planes with `emissiveColor` and
  `emissiveStrength`) or area lights outside the frame, as a studio uses
  softboxes. They also light the scene in the path tracer.

A curved surface reflects many directions and picks up a card easily. A flat
face, such as a blade or a tray, reflects only the mirror direction of the
camera ray: place a card on that line, or turn the face slightly toward one.
Check the reflection with the path tracer at the final camera angle.

## Soften hard shadows

A light without a size casts sharp shadows: a `parallel` light with
`angularDiameter` 0 (the default), or a `point` or `spot` light with
`sourceRadius` 0. A sharp wedge of shadow from a nose, a brow or a ledge,
especially under a light low over the horizon, is a correct shadow, not a
render artifact: do not turn `castsShadows` off to remove it. Soften it as a
lighting artist would:

- Give the light a size. `angularDiameter` 0.5 is the real sun; 5 to 15
  degrees is a soft studio key, for example
  `{"type":"updateFxScene3DLight","compositionId":"main","layerId":1,"itemId":4,"changes":{"emitter":{"type":"parallel","irradiance":3,"angularDiameter":10}}}`.
  Give a point or spot light a `sourceRadius`, or use an area light.
- Raise a grazing key light, or add a fill light from the shadow side.

In the path tracer such a shadow stays sharp where it touches the caster and
blurs with distance from it. Raster draws parallel, point and spot shadows
hard whatever the light's size (only area lights get soft raster shadows), so
judge shadow softness with `--renderer path-tracer`.

## Review and current limits

Inspect the actual preview, not merely command success. In the example verify a
centered blue box, visible lit faces and changing Y rotation across the filmstrip.
Check canvas placement, clipping, shadows (see
[soften hard shadows](#soften-hard-shadows) before disabling one), texture
availability and temporal continuity. Sparse filmstrips do not prove playback smoothness or platform parity.

`project inspect` prints the stored document JSON. Evaluated positions come from
`tsrct evaluate` (below). Resource preparation (model replacement, rigging, clip
bake, cloth bake) is one request to `tsrct project prepare`, which never writes the
project: it writes the frozen action (`actions.json`) and any new assets with their
manifest (`assets.json`) to a new directory, for `tsrct project apply --actions
DIR/actions.json --assets DIR/assets.json`. A prepared action is rejected once the
project changed after preparing; prepare again. Scene3D action fields follow the
examples here and `project schema`, request fields `project schema --requests`; report missing operations
rather than guessing command names.

### Run placement checks

`tsrct evaluate` reports, per sample, where every drawn Mesh3D, Text3D and
Model3D is (`scene3d.items`: world matrix and bounds, frame bounds, status) and
checks framing, text overlap, grounding and on-screen motion. Run the checks
that match the scene before delivery, correct actionable findings, then run
them again:

```sh
# Check framing and screen motion over an animated shot.
tsrct evaluate --project scene.tsrct \
  --checks scene3d.framing,scene3d.motion \
  --start-ms 0 --duration-ms 4000 --fps 30

# Check a still title for frame clipping and overlap with other Text3D items.
tsrct evaluate --project scene.tsrct --time-ms 0 \
  --checks scene3d.framing,scene3d.text-overlap

# Check that item 12 rests on support item 4 at a given time.
tsrct evaluate --project scene.tsrct --time-ms 0 \
  --checks scene3d.grounding \
  --check-arg 'scene3d.grounding:pair=12=4'
```

Replace the example path and IDs with the project's file, item and support
IDs. Grounding needs one `pair=ITEM_ID=SUPPORT_ID` argument for each expected
contact. Checks emit issues and a summary as JSON Lines. When `--checks` is
present, no measurement report is included by default; add
`--report scene3d.items` if you also need per-item positions and bounds. A
`scene3d.items` report alone measures placement but does not run checks.

These checks are approximate. Text overlap compares Text3D bounds in the same
Scene3D occurrence; it does not check ordinary 2D titles or occlusion. Grounding
uses world bounds and the item's footprint, so confirm the result in the
rendered frame. Framing can flag intentional full-bleed backgrounds and objects
passing the camera in a fly-through. Motion can flag intentionally fast
entrances, spins or near-camera objects; inspect the sampled filmstrip and, when
appropriate, check the settled interval separately. Explain any findings left
unfixed. `scene3d.mesh` and `scene3d.topology` measure a Mesh3D's drawn
triangles and editable polygons. After grab, draw or inflate dabs, check
`scene3d.mesh`'s `surfaceIntersections`: one entry per fold, with a `point`
on the crossing and its `bounds` (local pixels) and, for an editable mesh,
the `faces` involved. Crossings through one large triangle count as one
fold, so check its `bounds` as well as its point. The mesh stays closed, so
nothing else reports the fold; smooth at the point or take the dab back until the list is empty. `tsrct evaluate --list` describes every report
and check with its parameters.
`project apply --dry-run` reports a batch, including what each mesh edit moves,
without writing anything. Each `meshEdits` entry's `normals` says how the faces
around the moved vertices turned, in degrees: a dab that leaves
`sharpestEdge.after` far above `before` made a spike or crease (smooth at its
`point`), and `flippedFaces` lists faces folded over. A corrective shape key
reports no `normals`. An edit that adds or removes vertices or faces reports
`topology` (the vertex and face counts `before` and `after`) instead of moved
vertices. Every entry reports `storedBytes`: the mesh record's size in the
project `before` the edit and the size it would reach `after`. An edit with a
`select` (an edge loop, ring, linked region and so on; see
[Scene3D for Blender users](scene3d-blender.md)) also reports `select`, what it
resolved to: its `mode`, `vertexRanges`, `edges` and `faceRanges`. A
corrective shape key's `from` reports the selection on the mesh in its `pose`,
where the edit selects.

### Judge a mesh's shape in clay

While modeling or sculpting a Mesh3D, judge its form from clay views instead of
authoring review cameras. To sculpt a head or a face, start from
[recipe 24](scene3d-recipes.md#24-sculpt-a-stylized-head-from-a-blockout), which
checks each batch this way. This writes one PNG of labeled square tiles: mesh 5
of Scene3D layer 1 at 1 s, alone, in one neutral gray, from orthographic front,
side, top and three-quarter views that share one scale:

```sh
tsrct preview --project scene.tsrct --time 1 --output .tesseract-work/clay.png \
  --clay scene3d:main:1/5
```

Views follow the Scene3D world axes: `front` looks along +Z (Blender Front,
Numpad 1), `side` along -X (Blender Right, Numpad 3), `top` down along +Y
(Blender Top, Numpad 7), and `three-quarter` looks down at the front, right
side and top. `--views top,front` picks and orders tiles. The item keeps its
modifiers, shape keys and animation at `--time`; its materials and vertex colors,
the other items, cameras, lights and layer effects are ignored, so the result
shows shape only. The named item shows even when it is hidden (itself, its
group or its visibility keys): to look at a hidden high-poly sculpt or a
Boolean cutter, name it in `--clay` instead of unhiding it.
It accepts Mesh3D items of a top-level Scene3D layer and rejects any other
target. Compare silhouettes across tiles and across edits, then check the real
camera with an ordinary preview.

### Inspect a surface: normals, occlusion, UVs, material inputs and textures

The clay views can show something else on the item's surface with `--surface`,
always with fixed render settings so the same document gives the same image:

```sh
tsrct preview --project scene.tsrct --time 1 --output .tesseract-work/normals.png \
  --clay scene3d:main:1/5 --surface normals
```

- `normals`: the shading normal after normal and height maps, as Blender's
  world-space normal colors (red +X, green Blender +Y, blue up). Shading
  seams, flipped faces and a wrong normal map show as color jumps.
- `ao`: ambient occlusion of the item alone under an even white sky (gray
  level = occlusion, white = open), path traced.
- `uv-checker`: an 8 x 8 checker on UV0 (red grows with U, green with V):
  stretched or squashed cells show distortion, broken rows show seams, and
  reversed color ramps show mirrored islands.
- `input:<name>`: one material input as the renderer evaluates it, unlit:
  `input:baseColor`, `input:roughness`, `input:metallic`, `input:normal`
  (flat is `128,128,255`), `input:occlusion`, `input:coverage` (the alpha
  mask), and `emissiveColor`, `specular`, `specularColor`, `transmission`,
  `ior`, `normalScale` and `occlusionStrength`. Data inputs show as gray level =
  value. Each face shows its own material: the walls of a Boolean cut with the
  default `materialMode: side` use the mesh's side material, so in a mesh with
  one material they show only where the value differs (use `transfer` to give
  them the cutter's).
- `texture:<assetId>`: one image asset of the project on UV0, unlit, shown as
  the file's own pixels, for a map that is not wired into a material yet (a
  Mesh3D only).

Renderer flags are rejected with every surface but `clay`.

### See a mesh's edges

`--wireframe` draws the polygon edges of every Mesh3D over a preview frame, the
clay views or each filmstrip cell, hidden edges left out. It has two forms, as
Blender's viewport does:

- `--wireframe` (or `--wireframe=cage`) is the Edit Mode cage: the polygons you
  edit, plain edges black, UV seams red, sharp edges cyan and creased edges
  magenta. A primitive shows the polygons Make Editable would give it; under a
  subdivide, mirror or other topology modifier the edges are the cage the
  modifier starts from. Use it for seams, marks and the indices you edit.
- `--wireframe=evaluated` is the Object Mode wireframe: the polygons the whole
  modifier stack draws, all black, so bevel segments, Boolean cuts and
  mirrored halves show. A face a Boolean cuts a hole through shows its outline
  and the hole; applying the modifiers splits it into smaller faces. After a subdivision surface, simple
  subdivide or multires it draws only the subdivided edges of the polygons
  that went in, as Blender's default Optimal Display does. Use it to show the
  final topology, for example in a deliverable wireframe of a modifier stack.
  Meshes with a cloth modifier have no evaluated wireframe because they render
  from the baked cache. Use bare `--wireframe` to see their cage instead (the
  authored polygons at rest, not the draped cloth).

```sh
tsrct preview --project scene.tsrct --time 1 --output .tesseract-work/wire.png \
  --clay scene3d:main:1/5 --wireframe
tsrct preview --project scene.tsrct --time 1 --output .tesseract-work/result-wire.png \
  --clay scene3d:main:1/5 --wireframe=evaluated
```

Write the value with `=`: `--wireframe evaluated` is rejected.

Model3D and Text3D items get no wireframe in either form, and neither does a
cloth mesh with `=evaluated`. The command names each such item it draws: a
`warning: … [wireframe_item_not_drawn]` line on stderr, and the same text in
the `warnings` array of its stdout JSON (empty when every drawn item got
edges). If nothing at all got edges, for example `--clay` on a Model3D, the
command fails with `--wireframe drew no edges: …` and writes no image. To see a
Model3D's topology, Make Editable its parts first and show the new Mesh3D items.

Use a `prepareScene3dModelPart` request to `tsrct project prepare` (not an
apply action):

```sh
printf '%s\n' '{"type":"prepareScene3dModelPart","compositionId":"main","layerId":1,"itemId":40,"nodeName":"Part"}' > part.json
tsrct project prepare --project scene.tsrct --request part.json --output-dir part
tsrct project apply --project scene.tsrct --actions part/actions.json --assets part/assets.json --output scene.tsrct
```

Use `nodeIndex` instead of `nodeName` if the node has no unique name. Optional
fields are `primitives` (default: all), `newItemId`, `name`, `imageAssetPrefix`,
`imageAssets` (image index to an existing asset ID), and `frameRate` (default 30,
for skinned pose baking). Apply the prepared `actions.json` and `assets.json`
together with `tsrct project apply`. The original Model3D remains visible;
hide it if the new meshes replace it.

### Check a mesh's UV layout

After unwrapping or packing a Mesh3D, look at its UVs instead of reading only
the island numbers. This writes a 1024 px PNG of the 0-1 UV square of mesh 5's
polygons (the ones `scene3d.topology` describes; a primitive as Make Editable
would convert it):

```sh
tsrct preview --project scene.tsrct --output .tesseract-work/uv.png \
  --uv-layout scene3d:main:1/5
```

`--time` is optional here: the layout is the stored mesh's, the same at every
time, so a `--time` kept from a clay or frame preview is accepted and changes
nothing.

U runs right and V down, as the texture lies. Each face is colored by how much
the map stretches it, as Blender's UV editor Display Stretch: blue keeps the
face's shape, then green, yellow and red as the stretch grows (gray where its
island has a face, or one of a face's triangles, collapsed to no UV area). `--uv-stretch angle` (the default)
shows how much the angles shear; `--uv-stretch area` how far a face's texel
density is from the rest of its island. Island outlines are white, the other
polygon edges thin and dark, and area that two or more faces cover is striped
magenta. Each island is labelled with its index in the
`scene3d.topology` report. `--uv-set uv1` draws the second set. Stdout reports
`overlappingPixels` and the `islands` with the report's fields (bounds,
`stretch`, `angleDistortion`, `areaDistortion`, `flippedFaces`,
`collapsedFaces`, `degenerateFaces` (faces with no area in 3D, absent when
none), `overlapsItself`, `overlapsOtherIslands`, `outOfBounds`).
UVs outside the 0-1 square are not drawn; `outOfBounds` lists those islands.

### Recipes: retopology, UV and bake checks

Retopology check, after remeshing, decimating or editing topology:

1. `tsrct preview --clay ITEM --wireframe` (front, side, top and
   three-quarter): look for even quads following the form, poles away from
   bends, no long thin triangles, and loops around eyes, mouths and joints
   (`retopologize` does not make those rings; draw them with
   [manual retopology](scene3d-manual-retopology.md); cut openings such as
   eyes and a mouth first and set `preserveBoundary`, as
   [recipe 24's low-poly step](scene3d-recipes.md#low-poly-copy-with-eye-and-mouth-openings)
   does for a head).
2. `--surface normals --wireframe`: color jumps inside a face or across an
   edge that is not marked sharp are flipped faces or broken shading.
3. `tsrct evaluate --project scene.tsrct --report scene3d.topology` for the
   counts the image does not show (non-manifold edges, n-gons, poles, loose
   parts); `--report scene3d.mesh` lists folds through the surface
   (`surfaceIntersections`). Both are reports: `--checks` accepts only the
   checks `tsrct evaluate --list` names under `checks`.

UV check, after unwrapping, marking seams or packing:

1. `--clay ITEM --wireframe --surface uv-checker`: red seam edges where cuts
   are meant to be, checker cells square and the same size everywhere, no
   reversed color ramps (a mirrored island).
2. `tsrct preview --uv-layout ITEM`: blue faces, no magenta overlap stripes
   unless islands are meant to share texels, nothing missing from the 0-1
   square (`outOfBounds`); `--uv-stretch area` for even texel density.

Bake check, after baking a map into an image asset:

1. `--clay ITEM --surface texture:<assetId>`: the map lands on the surface
   without seams showing, smears or black gutters at island borders.
2. Compare it with what it baked: `--surface ao` for an occlusion map,
   `--surface normals` for a normal map's intent, or
   `--surface input:<name>` for the material input it replaces.
3. Once the map is wired into the material, `--surface input:<name>` (for
   example `input:normal` or `input:occlusion`) shows the value the renderer
   reads from it.

## Positional sound for scene objects

Put a `binaural` effect last in the source's effects chain; see
[spatial audio for headphones](sound-design.md#spatial-audio-for-headphones).
Key the effect on the source's Audio layer or clip at the object's keyframe
times. Use milliseconds on the source's own clock, or ticks for a track or
tempo-following clip. At each key, subtract the listener's position from the
object's position, express that vector in camera axes (X right, Y down, Z
ahead), and divide by `pixelsPerMeter`. From the resulting `(x, y, z)`, set
azimuth to `atan2(x, z)` and elevation to `atan2(−y, √(x² + z²))`, both in
degrees. Set distance to `√(x² + y² + z²)` metres. Unwrap azimuth across
±180° for continuous turns. With Doppler enabled, time the closest pass to
the picture: that is where sound and picture meet.
