# Scene3D recipes

Copy-ready starting points for the 3D-enabled CLI; see [basics](scene3d-basics.md)
for clocks, coordinates and renderer tradeoffs, and [properties](scene3d-properties.md)
for valid animation addresses. Use `tsrct project schema` for your installed build.

To sculpt a head, a face or a character bust, start from
[recipe 24](#24-sculpt-a-stylized-head-from-a-blockout) at its beginning: place the
features on its landmark table, apply its blockout and large-form batches before
any stroke of your own, then adapt its feature batches.

## Start each recipe in a fresh scene

Save this batch as `base.json`; it creates a camera and above-front sun, but no geometry.
The examples reserve their IDs for an empty `main` composition with a three-second duration.
Do not concatenate every recipe into one document: their IDs intentionally overlap.

```json
[
  {"type":"createFxScene3DLayer","compositionId":"main","layerId":1,"name":"Recipe","pixelsPerMeter":100,"view":{"id":9,"exposure":0},"activeRange":{"start":0,"duration":3000},"transform":{"anchorPoint":[0,0],"position":[0,0],"scale":[100,100],"rotation":0,"opacity":100},"world":{"id":2},"renderSettings":{"id":97,"filmGate":null,"overscan":null,"lightGroups":[],"lightCollections":[],"lightLinks":[],"outputs":[],"previewOutput":null}},
  {"type":"addFxScene3DLayer","compositionId":"main","layerId":1,"item":{"type":"Camera3D","id":3,"parentId":null,"name":"Camera","transform":{"position":[300,-220,-1000],"relationships":{"constraints":[{"type":"aim","id":80,"target":{"id":81,"target":{"type":"world"},"offset":[0,0,0],"offsetSpace":"local"},"up":[0,1,0],"upSpace":"world","forwardAxis":"positiveZ","influence":1}]}},"lens":{"type":"angle","projection":{"type":"orthographic","scale":640}}}},
  {"type":"setFxScene3DActiveCamera","compositionId":"main","layerId":1,"cameraItemId":3},
  {"type":"addFxScene3DLayer","compositionId":"main","layerId":1,"item":{"type":"Light3D","id":4,"parentId":null,"name":"Sun","transform":{"rotation":{"type":"euler","order":"XYZ","orientation":[0,0,0],"rotationX":-45,"rotationY":0,"rotationZ":0}},"emitter":{"type":"parallel","irradiance":3}}}
]
```

```sh
tsrct project create --project scene.tsrct --width 640 --height 480
tsrct project apply --project scene.tsrct --actions base.json
```

Unless stated otherwise, save a recipe's JSON as `recipe.json` and apply it after
`base.json`; recipes marked **box first** also need the primitive batch below.
Model follow-ups each start from the model-placement recipe, not from each other.
For `setFxPropertyValue` and `setFxAnimator`, put `layerId` **inside `target`**,
not beside `compositionId`; their style targets also require `itemId` and `propertyName`.

```sh
tsrct project apply --project scene.tsrct --actions recipe.json &&
  tsrct filmstrip --project scene.tsrct --timestamps-ms 0,1250,2500 \
    --frame-rate 30 --output check.png
```

Check the actual picture, not just successful apply output. `filmstrip --fx-solo main:1`
samples the layer's active window; it cannot be combined with `--timestamps-ms`.

## 1. Mesh rotations, poses and an above-front sun

Place two boxes using equivalent Euler and quaternion rotations, with an explicitly directed sun.

```json
[
  {"type":"addFxScene3DFragment","compositionId":"main","layerId":1,"data":[{"type":"mesh","id":100,"name":"Geometry","geometry":{"type":"box","size":[140,180,90]},"regions":[{"key":"primary","name":"Primary"},{"key":"side","name":"Side"}]}],"items":[{"type":"Mesh3D","id":5,"parentId":null,"name":"Box","dataId":100,"packing":"whole","transform":{"position":[-120,0,0],"scale":[100,100,100],"rotation":{"type":"euler","order":"XYZ","orientation":[0,0,0],"rotationX":0,"rotationY":25,"rotationZ":0}},"materialSlots":[{"id":150,"name":"Finish","binding":{"id":151,"inputs":{"baseColor":{"type":"constant","value":[0.2,0.5,0.8]},"roughness":{"type":"constant","value":0.4}}}}],"regionSlots":[{"region":"primary","slotId":150},{"region":"side","slotId":150}]},{"type":"Mesh3D","id":6,"parentId":null,"name":"Box","dataId":100,"packing":"whole","transform":{"position":[120,0,0],"scale":[100,100,100],"rotation":{"type":"quaternion","value":[0,0.21643961393810288,0,0.9762960071199334]}},"materialSlots":[{"id":160,"name":"Finish","binding":{"id":161,"inputs":{"baseColor":{"type":"constant","value":[0.2,0.5,0.8]},"roughness":{"type":"constant","value":0.4}}}}],"regionSlots":[{"region":"primary","slotId":160},{"region":"side","slotId":160}]}]},
  {"type":"updateFxScene3DLayer","compositionId":"main","layerId":1,"item":{"type":"Light3D","id":4,"parentId":null,"name":"Above-front sun","transform":{"position":[0,0,0],"rotation":{"type":"euler","order":"XYZ","orientation":[0,0,0],"rotationX":-45,"rotationY":0,"rotationZ":0}},"emitter":{"type":"parallel","irradiance":3}}}
]
```

Check matching box orientations and illuminated top/front faces, not an upside-down camera.
Euler `order` is uppercase (`XYZ`); quaternion values are unit-length `[x,y,z,w]` (within 2e-6; six decimal places suffice).

Mesh transforms accept `position`, `rotation`, `scale` (percent) and `anchorPoint`;
camera/light poses accept position and rotation, **not scale**. The starter camera
shows an aim pose: `up:[0,1,0]` gives an upright view even though Y points down;
`[0,-1,0]` turns it upside down. The hint names the camera's positive local Y basis,
not a literal world-space “sky” direction.

A parallel, spot or area light shines along **local +Z** at zero rotation
(area: its emitting side); the parallel light's position does not affect direction.
With Y down, `rotationX:-45` sends rays down-forward (`+Y,+Z`), so light arrives
from above-front (`-Y,-Z`) and illuminates top faces. `rotationX:+45` sends rays
up-forward and leaves those tops dark. For targeted spots/areas, aim positive Z
at the illuminated point, as in the fog recipe.

## 2. Primitive regions and material slots

Create a box whose two canonical regions share one editable finish.

```json
[
  {"type":"addFxScene3DFragment","compositionId":"main","layerId":1,"data":[{"type":"mesh","id":100,"name":"Geometry","geometry":{"type":"box","size":[180,180,180]},"regions":[{"key":"primary","name":"Primary"},{"key":"side","name":"Side"}]}],"items":[{"type":"Mesh3D","id":5,"parentId":null,"name":"Box","dataId":100,"packing":"whole","transform":{"position":[0,0,0]},"materialSlots":[{"id":150,"name":"Finish","binding":{"id":151,"inputs":{"baseColor":{"type":"constant","value":[0.2,0.5,0.8]},"roughness":{"type":"constant","value":0.4}}}}],"regionSlots":[{"region":"primary","slotId":150},{"region":"side","slotId":150}]}]}
]
```

Save this as `box.json` for recipes marked **box first**; check a blue box with lit faces.
Mesh Data regions begin with `primary`, then `side`; assign one `regionSlots` row
per declared region to an existing object-owned material slot. A slot's `binding`
is the material, not a top-level `material` field.

In one table, put referenced objects **before** their users: parents before children,
Curve3D before a follower, and a shrinkwrap target before its decal. Put shared Data
in the same fragment's `data` table; avoid forward references between objects.

## 3. Extruded text with front/back/side finishes

Give an extruded title separate face, back and side materials.

```json
[
  {"type":"addFxScene3DFragment","compositionId":"main","layerId":1,"data":[{"type":"text","id":200,"name":"Type geometry","text":"UP","fontFamily":"Inter","fontStyle":"Regular","fontSize":120,"depth":30,"regions":[{"key":"front","name":"Front"},{"key":"back","name":"Back"},{"key":"side","name":"Side"}]}],"items":[{"type":"Text3D","id":20,"parentId":null,"name":"Extruded title","dataId":200,"transform":{"position":[0,40,0]},"materialSlots":[{"id":210,"name":"Finish","binding":{"id":211,"inputs":{"baseColor":{"type":"constant","value":[0.9,0.5,0.05]},"roughness":{"type":"constant","value":0.4}}}},{"id":212,"name":"Finish","binding":{"id":213,"inputs":{"baseColor":{"type":"constant","value":[0.1,0.2,0.7]},"roughness":{"type":"constant","value":0.4}}}},{"id":214,"name":"Finish","binding":{"id":215,"inputs":{"baseColor":{"type":"constant","value":[0.05,0.08,0.1]},"roughness":{"type":"constant","value":0.4}}}}],"regionSlots":[{"region":"front","slotId":210},{"region":"back","slotId":212},{"region":"side","slotId":214}]}]}
]
```

First package a real font: `tsrct project import-font --project scene.tsrct --file /path/to/Inter-Regular.ttf`.
Check upright gold lettering with dark extrusion; turn it around to inspect the blue back.
Text Data regions are exactly `front`, `back`, `side`, each with one region-slot row;
do not copy Mesh Data's `primary` key into Text Data.

## 4. Import a model and play a clip

Import a `.blend` or `.glb` before placing its Model3D object, retaining native materials
except for an optional torso override.

```sh
tsrct project import-asset --project scene.tsrct --file character_rig.blend \
  --asset-id character --kind model3d > character-import.json
```

`--asset-id` is required. Use the report's node/material/animation/morph identities,
not guesses based on visible labels. These examples use a rig with `Idle`, `Wave`,
`Face/Smile` and a `RobotRig/.../head` bone; another model needs its own bindings.
The slot source below identifies node 1, primitive 0 of this imported revision.

```json
[
  {"type":"addFxScene3DFragment","compositionId":"main","layerId":1,"data":[{"type":"model","id":200,"name":"Character","assetId":"character"}],"items":[{"type":"Model3D","id":20,"parentId":null,"name":"Character","dataId":200,"transform":{"position":[0,150,0],"scale":[100,100,100]},"materialSlots":[{"id":310,"name":"Finish","binding":{"id":311,"inputs":{"baseColor":{"type":"constant","value":[0.7,0.15,0.03]},"roughness":{"type":"constant","value":0.4}}}}],"modelRegionSlots":[{"source":{"sourceRevision":"ae98e808db968c076c1a0ed826a804f5f157eb6bd8f9a4f30285e28a023ee846","node":1,"primitive":0},"slotId":310}],"clip":{"animation":"animation:path:Wave","loop":true,"time":0},"poseStack":[{"type":"clip","source":{"type":"primary"}}]}]},
  {"type":"setFxAnimator","compositionId":"main","target":{"type":"styleProperty","layerId":1,"itemId":20,"propertyName":"clipTime"},"animator":{"type":"keyframes","enabled":true,"keyframes":[{"id":"clipTime-start","layerTime":0,"value":{"type":"float","value":0},"easing":{"type":"linear"}},{"id":"clipTime-end","layerTime":2500,"value":{"type":"float","value":2.5},"easing":{"type":"linear"}}]},"dependencies":[],"layerRefBindings":[]}
]
```

Save as `model.json`; refresh its revision from the import report before applying:

```sh
python3 - <<'PY'
import json
p = 'model.json'
actions = json.load(open(p))
source = actions[0]['items'][0]['modelRegionSlots'][0]['source']
source['sourceRevision'] = json.load(open('character-import.json'))['model']['sourceRevision']
with open(p, 'w') as f:
    json.dump(actions, f)
PY
tsrct project apply --project scene.tsrct --actions model.json &&
  tsrct filmstrip --project scene.tsrct --timestamps-ms 0,1250,2500 --output model.png
```

Check a waving arm and orange torso; unmapped primitives keep native materials.
For no overrides, set both `materialSlots` and `modelRegionSlots` to `[]`.
`clipTime` values are seconds, keyframe `layerTime` values are milliseconds.
The clip binding alone is inert: `poseStack` must contain `clip` / `primary`.
A clip named Idle may be static; a successful time write does not prove visible motion.

The following three batches replace the complete model item; retain unrelated controls
when adapting them. Refresh their `sourceRevision` from the same report too, or remove
both material arrays if you do not want the override. Each starts after `model.json`.

## 5. Cross-fade to a second clip

Blend the waving clip toward Idle while advancing both clip clocks.

```json
[
  {"type":"updateFxScene3DLayer","compositionId":"main","layerId":1,"item":{"type":"Model3D","id":20,"parentId":null,"name":"Character","dataId":200,"transform":{"position":[0,150,0],"scale":[100,100,100]},"materialSlots":[{"id":310,"name":"Finish","binding":{"id":311,"inputs":{"baseColor":{"type":"constant","value":[0.7,0.15,0.03]},"roughness":{"type":"constant","value":0.4}}}}],"modelRegionSlots":[{"source":{"sourceRevision":"ae98e808db968c076c1a0ed826a804f5f157eb6bd8f9a4f30285e28a023ee846","node":1,"primitive":0},"slotId":310}],"clip":{"animation":"animation:path:Wave","loop":true,"time":0},"poseStack":[{"type":"clip","source":{"type":"primary"}},{"type":"clip","source":{"type":"blend"}}],"blend":{"clip":{"animation":"animation:path:Idle","loop":true,"time":0},"weight":0}}},
  {"type":"setFxAnimator","compositionId":"main","target":{"type":"styleProperty","layerId":1,"itemId":20,"propertyName":"blendClipTime"},"animator":{"type":"keyframes","enabled":true,"keyframes":[{"id":"blendClipTime-start","layerTime":0,"value":{"type":"float","value":0},"easing":{"type":"linear"}},{"id":"blendClipTime-end","layerTime":2500,"value":{"type":"float","value":2.5},"easing":{"type":"linear"}}]},"dependencies":[],"layerRefBindings":[]},
  {"type":"setFxAnimator","compositionId":"main","target":{"type":"styleProperty","layerId":1,"itemId":20,"propertyName":"blendWeight"},"animator":{"type":"keyframes","enabled":true,"keyframes":[{"id":"blendWeight-start","layerTime":0,"value":{"type":"float","value":0},"easing":{"type":"linear"}},{"id":"blendWeight-end","layerTime":2500,"value":{"type":"float","value":1},"easing":{"type":"linear"}}]},"dependencies":[],"layerRefBindings":[]}
]
```

Check the raised arm settling toward the idle pose as `blendWeight` approaches 1.
Both `primary` and `blend` entries must be in `poseStack`; merely adding `blend`
or animating its weight does not activate it.

## 6. Animate a model morph / shape key

Add a Smile morph after the sampled clip pose.

```json
[
  {"type":"updateFxScene3DLayer","compositionId":"main","layerId":1,"item":{"type":"Model3D","id":20,"parentId":null,"name":"Character","dataId":200,"transform":{"position":[0,150,0],"scale":[100,100,100]},"materialSlots":[{"id":310,"name":"Finish","binding":{"id":311,"inputs":{"baseColor":{"type":"constant","value":[0.7,0.15,0.03]},"roughness":{"type":"constant","value":0.4}}}}],"modelRegionSlots":[{"source":{"sourceRevision":"ae98e808db968c076c1a0ed826a804f5f157eb6bd8f9a4f30285e28a023ee846","node":1,"primitive":0},"slotId":310}],"clip":{"animation":"animation:path:Wave","loop":true,"time":0},"poseStack":[{"type":"clip","source":{"type":"primary"}},{"type":"morph","control":30}],"morphs":[{"id":30,"node":"node:path/RobotRig/Face","mode":"replace","weights":[{"target":"morph:mesh:path:Face/Smile","weight":0}]}]}},
  {"type":"setFxAnimator","compositionId":"main","target":{"type":"styleProperty","layerId":1,"itemId":30,"propertyName":"morphWeight0"},"animator":{"type":"keyframes","enabled":true,"keyframes":[{"id":"morphWeight0-start","layerTime":0,"value":{"type":"float","value":0},"easing":{"type":"linear"}},{"id":"morphWeight0-end","layerTime":2500,"value":{"type":"float","value":1},"easing":{"type":"linear"}}]},"dependencies":[],"layerRefBindings":[]}
]
```

Check the mouth changing from neutral to smiling across the filmstrip.
Use the imported morph key (`Face/Smile` here, not an older asset's `Cube.002/Smile`);
the `morph` pose-stack entry is required and its control points to the morph record ID.

## 7. Animate a bone-local transform

Apply an additive head turn after the native clip.

```json
[
  {"type":"updateFxScene3DLayer","compositionId":"main","layerId":1,"item":{"type":"Model3D","id":20,"parentId":null,"name":"Character","dataId":200,"transform":{"position":[0,150,0],"scale":[100,100,100]},"materialSlots":[{"id":310,"name":"Finish","binding":{"id":311,"inputs":{"baseColor":{"type":"constant","value":[0.7,0.15,0.03]},"roughness":{"type":"constant","value":0.4}}}}],"modelRegionSlots":[{"source":{"sourceRevision":"ae98e808db968c076c1a0ed826a804f5f157eb6bd8f9a4f30285e28a023ee846","node":1,"primitive":0},"slotId":310}],"clip":{"animation":"animation:path:Wave","loop":true,"time":0},"poseStack":[{"type":"clip","source":{"type":"primary"}},{"type":"localTransform","control":30}],"nodes":[{"id":30,"source":"node:path/RobotRig/root/hips/spine/chest/head","mode":"additive","transform":{"position":[0,0,0],"scale":[100,100,100],"rotation":{"type":"euler","order":"XYZ","orientation":[0,0,0],"rotationX":0,"rotationY":0,"rotationZ":0}}}]}},
  {"type":"setFxAnimator","compositionId":"main","target":{"type":"styleProperty","layerId":1,"itemId":30,"propertyName":"rotationY"},"animator":{"type":"keyframes","enabled":true,"keyframes":[{"id":"rotationY-start","layerTime":0,"value":{"type":"float","value":0},"easing":{"type":"linear"}},{"id":"rotationY-end","layerTime":2500,"value":{"type":"float","value":45},"easing":{"type":"linear"}}]},"dependencies":[],"layerRefBindings":[]}
]
```

Check the head turning independently of the torso and arm motion.
The node uses its imported source key, and `localTransform` must list its control ID
in `poseStack`; order matters when a later clip would otherwise overwrite the pose.

## 8. Rig a static character and place its hand with IK

Give an unrigged humanoid a skeleton, then raise its right hand to its heart and lower it.
Do not write your own skinning or baked-animation generator: rigging and IK are built in.
This starts after `base.json` from a static body standing at the origin, facing glTF +Z,
one mesh on node `Body`.
For a body modeled as an editable Mesh3D, follow [Mesh3D rigging](scene3d-rigging.md)
instead: it rigs the mesh with an Armature3D and reaches with the same IK.

```sh
tsrct project import-asset --project scene.tsrct --file body.glb \
  --asset-id body --kind model3d > body-import.json
```

Save the body as `body.json`, the rig request as `rig-request.json`, and the rig
description below them as `rig.json`:

```json
[
  {"type":"addFxScene3DFragment","compositionId":"main","layerId":1,"data":[{"type":"model","id":200,"name":"Body","assetId":"body"}],"items":[{"type":"Model3D","id":20,"parentId":null,"name":"Body","dataId":200,"transform":{"position":[0,150,0],"scale":[100,100,100]},"materialSlots":[],"modelRegionSlots":[]}]}
]
```

```json
{"type":"prepareScene3dModelRig","compositionId":"main","layerId":1,"itemId":20,"dataEditMode":"shared","recipeFile":"rig.json","assetId":"body-rigged"}
```

```json
{"version": 2, "template": {"kind": "biped", "landmarks": {
  "pelvis": [0, 1.5, 0], "neck": [0, 2.3, 0], "head": [0, 2.45, 0],
  "shoulder.L": [0.42, 2.2, 0], "elbow.L": [0.78, 1.8, -0.06], "wrist.L": [1.1, 1.38, 0],
  "shoulder.R": [-0.42, 2.2, 0], "elbow.R": [-0.78, 1.8, -0.06], "wrist.R": [-1.1, 1.38, 0],
  "hip.L": [0.2, 1.42, 0], "knee.L": [0.24, 0.82, 0.06], "ankle.L": [0.26, 0.22, 0],
  "hip.R": [-0.2, 1.42, 0], "knee.R": [-0.24, 0.82, 0.06], "ankle.R": [-0.26, 0.22, 0]
}}, "bindings": [{"node": "Body", "weights": {}}]}
```

```sh
tsrct project apply --project scene.tsrct --actions body.json
tsrct project prepare --project scene.tsrct --request rig-request.json \
  --output-dir rig > rig-report.json
tsrct project apply --project scene.tsrct --actions rig/actions.json --assets rig/assets.json
```

`prepareScene3dModelRig` rigs the object's current model; `project prepare` writes the
result as a new `assetId` and the frozen model swap, which `project apply` packages and
applies together. `recipeFile` is relative to the current directory.

- The biped template fits named joints (`hips`, `spine` … `spine.002`, `neck`, `head`,
  `upper_arm.R`, `forearm.R`, `hand.R`, `thigh.R` …) to landmarks, and per forearm a
  twist joint (`forearm_twist.R`) along its wrist half that shares its skin, as Rigify
  splits the forearm; a hand turned about its bone pinches the wrist unless that joint
  turns with it (a joint `copyRotation` of the hand's Y in `restLocal` spaces).
- Landmarks are model-space metres, as the import report gives them (+Y up, the
  character's left at +X), at each pivot inside the mesh. `toe.L`/`toe.R` are optional,
  as a pair.
- Optional landmarks add joints, each group given whole or not at all. Per finger, its
  knuckle (where it leaves the palm; for the thumb, its base by the wrist) and its tip,
  on a straight line along the finger, on both sides: `thumb.L` and `thumb_tip.L`,
  `index.L` and `index_tip.L`, likewise `middle`, `ring`, `pinky`. Each gives three
  joints under the hand (`thumb.01.L` … `thumb.03.L`, `f_index.01.L` …
  `f_pinky.03.L`) at 0, 0.45 and 0.75 of the way to the tip. The hand's +X runs across
  the palm (+Z out of it), and a positive `rotationX` curls the hand, each finger and
  the thumb toward the palm. Two fingers other than the thumb (or the thumb and one
  other) place the palm; without them it is taken to lie across the arm in the
  character's frontal plane: down on a T-posed arm, toward the body on an A-posed one. `jaw` (where the jaw pivots)
  with `chin` gives a `jaw` that a positive `rotationX` opens, and `eye.L`/`eye.R` (eye
  centers) give eye joints looking forward; both hang from `head`. `"spineCount": 4` in
  `template` sets the spine joints (default 3; a quadruped also takes `neckCount`,
  default 2, and `tailCount`, default 4). Without them the fit is unchanged.
- Estimate them from `model.bounds` and the height `H` from the soles: pelvis and hips
  0.52 H, hips ±0.09 H to the sides, neck 0.82 H, head 0.87 H, shoulders 0.81 H at
  ±0.12 H, knees 0.28 H, ankles 0.04 H; elbow and wrist a third and two thirds of the way
  from shoulder to fingertips. Correct them against a rendered pose; the values above fit
  this 3 m body.
- `"weights": {}` generates smooth weights over every fitted joint for the node named in
  the import report.

The prepare output's `report` holds the rigged asset's `model` and `importManifest`,
as `import-asset` prints them. The direct `rig` and `normalization` fields also
appear on that report. `rig.joints` gives each joint's glTF `node` index (here
`upper_arm.R` 13, `forearm.R` 14, `hand.R` 15: each forearm's twist joint follows its
hand, so `forearm_twist.L` comes before the right arm), and every `rig.weights[].joints`
entry should be `converged` with no `fallback` pieces. The legacy
`report.report.rig` and `report.report.normalization` paths remain equal aliases.
Use `query-pose`'s `nodes[].worldAxes.{x,y,z}` for the positive authored local
axis directions after posing and placement, not Euler-derived axes. A collapsed
axis is null; mirroring and shear are retained. Fitted bones run along native
+Y, which maps to authored `negativeY`; use that aim axis for their length,
not as a universal imported-model convention or `lookAt` default.

Save the reach as `ik.json`; its target and pole name the chest joint `spine.002`:

```json
[
  {"type":"addFxScene3DModelConstraint","compositionId":"main","layerId":1,"itemId":20,"constraint":{"type":"twoBoneIk","id":30,"tip":15,"influence":0,"target":{"id":31,"target":{"type":"modelNode","model":20,"node":"SPINE_002_KEY"},"offset":[0,5,-42],"offsetSpace":"target"},"pole":{"id":32,"target":{"type":"modelNode","model":20,"node":"SPINE_002_KEY"},"offset":[-100,50,-20],"offsetSpace":"target"}}},
  {"type":"addFxScene3DModelConstraint","compositionId":"main","layerId":1,"itemId":20,"constraint":{"type":"transform","node":15,"operation":{"type":"copyRotation","id":33,"target":{"id":34,"target":{"type":"modelNode","model":20,"node":"SPINE_002_KEY"},"offset":[0,0,0],"offsetSpace":"world"},"ownerSpace":"world","targetSpace":"world","rotationOffset":[0,0,-90],"influence":0}}},
  {"type":"setFxAnimator","compositionId":"main","target":{"type":"styleProperty","layerId":1,"itemId":30,"propertyName":"influence"},"animator":{"type":"keyframes","enabled":true,"keyframes":[{"id":"reach-rest","layerTime":0,"value":{"type":"float","value":0},"easing":{"type":"linear"}},{"id":"reach-in","layerTime":1000,"value":{"type":"float","value":1},"easing":{"type":"cubicBezier","x1":0.42,"y1":0,"x2":0.58,"y2":1}},{"id":"reach-hold","layerTime":1800,"value":{"type":"float","value":1},"easing":{"type":"linear"}},{"id":"reach-out","layerTime":2800,"value":{"type":"float","value":0},"easing":{"type":"cubicBezier","x1":0.42,"y1":0,"x2":0.58,"y2":1}}]},"dependencies":[],"layerRefBindings":[]}
]
```

To adjust one pose application later, do not replace the Model3D item. For
example, if node control 40 already exists, replace only the second stack entry:

```json
{"type":"updateFxScene3DModelPoseEntry","compositionId":"main","layerId":1,"itemId":20,"index":1,"entry":{"type":"localTransform","control":40},"pruneAnimation":true}
```

Use `addFxScene3DModelPoseEntry` to insert (`index`, or omit to append),
`moveFxScene3DModelPoseEntry` to reorder (`index`, `toIndex` after removal), or
`removeFxScene3DModelPoseEntry` to unschedule (`index`). Stored controls are kept. Removal or retargeting requires `pruneAnimation: true`
because the old application stops driving the model.
To change control 40 itself, use `updateFxScene3DModelNode` with `nodeId: 40`
and the complete node retaining its id/source; use `updateFxScene3DModelMorph`
for morph controls. Existing clip bindings and blend masks use
`setFxScene3DModelClip` and `setFxScene3DModelBlendMask`; key numeric controls
with the ordinary property animator. Entries have indices, not independent ids.

Fill in the joint's key, the `importManifest` node entity labelled `spine.002`, and the
hand's node index from `rig.joints`:

```sh
python3 - <<'PY'
import json
report = json.load(open('rig-report.json'))['report']
manifest = report['importManifest']
hand = next(joint['node'] for joint in report['rig']['joints'] if joint['name'] == 'hand.R')
key = next(entity['key'] for entity in manifest['entities']
           if entity['kind'] == 'node' and entity['label'] == 'spine.002')
actions = json.load(open('ik.json'))
actions[0]['constraint']['tip'] = hand
actions[1]['constraint']['node'] = hand
for binding in ('target', 'pole'):
    actions[0]['constraint'][binding]['target']['node'] = key
actions[1]['constraint']['operation']['target']['target']['node'] = key
# Drive the orientation operation, not its target binding, on the IK clock.
import copy
orientation = copy.deepcopy(actions[2])
orientation['target']['itemId'] = 33
for frame in orientation['animator']['keyframes']:
    frame['id'] = frame['id'].replace('reach-', 'palm-')
actions.append(orientation)
with open('ik.json', 'w') as f:
    json.dump(actions, f)
PY
tsrct project apply --project scene.tsrct --actions ik.json &&
  tsrct project check --project scene.tsrct &&
  tsrct filmstrip --project scene.tsrct --timestamps-ms 0,500,1000,1800,2300,2800 \
    --frame-rate 30 --output reach.png
```

Check the arm at rest, the hand on the left chest from 1.0 to 1.8 s with the elbow out
and down, and the arm back at rest at 2.8 s; turn the model or render a side view to see depth.

- `tip` is the hand joint's node index; `mid` and `root` default to its parent and
  grandparent (forearm, upper arm).
- The target and pole read a joint of the **same model** (`model` is the Model3D's own item
  ID); a model's own constraints never form a cycle with themselves. Because they follow
  the chest, the hand stays on it when the model moves or turns and when the spine bends
  (a forward lean carries the hand with the chest; a target on the mesh node `Body` would
  stay put and let the chest swallow the hand).
- With `offsetSpace: "target"` the offset is in pixels along the joint's axes in the Scene3D
  basis; a template's spine joints share the character's: +X its left, −Y up, −Z its front.
  At `pixelsPerMeter` 100, `[0,5,-42]` is 5 cm below `spine.002` (2.1 m up) and 0.42 m
  forward, just in front of the chest, whose front is 0.34 m forward; the hand extends
  from the wrist across the left chest.
- IK places the wrist, not the palm. `keepTipRotation` preserves the played hand
  orientation; it does not aim the palm at the chest. The appended `copyRotation`
  runs after IK, preserving the solved wrist origin. With both spaces `world`, full
  hand rotation is chest rotation × EulerXYZ(`rotationOffset`) (degrees).
  `[0,0,-90]` is an explicit starting calibration, **not a universal palm alignment**:
  calibrate the XYZ offset once for this asset's hand axes in front and side views,
  then retain it as the chest turns. Set the IK target clearance for the actual hand
  and chest geometry; a correct wrist position alone does not prevent intersections.
  The script keys operation 33 with exactly the IK times, values and easing
  (0 → 1 → 1 → 0 at 0, 1000, 1800, 2800 ms).
- The pole sets the side the elbow points to: `[-100,50,-20]` is out to the character's
  right at elbow height. Without a pole the arm bends in its rest plane.
- `influence` 0 leaves the rest pose exactly; keys on the constraint `id` (30) blend to the
  solved pose and back.
- `project check` reports `tip`/`mid`/`root` indices the model lacks and, as
  `unknown_model_node`, a target or pole key the model lacks. `project apply` accepts both
  (edits do not load assets) and the render would leave the arm at rest, so run the check.

## 9. HDRI background and illumination

Use one imported HDR environment for visible background and sampled world lighting (**box first**).

```json
[
  {"type":"setFxScene3DWorld","compositionId":"main","layerId":1,"world":{"id":2,"background":{"type":"image","assetId":"studio","rotation":90},"light":{"source":{"type":"image","assetId":"studio","rotation":90},"intensity":1,"integration":"sampled"}}}
]
```

First run `tsrct project import-asset --project scene.tsrct --file studio.hdr --asset-id studio --kind image`.
Check both the environment background and its effect on the box; background rotation
and light-source rotation are independent, so set both when rotating the entire world.

## 10. Transparent overlay and ProRes 4444

Keep world illumination but remove the world background for compositing (**box first**).

```json
[
  {"type":"setFxScene3DWorld","compositionId":"main","layerId":1,"world":{"id":2,"light":{"source":{"type":"color","color":[1,1,1,1]},"intensity":0.2,"integration":"sampled"}}}
]
```

Check transparency outside the box in the PNG's alpha channel, not just a black viewer backdrop;
remove any separate opaque composition background too. For delivery, use ProRes 4444 MOV:

```sh
tsrct export --project scene.tsrct --output overlay.mov --format prores --fx-solo main:1 --fps 30
```

This is an export command, not an export verification result; check the delivered alpha
in your editor. A whole-project export composites onto the black canvas;
`--fx-solo` keeps the layer's alpha. MP4 is not the transparent-overlay format.

## 11. Fog with a spotlight beam

Scatter a downward spotlight through a bounded volume (**box first**).

```json
[
  {"type":"setFxScene3DWorld","compositionId":"main","layerId":1,"world":{"id":2,"background":{"type":"color","color":[0.01,0.01,0.02,1]},"light":{"source":{"type":"color","color":[1,1,1,1]},"intensity":0.02,"integration":"sampled"}}},
  {"type":"updateFxScene3DLayer","compositionId":"main","layerId":1,"item":{"type":"Light3D","id":4,"parentId":null,"name":"Beam","transform":{"position":[-180,-350,-100],"relationships":{"constraints":[{"type":"aim","id":82,"target":{"id":83,"target":{"type":"world"},"offset":[0,80,0],"offsetSpace":"local"},"up":[0,1,0],"upSpace":"world","forwardAxis":"positiveZ","influence":1}]}},"emitter":{"type":"spot","power":300,"coneAngle":30,"coneFeather":0.2,"sourceRadius":2}}},
  {"type":"addFxScene3DLayer","compositionId":"main","layerId":1,"item":{"type":"Volume3D","id":30,"parentId":null,"name":"Fog","transform":{"position":[0,-100,0]},"size":[900,800,900],"density":0.08,"scatteringColor":[0.8,0.9,1,1],"anisotropy":0.2}}
]
```

Check a visible beam and the box interrupting it, using the path tracer:

```sh
tsrct preview --project scene.tsrct --time 1 --output fog.png --renderer path-tracer --samples 16
```

With world lighting present, Volume3D requires `light.integration:"sampled"`;
a plain ambient environment is not a substitute. Density is per metre at the scene's
`pixelsPerMeter`; avoid hiding a scale mistake with an enormous density.

## 12. Light linking and a light-group preview

Restrict the sun to the box and preview its direct contribution (**box first**).

```json
[
  {"type":"setColorManagement","colorManagement":{"workingSpace":"acescct","outputTransform":"aces2.0","compositing":"wholeProgram"}},
  {"type":"setFxScene3DRenderSettings","compositionId":"main","layerId":1,"settings":{"id":97,"filmGate":null,"overscan":null,"lightGroups":[{"id":40,"name":"Key","exposure":0}],"lightCollections":[],"lightLinks":[{"lightId":4,"illuminatedObjects":{"type":"objects","items":[5]},"shadowCasters":{"type":"all"},"shadowReceivers":{"type":"all"}}],"outputs":[{"type":"directLightGroupRgb","id":41,"group":40}],"previewOutput":41}},
  {"type":"updateFxScene3DLayer","compositionId":"main","layerId":1,"item":{"type":"Light3D","id":4,"parentId":null,"name":"Grouped sun","transform":{"rotation":{"type":"euler","order":"XYZ","orientation":[0,0,0],"rotationX":-45,"rotationY":0,"rotationZ":0}},"emitter":{"type":"parallel","irradiance":3},"lightGroup":40}}
]
```

Check the box in the selected direct-light pass; add another object outside the selection
to check exclusion. All three link roles are explicit; illumination selection does not
implicitly select shadow casters or receivers.

A selected light-group preview requires a scene color domain: this uses ACES with
`wholeProgram` compositing, which changes color management for the whole
document, including 2D layers and grading; tell the user before switching it. Only `directLightGroupRgb` is selectable as a light-group
preview here; declaring `lightGroupRgb` or `indirectLightGroupRgb` does not make them
selectable. Set `previewOutput:null` to restore the ordinary beauty view.

## 13. IES point light

Shape a point light with an imported photometric distribution (**box first**).

```json
[
  {"type":"updateFxScene3DLayer","compositionId":"main","layerId":1,"item":{"type":"Light3D","id":4,"parentId":null,"name":"IES point","transform":{"position":[0,-200,-300],"relationships":{"constraints":[{"type":"aim","id":82,"target":{"id":83,"target":{"type":"world"},"offset":[0,0,0],"offsetSpace":"local"},"up":[0,1,0],"upSpace":"world","forwardAxis":"positiveZ","influence":1}]}},"emitter":{"type":"point","power":100,"sourceRadius":0,"iesProfile":"photometry"}}}
]
```

First run `tsrct project import-asset --project scene.tsrct --file lamp.ies --asset-id photometry --kind ies`.
Check the profile's directional falloff on a receiving surface, not just whether the light exists.
IES is supported on **point** emitters only; a spot/area emitter cannot own `iesProfile`.
The accepted import is LM-63-2002 Type C with `TILT=NONE`.

## 14. Scene3D shutter motion blur

Spin a thin blade during an explicit shutter interval.

```json
[
  {"type":"addFxScene3DFragment","compositionId":"main","layerId":1,"data":[{"type":"mesh","id":100,"name":"Geometry","geometry":{"type":"box","size":[260,20,30]},"regions":[{"key":"primary","name":"Primary"},{"key":"side","name":"Side"}]}],"items":[{"type":"Mesh3D","id":5,"parentId":null,"name":"Box","dataId":100,"packing":"whole","transform":{"position":[0,0,0]},"materialSlots":[{"id":150,"name":"Finish","binding":{"id":151,"inputs":{"baseColor":{"type":"constant","value":[0.2,0.5,0.8]},"roughness":{"type":"constant","value":0.4}}}}],"regionSlots":[{"region":"primary","slotId":150},{"region":"side","slotId":150}]}]},
  {"type":"setFxAnimator","compositionId":"main","target":{"type":"styleProperty","layerId":1,"itemId":5,"propertyName":"rotationZ"},"animator":{"type":"keyframes","enabled":true,"keyframes":[{"id":"rotationZ-start","layerTime":0,"value":{"type":"float","value":0},"easing":{"type":"linear"}},{"id":"rotationZ-end","layerTime":2500,"value":{"type":"float","value":7200},"easing":{"type":"linear"}}]},"dependencies":[],"layerRefBindings":[]},
  {"type":"setFxCompositionMotionBlur","compositionId":"main","settings":{"enabled":true,"shutterAngle":180,"shutterPhase":-90,"samplesPerFrame":8,"adaptiveSampleLimit":16}},
  {"type":"setFxLayerMotionBlur","compositionId":"main","layerId":1,"enabled":true}
]
```

The shutter lives at `composition.motionBlur`, not in the Scene3D render settings;
the ordinary Scene3D layer also needs `motionBlur:true`. `samplesPerFrame` controls
temporal integration, whereas CLI `--samples` controls path-tracer camera samples.

```sh
tsrct filmstrip --project scene.tsrct --timestamps-ms 500,1250,2000 --frame-rate 30 \
  --renderer path-tracer --samples 16 --output shutter.png
tsrct preview --project scene.tsrct --time 1.25 --renderer path-tracer --samples 16 --output shutter-frame.png
```

Check swept blade edges rather than a single sharp pose. Preview uses 30fps shutter
cadence. Filmstrip sample spacing is **not** a frame rate: without `--frame-rate 30`,
this path-traced filmstrip fails with “Scene3D shutter exposure requires valid explicit
output frame timing.” Use the intended delivery cadence, matching export `--fps`.

## 15. Animate an array count

Grow a row from one to five copies using a Group3D array.

```json
[
  {"type":"addFxScene3DFragment","compositionId":"main","layerId":1,"data":[{"type":"mesh","id":100,"name":"Geometry","geometry":{"type":"box","size":[60,60,60]},"regions":[{"key":"primary","name":"Primary"},{"key":"side","name":"Side"}]}],"items":[{"type":"Group3D","id":10,"parentId":null,"name":"Copies","transform":{},"array":{"type":"linear","id":11,"count":1,"offset":[90,0,0]}},{"type":"Mesh3D","id":5,"parentId":10,"name":"Box","dataId":100,"packing":"whole","transform":{"position":[-200,0,0]},"materialSlots":[{"id":150,"name":"Finish","binding":{"id":151,"inputs":{"baseColor":{"type":"constant","value":[0.2,0.5,0.8]},"roughness":{"type":"constant","value":0.4}}}}],"regionSlots":[{"region":"primary","slotId":150},{"region":"side","slotId":150}]}]},
  {"type":"setFxAnimator","compositionId":"main","target":{"type":"styleProperty","layerId":1,"itemId":11,"propertyName":"count"},"animator":{"type":"keyframes","enabled":true,"keyframes":[{"id":"count-start","layerTime":0,"value":{"type":"float","value":1},"easing":{"type":"linear"}},{"id":"count-end","layerTime":2500,"value":{"type":"float","value":5},"easing":{"type":"linear"}}]},"dependencies":[],"layerRefBindings":[]}
]
```

Check one, three and five boxes across the filmstrip; count is stepped to an integer.
The array belongs to the group and the source mesh is its child, with the parent
listed first; animate the array's ID 11, not the group's ID 10.

## 16. Bevel then subdivide

Round a box by evaluating an ordered modifier stack.

```json
[
  {"type":"addFxScene3DFragment","compositionId":"main","layerId":1,"data":[{"type":"mesh","id":100,"name":"Geometry","geometry":{"type":"box","size":[180,180,180]},"regions":[{"key":"primary","name":"Primary"},{"key":"side","name":"Side"}]}],"items":[{"type":"Mesh3D","id":5,"parentId":null,"name":"Box","dataId":100,"packing":"whole","transform":{"position":[0,0,0]},"materialSlots":[{"id":150,"name":"Finish","binding":{"id":151,"inputs":{"baseColor":{"type":"constant","value":[0.2,0.5,0.8]},"roughness":{"type":"constant","value":0.4}}}}],"regionSlots":[{"region":"primary","slotId":150},{"region":"side","slotId":150}],"modifiers":[{"type":"bevel","id":30,"width":15,"segments":3,"profile":0.5,"limitAngle":30},{"type":"smoothSubdivide","id":31,"levels":2,"creaseAngle":180}]}]}
]
```

Check rounded corners and narrow edge highlights; reversing modifier order is not equivalent.
The modifier records live on Mesh3D, not on its shared geometry Data.

## 17. Shrinkwrap a decal

Subdivide an orange patch and project it onto a sphere.

```json
[
  {"type":"addFxScene3DFragment","compositionId":"main","layerId":1,"data":[{"type":"mesh","id":100,"name":"Geometry","geometry":{"type":"sphere","radius":120},"regions":[{"key":"primary","name":"Primary"},{"key":"side","name":"Side"}]},{"type":"mesh","id":101,"name":"Geometry","geometry":{"type":"plane","size":[140,140]},"regions":[{"key":"primary","name":"Primary"},{"key":"side","name":"Side"}]}],"items":[{"type":"Mesh3D","id":5,"parentId":null,"name":"Target sphere","dataId":100,"packing":"whole","transform":{"position":[0,0,0]},"materialSlots":[{"id":150,"name":"Finish","binding":{"id":151,"inputs":{"baseColor":{"type":"constant","value":[0.2,0.5,0.8]},"roughness":{"type":"constant","value":0.4}}}}],"regionSlots":[{"region":"primary","slotId":150},{"region":"side","slotId":150}]},{"type":"Mesh3D","id":6,"parentId":null,"name":"Decal","dataId":101,"packing":"whole","transform":{"position":[0,0,-130]},"materialSlots":[{"id":160,"name":"Finish","binding":{"id":161,"inputs":{"baseColor":{"type":"constant","value":[1,0.25,0.04]},"roughness":{"type":"constant","value":0.4}}}}],"regionSlots":[{"region":"primary","slotId":160},{"region":"side","slotId":160}],"modifiers":[{"type":"subdivide","id":30,"levels":4},{"type":"shrinkwrap","id":31,"target":5,"wrapMethod":"nearestSurfacePoint","wrapMode":"aboveSurface","offset":1.3,"positiveDirection":true,"cullFace":"off"}]}]}
]
```

Check the orange patch curving around the blue sphere without z-fighting.
List target 5 before decal 6, subdivide before shrinkwrap, and use a small positive
surface offset; a coarse un-subdivided patch cannot follow the curvature.

## 18. Curve3D, FollowPath and aim

Move a box along a shared curve while aiming it at a fixed point.

```json
[
  {"type":"addFxScene3DFragment","compositionId":"main","layerId":1,"data":[{"type":"curve","id":200,"name":"Route","curve":{"vertices":[[-180,-80,-100],[180,80,-100]],"inTangents":[[0,0,0],[0,0,0]],"outTangents":[[0,0,0],[0,0,0]],"closed":false}},{"type":"mesh","id":100,"name":"Geometry","geometry":{"type":"box","size":[70,50,110]},"regions":[{"key":"primary","name":"Primary"},{"key":"side","name":"Side"}]}],"items":[{"type":"Curve3D","id":20,"parentId":null,"name":"Route","dataId":200,"transform":{}},{"type":"Mesh3D","id":5,"parentId":null,"name":"Box","dataId":100,"packing":"whole","transform":{"position":[0,0,0],"relationships":{"constraints":[{"type":"followPath","id":30,"curve":{"id":31,"target":{"type":"item","item":20},"offset":[0,0,0],"offsetSpace":"local"},"metric":"localArcLength","positionMode":"replace","boundary":"clamp","forwardAxis":"positiveZ","frame":{"type":"worldUp"},"up":[0,1,0],"influence":1,"orient":false,"progress":0},{"type":"aim","id":32,"target":{"id":33,"target":{"type":"world"},"offset":[0,0,200],"offsetSpace":"local"},"up":[0,1,0],"upSpace":"world","forwardAxis":"positiveZ","influence":1}]}},"materialSlots":[{"id":150,"name":"Finish","binding":{"id":151,"inputs":{"baseColor":{"type":"constant","value":[0.2,0.5,0.8]},"roughness":{"type":"constant","value":0.4}}}}],"regionSlots":[{"region":"primary","slotId":150},{"region":"side","slotId":150}]}]},
  {"type":"setFxAnimator","compositionId":"main","target":{"type":"styleProperty","layerId":1,"itemId":30,"propertyName":"progress"},"animator":{"type":"keyframes","enabled":true,"keyframes":[{"id":"progress-start","layerTime":0,"value":{"type":"float","value":0},"easing":{"type":"linear"}},{"id":"progress-end","layerTime":2500,"value":{"type":"float","value":1},"easing":{"type":"linear"}}]},"dependencies":[],"layerRefBindings":[]}
]
```

Check travel from upper-left to lower-right with a changing aim toward `[0,0,200]`.
Curve3D itself is nonrendering; its `dataId` owns the spline. FollowPath runs before
aim in this stack, and progress animation addresses constraint ID 30.

## 19. Glow on the rendered Scene3D layer

Add a screen-space glow to the Scene3D result (**box first**).

```json
[
  {"type":"addFxLayerEffect","compositionId":"main","layerId":1,"effectId":50,"effect":{"type":"glow","glowThreshold":35,"glowRadius":30,"glowIntensity":1.5}}
]
```

Check a halo around bright box edges; lower the threshold if the source is too dim.
The effect belongs to ordinary composition layer 1, not to a Mesh3D child;
this is post-processing, not a light that illuminates other 3D objects.

## 20. Exposure

Set a static view exposure and animate the camera exposure (**box first**).

```json
[
  {"type":"setFxPropertyValue","compositionId":"main","target":{"type":"styleProperty","layerId":1,"itemId":9,"propertyName":"exposure"},"value":{"type":"float","value":0.5}},
  {"type":"setFxAnimator","compositionId":"main","target":{"type":"styleProperty","layerId":1,"itemId":3,"propertyName":"exposure"},"animator":{"type":"keyframes","enabled":true,"keyframes":[{"id":"exposure-start","layerTime":0,"value":{"type":"float","value":0},"easing":{"type":"linear"}},{"id":"exposure-end","layerTime":2500,"value":{"type":"float","value":1},"easing":{"type":"linear"}}]},"dependencies":[],"layerRefBindings":[]}
]
```

Check increasing brightness while the box stays in place; camera and view exposure add in stops.
The view (ID 9 here) is the scene's own exposure; the camera's travels with that camera.

## 21. Clear product glass with a refraction target

Make a clear solid glass sphere against a checker backdrop, with a ground to anchor it.
Start after `base.json` on the 640×480 canvas described above; save as `glass.json`.

```json
[
  {"type":"setFxScene3DWorld","compositionId":"main","layerId":1,"world":{"id":2,"background":{"type":"color","color":[0.08,0.08,0.08,1]},"light":{"source":{"type":"color","color":[1,1,1,1]},"intensity":0.35,"integration":"sampled"}}},
  {"type":"addFxScene3DFragment","compositionId":"main","layerId":1,"data":[{"type":"mesh","id":105,"name":"Glass geometry","geometry":{"type":"sphere","radius":120},"regions":[{"key":"primary","name":"Primary"},{"key":"side","name":"Side"}]},{"type":"mesh","id":106,"name":"Backdrop geometry","geometry":{"type":"plane","size":[1000,700]},"regions":[{"key":"primary","name":"Primary"},{"key":"side","name":"Side"}]},{"type":"mesh","id":107,"name":"Ground geometry","geometry":{"type":"box","size":[1000,20,900]},"regions":[{"key":"primary","name":"Primary"},{"key":"side","name":"Side"}]}],"items":[{"type":"Mesh3D","id":5,"parentId":null,"name":"Glass","dataId":105,"packing":"whole","transform":{"position":[0,0,0]},"materialSlots":[{"id":160,"name":"Clear glass","binding":{"id":161,"transmissionMedium":{"type":"volume"},"volumeMode":"solid","inputs":{"baseColor":{"type":"constant","value":[1,1,1]},"metallic":{"type":"constant","value":0},"roughness":{"type":"constant","value":0.02},"transmission":{"type":"constant","value":1},"ior":{"type":"constant","value":1.5},"thickness":{"type":"constant","value":0},"attenuationColor":{"type":"constant","value":[1,1,1]},"attenuationDistance":{"type":"constant","value":1}}}}],"regionSlots":[{"region":"primary","slotId":160},{"region":"side","slotId":160}]},{"type":"Mesh3D","id":6,"parentId":null,"name":"Checker backdrop","dataId":106,"packing":"whole","transform":{"position":[0,0,240]},"materialSlots":[{"id":162,"name":"Checker","binding":{"id":163,"unlit":true,"doubleSided":true,"inputs":{"baseColor":{"type":"texture","factor":[1,1,1],"sample":{"texture":{"source":{"type":"procedural","texture":{"size":[512,512],"generator":{"type":"checker","cellSize":[0.125,0.125],"offset":[0,0]}}}},"interpretation":{"type":"color"},"selection":{"type":"rgb"}}},"roughness":{"type":"constant","value":1}}}}],"regionSlots":[{"region":"primary","slotId":162},{"region":"side","slotId":162}]},{"type":"Mesh3D","id":7,"parentId":null,"name":"Ground","dataId":107,"packing":"whole","transform":{"position":[0,130,0]},"materialSlots":[{"id":164,"name":"Ground","binding":{"id":165,"inputs":{"baseColor":{"type":"constant","value":[0.3,0.3,0.3]},"roughness":{"type":"constant","value":0.3}}}}],"regionSlots":[{"region":"primary","slotId":164},{"region":"side","slotId":164}]}]},
  {"type":"makeFxScene3DMeshEditable","compositionId":"main","layerId":1,"itemId":5,"newDataId":200},
  {"type":"updateFxScene3DLight","compositionId":"main","layerId":1,"itemId":4,"changes":{"castsShadows":true}}
]
```

```sh
tsrct project apply --project scene.tsrct --actions glass.json &&
  tsrct preview --project scene.tsrct --time 1 --output glass.png --renderer path-tracer --samples 16 --caustics
```

Check a crisp, strongly warped checker inside the sphere, reflective rim and ground
contact. This is a solid glass test object, not a hollow bottle or a glass of water.
`--caustics` adds the bright spot of sunlight that the sphere focuses onto the
ground in or beside its shadow. The last action turns on the base sun's shadows:
a light without `castsShadows` sends no caustic photons and casts no shadow.
The checker is inside Scene3D so rays can refract it; its unlit, double-sided finish
keeps the contrast readable. Keep the base sun: it supplies sharp highlights, while
the sampled white world fills reflections and the ground.
The checker's `cellSize` is in mapped UV units, where one texture tile runs 0..1, not
pixels: `[0.125,0.125]` gives 8×8 cells, and a cell larger than the tile, such as
`[64,64]`, paints the whole surface one flat colour. `size` is the generated texture's
resolution in pixels.

- `transmission:1` removes the diffuse share; `metallic:0` keeps dielectric transmission.
  White `baseColor` and `attenuationColor` keep the glass neutral rather than gray or tinted.
- `roughness:0.02` keeps transmitted detail sharp; `ior:1.5` gives visible bending
  and reflective edges. Leave alpha coverage opaque: transmission is not opacity.
- Make Editable supplies a closed polygon boundary for `volumeMode:"solid"`;
  its actual entry/exit geometry determines the optical path. `thickness:0` here
  is not a zero-thickness wall. At `pixelsPerMeter:100`, the radius is 1.2 metres.
  `attenuationDistance:1` is metres; white attenuation adds no absorption.
- Sheet/slab transport is a different model: `thickness` is camera-path thickness,
  while `transmissionThickness` is Sheet-only light-path thickness, both in metres.
  Omit `transmissionThickness` on this Volume material; a nonzero value rejects.
  The tested primitive/slab alternatives did not produce the solid's strong checker bending.

Avoid these observed failure modes:

- `roughness:0.4` blurred away the checker and looked frosted gray; `transmission:0.5`
  left a bright milky diffuse body even with low roughness.
- Gray `baseColor:[0.2,0.2,0.2]` darkened the transmitted pattern; neutral glass did
  not need a gray tint. Colored attenuation also visibly tinted the solid.
- `ior:1` nearly erased the rim and transmitted the pattern almost unchanged;
  a plain dark backdrop likewise gave much weaker evidence of refraction than the checker.

## 22. Stop on rejected edits

Do not render an old document after a rejected batch: `project apply` exits non-zero.

```sh
#!/bin/sh
set -eu
tsrct project apply --project scene.tsrct --actions recipe.json
tsrct preview --project scene.tsrct --time 1 --output check.png
```

Check the apply result before trusting the image; with `set -e` (or `&&`), a failed
apply prevents the preview from running. Its `changes` lists what the batch added,
removed and edited, with the edited values. Neither it nor `project inspect` shows
evaluated poses, so judge results from renders.

## 23. Automatic UVs for texture painting

Give an editable Mesh3D (here item 5) a packed, low-distortion UV layout in one
call, check it with the dry run's numbers, and adjust only what they flag.

```sh
#!/bin/sh
set -eu
cat > uv.json <<'JSON'
[{"type":"editFxScene3DMesh","compositionId":"main","layerId":1,"itemId":5,"dataEditMode":"shared","operation":{"type":"autoUnwrapUvs"}}]
JSON
tsrct project apply --project scene.tsrct --actions uv.json --dry-run > uv-dry-run.json
tsrct project apply --project scene.tsrct --actions uv.json
tsrct evaluate --project scene.tsrct --report scene3d.topology > topology.json
```

`autoUnwrapUvs` keeps existing seams and charts the parts no seam shapes
(closed parts, and open parts without any seam) along Smart UV Project charts;
on a mesh without seams that is Blender's Smart UV Project, Seams from Islands
chain (`"seams":"smart"` replaces the seams everywhere). It unwraps with
`angleBased` and `fillHoles`, and packs exact shapes with any rotation and
`padding` 0.004 (about 4 texels at 1024). Read `meshEdits[].uv` in the dry run
(`before`, `after`, `seamsAdded`, `unwrap.fallbacks`, `pack.rotations`) and
the dry run's `warnings`: they name, by lowest face, every island that fell
back, folds (flipped faces) or overlaps itself or another island. Dry-run
every unwrap; `project apply` prints the same lines in its `warnings`, so
read them there too when a batch unwraps without a dry run.

| `after` reads | Then |
| --- | --- |
| `overlappingIslands` 0, `outOfBounds` 0, `minGap` at least the padding | The layout is safe to paint. |
| A warning names islands with faces "with no area in 3D" (the island's `degenerateFaces`) | Those faces are degenerate (the topology report lists them as `degenerate` `faceDiagnostics`); an applied `bevel` can leave them, in Blender too. No seam or `angleLimit` lays them out. Run `mergeByDistance` (a small `distance`, such as 0.01) and `dissolveDegenerate` on the mesh, then unwrap again. Better: after applying a bevel, check the topology report for `degenerate` faces and dissolve them before the first unwrap. |
| `flippedFaces` or `selfOverlappingIslands` above 0 | Check the mesh first: a folded face (on a retopologized mesh, from before the current `retopologize`) overlaps whatever the unwrap does; retopologize again or fix it. Otherwise add seams across the named islands (`markSeams`) or use `"method":"minimumStretch"`. On hard-surface meshes (a beveled, subdivided can) Smart UV Project charts can have a narrow notch at rounded corners whose sides overlap once flattened, in Blender too; a lower `angleLimit` rarely removes it, a seam across the notch does. |
| `unwrap.fallbacks` lists islands | Those islands were laid out conformally; check them for folded or degenerate faces as above. |
| `stretch.mean` above about 1.05, or `areaDistortion.mean` above about 1.2 | `"method":"minimumStretch"` evens texel size (angles bend more). Lowering `angleLimit` gives flatter charts but many more islands, each a visible seam in baked maps: on a sculpted 3,120-quad head the default gave 17 islands, 50 gave 42, and 15 gave 318. Stay at 50 or above on organic meshes. |
| `islands` far more than wanted | Raise `angleLimit` (fewer, more curved charts), or mark your own seams and keep them. |
| `coverage` low | Lower `pack.padding`; keep `shape` `exact` and `rotate` `any`. |
| Text or directional detail must stay upright | `"pack":{"rotate":"none"}`. `cardinal` and `any` may turn an island sideways or upside down; `pack.rotations` lists each turn. Turning an island back with `transformUvIslands` restores its orientation but can make it overlap its neighbors or leave the square, so pack with `none` instead. |
| Several meshes must share one texel density | Give each the same `"pixelsPerUv"`; `PackDoesNotFit` means choose a larger value or another `pack.tile`. |

Then render with a checker or grid texture on `baseColor` to confirm visually.

## 24. Sculpt a stylized head from a blockout

Sculpt a recognisable cartoon head (brows, eyes with lids, nose, lips, chin,
cheeks and ears) from a sphere the way a Blender artist would: block out the
proportions first, place features on fixed landmarks, work from large forms to
small ones, and judge each batch in clay views. Apply the four batches in order
after `base.json`, rendering the clay check after each. For a low-poly mesh to
bake or animate, then build the
[copy with eye and mouth openings](#low-poly-copy-with-eye-and-mouth-openings).

All coordinates are mesh-local pixels: the head is 200 tall, Y points down
(top at -100, chin near +95) and the face looks toward -Z. These are the
landmarks every later stroke uses; change the head and you move them together:

| Landmark | Y | Placement |
| --- | --- | --- |
| Brow ridge | -14 | an arc over each eye |
| Eye line | 8 | at about half the head's height; eye centres at X = ±30, one eye width apart |
| Ears | -8 to 38 | between the brow and the nose base, behind the jaw's middle (Z around +10) |
| Nose base | 40 | 40% of the way from the eye line to the chin |
| Mouth line | 60 | about 42% of the way from the nose base to the chin |
| Chin | 88 | |

**Blockout.** Make the sphere editable, then turn it into an egg (narrower
than tall, shallower than wide). 256 × 192 segments give edges about 2.5 px
long, fine enough for a 4 px brush; the mesh adds about 9 MB to the project
(the dry run reports `storedBytes`).

```json
[
  {"type":"addFxScene3DFragment","compositionId":"main","layerId":1,"data":[{"type":"mesh","id":100,"name":"Head","geometry":{"type":"sphere","radius":100,"segments":256,"rings":192},"regions":[{"key":"primary","name":"Primary"},{"key":"side","name":"Side"}]}],"items":[{"type":"Mesh3D","id":5,"parentId":null,"name":"Head","dataId":100,"packing":"whole","transform":{"position":[0,0,0]},"materialSlots":[{"id":150,"name":"Clay","binding":{"id":151,"inputs":{"baseColor":{"type":"constant","value":[0.8,0.62,0.52]},"roughness":{"type":"constant","value":0.6}}}}],"regionSlots":[{"region":"primary","slotId":150},{"region":"side","slotId":150}]}]},
  {"type":"makeFxScene3DMeshEditable","compositionId":"main","layerId":1,"itemId":5,"newDataId":200},
  {"type":"editFxScene3DMesh","compositionId":"main","layerId":1,"itemId":5,"dataEditMode":"shared","operation":{"type":"scale","factor":[0.82,1,0.92],"pivot":[0,0,0],"selection":{"within":{"type":"all"}}}}
]
```

**Large forms.** Narrow the jaw with a proportional scale of the lower head
(Blender's Proportional Editing, `smooth` falloff), flatten the face plane,
and push the chin forward and down. Large radii only: a small brush at this
stage makes lumps that every later stroke has to work around.

```json
[
  {"type":"editFxScene3DMesh","compositionId":"main","layerId":1,"itemId":5,"dataEditMode":"shared","operation":{"type":"scale","factor":[0.86,1,0.94],"pivot":[0,95,-10],"selection":{"within":{"type":"halfSpace","point":[0,75,0],"normal":[0,1,0]}},"proportional":{"radius":90}}},
  {"type":"editFxScene3DMesh","compositionId":"main","layerId":1,"itemId":5,"dataEditMode":"shared","operation":{"type":"sculpt","samples":[
    {"brush":"flatten","center":[0,10,-90],"radius":75,"strength":0.6,"direction":[0,0,-1]},
    {"brush":"grab","center":[0,88,-45],"radius":50,"direction":[0,6,-8]}
  ]}}
]
```

**Features, mirrored.** Both operations use `symmetry` `x`, so every sample is
placed once, on the +X side. The first digs each eye socket and raises a
rounded eyeball in it (the second `draw` with a smaller radius), lays a brow
over it, rounds the cheek, adds a nose wing and a nostril, and lifts the ear
area. The second adds the upper and lower lids, cuts the lid line with a
negative `draw`, relaxes it with a `smooth` stroke whose `falloffShape` is
`surface` (so it does not drag the eyeball across the fold), then draws the
ear as a C-shaped rim (helix and lobe) opening toward the face, with
`pressure` tapering its ends, and sinks the bowl inside it.

```json
[
  {"type":"editFxScene3DMesh","compositionId":"main","layerId":1,"itemId":5,"dataEditMode":"shared","operation":{"type":"sculpt","symmetry":["x"],"samples":[
    {"brush":"draw","center":[30,8,-83],"radius":24,"strength":-9,"direction":[0,0,-1]},
    {"brush":"draw","center":[30,8,-76],"radius":16,"strength":8,"direction":[0,0,-1]},
    {"brush":"draw","radius":9,"strength":2.5,"stroke":{"points":[[12,-12,-88],[30,-16,-86],[48,-10,-80]],"projectToSurface":true}},
    {"brush":"clay","center":[44,36,-71],"radius":24,"strength":0.4},
    {"brush":"blob","center":[10,38,-84],"radius":6,"strength":0.4},
    {"brush":"draw","center":[6,42,-88],"radius":3.5,"strength":-2,"direction":[0,-0.6,0.8]},
    {"brush":"grab","center":[80,15,10],"radius":24,"direction":[6,0,4]}
  ]}},
  {"type":"editFxScene3DMesh","compositionId":"main","layerId":1,"itemId":5,"dataEditMode":"shared","operation":{"type":"sculpt","symmetry":["x"],"samples":[
    {"brush":"draw","radius":6,"strength":2,"stroke":{"points":[[16,3,-82],[30,-4,-84],[44,3,-80]],"projectToSurface":true}},
    {"brush":"draw","radius":5,"strength":1,"stroke":{"points":[[18,17,-82],[30,21,-83],[42,16,-80]],"projectToSurface":true}},
    {"brush":"draw","radius":5,"strength":-1,"stroke":{"points":[[17,6,-82],[30,0,-86],[43,6,-80]],"projectToSurface":true}},
    {"brush":"smooth","radius":5,"strength":0.5,"iterations":2,"falloffShape":"surface","stroke":{"points":[[17,4,-82],[30,-2,-86],[43,4,-80]],"projectToSurface":true}},
    {"brush":"draw","radius":7,"strength":7,"stroke":{"points":[[100,-6,4],[100,-8,12],[100,0,20],[100,15,23],[100,30,19],[100,38,10],[100,36,4]],"projectToSurface":true,"pressure":[0.4,1,1,1,1,1,0.6]}},
    {"brush":"draw","center":[88,15,10],"radius":8,"strength":-2},
    {"brush":"smooth","center":[88,15,12],"radius":24,"strength":0.25,"iterations":2}
  ]}}
]
```

**Centerline features.** Samples that cross X = 0 go in an operation without
`symmetry`: a dab centred on the mirror plane would apply twice. Pull the nose
mass forward, draw the bridge and a round tip, build the upper and lower lips
as two strokes, cut the mouth line between them and add the chin. Finally
relax each lip with a `surface` `smooth` stroke, which measures along the
surface and so leaves the other lip across the mouth line alone (with the
default `sphere` falloff the brush reaches across it).

```json
[
  {"type":"editFxScene3DMesh","compositionId":"main","layerId":1,"itemId":5,"dataEditMode":"shared","operation":{"type":"sculpt","samples":[
    {"brush":"grab","center":[0,30,-84.5],"radius":20,"direction":[0,0,-10]},
    {"brush":"draw","radius":6,"strength":2,"stroke":{"points":[[0,6,-86],[0,30,-94]],"projectToSurface":true}},
    {"brush":"blob","center":[0,36,-94],"radius":9,"strength":0.5},
    {"brush":"draw","radius":6,"strength":1.5,"stroke":{"points":[[-20,57,-70],[0,55,-76],[20,57,-70]],"projectToSurface":true}},
    {"brush":"draw","radius":7,"strength":2,"stroke":{"points":[[-15,65,-69],[0,66,-72],[15,65,-69]],"projectToSurface":true}},
    {"brush":"draw","radius":4,"strength":-2,"stroke":{"points":[[-22,61,-68],[0,60,-76],[22,61,-68]],"projectToSurface":true}},
    {"brush":"blob","center":[0,88,-58],"radius":16,"strength":0.4},
    {"brush":"smooth","radius":6,"strength":0.4,"falloffShape":"surface","stroke":{"points":[[-18,56,-70],[0,55,-77],[18,56,-70]],"projectToSurface":true}},
    {"brush":"smooth","radius":6,"strength":0.4,"falloffShape":"surface","stroke":{"points":[[-14,65,-70],[0,66,-74],[14,65,-70]],"projectToSurface":true}}
  ]}}
]
```

```sh
tsrct preview --project scene.tsrct --time 1 --output .tesseract-work/head.png \
  --clay scene3d:main:1/5
tsrct preview --project scene.tsrct --time 1 --output .tesseract-work/head-normals.png \
  --clay scene3d:main:1/5 --views front,side --surface normals
tsrct evaluate --project scene.tsrct --time-ms 1000 --report scene3d.mesh \
  --target scene3d:main:1/5
```

Check in the clay views that the front reads as a face at a glance (eye line
at the middle, nose and mouth in the lower half, ears level with the eyes and
nose), that the side shows the brow, nose, lips and chin in profile and an ear
behind the jaw, and that both halves match. Small hard shadows in clay views
step along the mesh rows; the `normals` view shows whether a line is really
jagged. `surfaceIntersections` in `scene3d.mesh` should be empty.

Lessons from building this recipe:

- A line brush only one or two edges wide (here a radius under about 5 px)
  leaves a fold that steps along the mesh rows, most visibly with `crease`.
  Use a radius of two or three edges or more, relax the line with a `smooth`
  stroke, or add detail first (subdivide, or the sample's `dyntopo`).
- Put stroke points on or just outside the surface and set `projectToSurface`,
  so the dabs follow the current shape; a path left at an old depth reaches less
  of the surface.
- Sockets and eyeballs: dig with a wide negative `draw`, then raise the ball
  with a narrower positive one. Lips and lids: build each as its own stroke
  before cutting the line between them.
- Use `falloffShape: "surface"` (or `automaskTopology` for separate pieces such
  as a joined eyeball) wherever two surfaces sit close but must move apart:
  closed lips, lids against the eyeball, the ear against the head.
- Build the low-poly copy as in
  [the next section](#low-poly-copy-with-eye-and-mouth-openings), then unwrap it
  as in [recipe 23](#23-automatic-uvs-for-texture-painting) and bake the
  sculpt onto it as in the [normal bake](scene3d-normal-bake.md).
- When you light the finished head, a sun without a size casts sharp wedges
  of shadow from the nose and brows. They are correct; soften them with the
  light's size instead of turning shadows off (see
  [soften hard shadows](scene3d-basics.md#soften-hard-shadows)).

### Low-poly copy with eye and mouth openings

A head that will be baked and animated needs a low-poly mesh with even quads
and open eyes and mouth, as a Blender artist draws it, so separate eyeballs
and a mouth bag can sit behind the openings. Cut the openings from a copy of
the sculpt, then let `retopologize` lay quads over it: with `preserveBoundary`
the new quads end on each opening's outline, and `symmetry` makes the two
halves mirror images. The sculpt (item 5) is only read; every edit goes to a
new Mesh3D, item 6, which starts as a second user of the sculpt's Data 200.
Its first edit copies that Data (`singleUser`, new Data 300), so the sculpt
stays the reference. Clearing the copy's UVs first stops `retopologize` from
turning the quads that would cross the sphere's UV seams into triangles; the
low mesh gets new UVs later. `deleteFaces` removes the faces inside spheres
placed on the landmarks: the eyes on the eye line at X = ±30, the mouth on the
mouth line. Apply this batch after the sculpt batches.

```json
[
  {"type":"addFxScene3DLayer","compositionId":"main","layerId":1,"item":{"type":"Mesh3D","id":6,"parentId":null,"name":"Head low","dataId":200,"packing":"whole","transform":{"position":[0,0,0]},"materialSlots":[{"id":160,"name":"Clay","binding":{"id":161,"inputs":{"baseColor":{"type":"constant","value":[0.8,0.62,0.52]},"roughness":{"type":"constant","value":0.6}}}}],"regionSlots":[{"region":"primary","slotId":160},{"region":"side","slotId":160}]}},
  {"type":"editFxScene3DMesh","compositionId":"main","layerId":1,"itemId":6,"dataEditMode":"singleUser","newDataId":300,"operation":{"type":"clearCornerUvs","uvSet":"uv0"}},
  {"type":"editFxScene3DMesh","compositionId":"main","layerId":1,"itemId":6,"dataEditMode":"shared","operation":{"type":"deleteFaces","within":{"type":"union","volumes":[{"type":"sphere","center":[25,8,-82],"radius":12},{"type":"sphere","center":[35,8,-81],"radius":12},{"type":"sphere","center":[-25,8,-82],"radius":12},{"type":"sphere","center":[-35,8,-81],"radius":12},{"type":"sphere","center":[0,61,-75],"radius":14},{"type":"sphere","center":[14,61,-71],"radius":13},{"type":"sphere","center":[-14,61,-71],"radius":13},{"type":"sphere","center":[22,61,-66],"radius":9},{"type":"sphere","center":[-22,61,-66],"radius":9}]}}},
  {"type":"editFxScene3DMesh","compositionId":"main","layerId":1,"itemId":6,"dataEditMode":"shared","operation":{"type":"retopologize","targetFaces":3000,"preserveBoundary":true,"symmetry":["x"]}}
]
```

Check the low mesh, not the sculpt:

```sh
tsrct preview --project scene.tsrct --time 1 --output .tesseract-work/head-low.png \
  --clay scene3d:main:1/6 --wireframe
tsrct evaluate --project scene.tsrct --report scene3d.topology \
  --report-arg scene3d.topology:reference=5 --target scene3d:main:1/6
```

In the front tile of the wireframe, the even quads of `retopologize` should
run up to the two eye openings and the mouth opening without fans. In the
report, expect 3,003 faces (2 of them not quads), three `boundaryLoops` (32
vertices around the mouth, 16 around each eye), no `flippedFaces` against the
sculpt, an empty `facesToFlip` and a reference `distance.max` of about 3.3 px
(the dry run's `retopology.maxDeviation` is 3.4 px). Count the
`boundaryLoops`: if two openings touch, they merge into one loop, and an
opening the cut splits shows up as two; move or resize the spheres until there
are exactly three.

To adapt the step to another head, move the spheres with its landmarks. To
add edge loops around an opening, select it by volume instead of by index (for
example `{"within":{"type":"sphere",...}}`), so the batch keeps working when
`retopologize` lays out a different number of faces.

Lessons from building this step:

- Cut the openings before `retopologize` and set `preserveBoundary`, rather
  than cutting the retopologized quads: the cut follows the quads, so its
  outlines step and an eye can split into two holes that touch at one vertex.
- Do not hard-code face or vertex indices from `retopologize`'s output: they
  change whenever its layout does.
