# Armature authoring

An `Armature3D` item is a scene-local skeleton that final renders do not draw: named Blender-style bones in `armature` Data, posed through the same node controls, `poseStack` entries and joint constraints as a `Model3D`. Mesh3D items deform with it through their `armature` modifier, which skins vertex groups named after deform bones.

## Create

Create the Data and the item in one `addFxScene3DFragment`:

```json
{"type":"addFxScene3DFragment","compositionId":"main","layerId":1,
 "data":[{"type":"armature","id":500,"bones":[
   {"name":"root","head":[0,0,0],"tail":[0,-100,0]},
   {"name":"arm","parent":"root","head":[0,-100,0],"tail":[100,-100,0]}]}],
 "items":[{"type":"Armature3D","parentId":null,"id":501,"name":"Rig","dataId":500}]}
```

Bones are in the item's local Scene3D space (pixels, +Y down), the space of Mesh3D vertex positions. A parent precedes its children. `roll` is in radians about the bone's Y axis (default 0) and `deform` defaults to true. A bone's Y axis points from `head` to `tail`; X and Z are Blender's for the same bone, so `roll` is exactly Blender's roll (the frame is built in Blender's basis, where Scene3D up is +Z, and turned back). A bone pointing up with roll 0 has X along +X and Z toward the viewer (−Z).

## Edit bones

`editFxScene3DArmature` edits the bones of armature Data `dataId`, for every Armature3D using it, as one undo step. `operation` is one of:

- `{"type":"addBone","bone":{...}}` appends a bone; its parent must exist and its name must be new.
- `{"type":"updateBone","bone":"arm", ...}` patches optional `name`, `head`, `tail`, `roll` and `deform`.
- `{"type":"reparentBone","bone":"arm","parent":"root"}` reparents (`null` makes a root). When the new parent comes later, the bone and its descendants move to just after it. Parenting to the bone itself or a descendant is rejected. Rest endpoints do not move.
- `{"type":"removeBone","bone":"arm"}` removes a bone. It is rejected while the bone has children (reparent them first) or anything references it; the error names the first reference.
- `{"type":"fitTemplate","template":{...}}` replaces every bone with a fitted template (see [step by step](#step-by-step)).

References to a bone are by name: the users' node controls (`source`), their constraint selectors (`node`, `tip`, `mid`, `root` and surface `joints`), `modelNode` target bindings of any item (`{"type":"modelNode","model":501,"node":"arm"}`) and driver variables, and the vertex groups that Mesh3D items whose `armature` modifier uses one of the users draw with before it, including groups a data transfer or a Boolean operand brings. A rename renames all of them, except that a group brought from another mesh stays under its old name there, so such a rename is rejected: rename the group at its source first.

Rest edits (`head`, `tail`, `roll`, `reparentBone`, `fitTemplate`) re-base every `replace` control of a bone whose rest local changes, so posed bones move with their rest as in Blender. Its `position` keys, quaternion `rotation` keys and Hold `orientation` keys (what Make Editable bakes) are re-based too; other animation of those channels (interpolated Euler keys, `rotationX`/`rotationY`/`rotationZ` keys, expressions, drivers, animation layers) rejects the edit with `ControlNotRebased`. An `additive` control's `position` (and its keys) moves the bone in its parent's frame, so it turns with the bone's rest when that turns, keeping the offset in the bone's rest frame as Blender's pose location is; a driver, expression or animation layer on it rejects such an edit. Apply Pose as Rest and a whole-Data `updateFxScene3DData` follow the same rules; a whole-Data update has no renames, so a bone name it drops is checked like `removeBone` (rename with `updateBone`).

## Rig a mesh

`rigFxScene3DMesh` rigs a Mesh3D with editable geometry in one action, as a Rigify metarig plus Blender's Parent with Automatic Weights: it fits a biped or quadruped template to landmarks, generates heat-diffusion weights and deforms the mesh with an `armature` modifier.

```json
{"type":"rigFxScene3DMesh","compositionId":"main","layerId":1,"itemId":20,
 "template":{"kind":"biped","landmarks":{
   "pelvis":[0,0,0],"neck":[0,-60,0],"head":[0,-68,0],
   "shoulder.L":[22,-54,0],"elbow.L":[57,-54,3],"wrist.L":[90,-54,0],
   "shoulder.R":[-22,-54,0],"elbow.R":[-57,-54,3],"wrist.R":[-90,-54,0],
   "hip.L":[10,6,0],"knee.L":[10,48,-3],"ankle.L":[10,88,0],
   "hip.R":[-10,6,0],"knee.R":[-10,48,-3],"ankle.R":[-10,88,0]}},
 "armatureId":60,"dataId":61,"modifierId":62}
```

- Landmarks are points inside the mesh where the joints pivot, in the mesh's local pixels (the space of its vertex positions, +Y down, so a standing character's up is −Y). `.L` is the character's own left; both sides are required. Optional `toe.L`/`toe.R` add toe bones. Per finger, a knuckle (where it leaves the palm; for the thumb, its base by the wrist) and a tip on a straight line along it, on both sides (`thumb.L`/`thumb_tip.L`, `index.L`/`index_tip.L`, likewise `middle`, `ring`, `pinky`), add three finger bones under the hand (`thumb.01.L` … `thumb.03.L`, `f_index.01.L` … `f_pinky.03.L`) at 0, 0.45 and 0.75 of the way to the tip. The hand's and fingers' X axis runs across the palm and Z points out of it, so a positive `rotationX` curls them toward the palm. Two fingers other than the thumb (or the thumb and one other) place the palm; without them the palm is taken to lie across the arm in the character's frontal plane: down on a T-posed arm, toward the body on an A-posed one. `jaw` (the jaw's pivot) with `chin`, and `eye.L`/`eye.R` (eye centers), add a `jaw` bone (positive `rotationX` opens it) and eye bones looking forward under `head`, for either kind. Each optional group is given whole or not at all. `"spineCount"` sets the spine bones (biped default 3, quadruped 2), and a quadruped's `"neckCount"` (default 2) and `"tailCount"` (default 4) its neck and tail bones; without these the bones are unchanged. A quadruped takes `pelvis`, `chest`, `head`, `snout`, `tail`, `tail_tip` and per side `shoulder`, `elbow`, `wrist`, `front_toe`, `hip`, `knee`, `ankle`, `hind_toe`. Bones get Rigify metarig names (`hips`, `spine`…`spine.002`, `neck`, `head`, `shoulder.L`, `upper_arm.L`, `forearm.L`, `hand.L`, `thigh.L`, `shin.L`, `foot.L`, ...); `"jointPrefix":"rig_"` names them `rig_hips` and so on. A biped's forearm also gets a twist bone, `forearm_twist.L`, along its wrist half (Rigify's split forearm): generated weights share that half's skin between the two, so it deforms nothing until it turns. A hand turned about its bone (`rotationY`) wrings the wrist into a pinch; a `transform` `copyRotation` of the hand's Y onto the twist bone (`ownerSpace` and `targetSpace` `restLocal`), after the hand's own entries, spreads the turn along the forearm.
- Give elbows a little bend back and knees a little bend forward. Each bone's X axis is its bend axis: a positive `rotationX` on a bone control flexes it (a forearm swings forward, a shin back, a finger curls toward the palm, the jaw opens), `rotationY` twists it and `rotationZ` swings it across its bend plane.
- The first run creates armature Data `dataId` and Armature3D `armatureId` (named after the mesh, with the mesh's parent and transform, so its space is the mesh's) and inserts armature modifier `modifierId` before every geometry modifier in the mesh's stack (after a leading run of `uvProject` modifiers, which move no vertex). A mesh with a cloth modifier is refused: apply or remove the cloth first. The armature does not follow the mesh's own transform animation: to move the character, put both in a Group3D and move the group.
- Running the same action again (the same three ids) regenerates the rig: it replaces the bones and their vertex groups. Other ids on a rigged mesh are rejected with the ids to use. The new fit replaces every bone: added bones are removed and `updateBone` edits are lost, and a removed bone that anything still names (a constraint, bone control, binding or driver) rejects the action, naming the reference. Remove such bones and their references before a refit and add them back after. Kept bones' controls are re-based to the new rest like any rest edit's (see [Edit bones](#edit-bones)), so a control whose animation cannot follow rejects the refit with `ControlNotRebased`.

### Which groups the rig owns

The vertex groups an armature owns on a mesh are those named like its deform bones, which are the groups the armature modifier reads. Generating weights replaces each of them wholly and leaves every other group alone; a regeneration also removes the groups of bones the new fit no longer has (for example after changing `jointPrefix` or `kind`), checked like `removeVertexGroup`: it is rejected while another modifier or scatter array still reads such a group. A locked owned group is not overwritten: the action is rejected until it is unlocked. Groups are written to the mesh's Data, shared by every Mesh3D using that Data.

### Weights come from the base mesh

Weights are computed on the mesh Data's base vertices and faces, with the mesh and the armature at their authored (unanimated) placements; shape keys and modifiers are not evaluated. The armature modifier goes before every geometry modifier so it deforms exactly those vertices, and modifiers after it (mirror, subdivision) mirror and smooth the posed mesh. A half body with a mirror modifier is weighted on its own half; with `mirrorVertexGroups` the copy reads the opposite side's groups, so it mirrors the pose too. To pose a mirrored half asymmetrically, apply the mirror first.

### Step by step

The one-shot action is these steps, which can also run separately:

1. Create the armature with `addFxScene3DFragment` (armature Data with `"bones":[]` and its Armature3D).
2. Fit: `{"type":"editFxScene3DArmature","dataId":61,"operation":{"type":"fitTemplate","template":{...}}}` replaces every bone with the fitted ones; landmarks are in the armature's local space. A bone the fit drops is checked like `removeBone`.
3. Weights: `{"type":"generateFxScene3DArmatureWeights","compositionId":"main","layerId":1,"itemId":20,"armatureId":60}` weights the mesh over the armature's deform bones (non-deform bones get no group).
4. Deform: `addFxScene3DMeshModifier` with `{"type":"armature","id":62,"target":60}` and `"index"` set to the number of leading `uvProject` modifiers (`0` when there are none), where the one-shot action puts it; without `index` the modifier is appended after every other modifier, so it would deform the mirrored or subdivided mesh. Add `"preserveVolume":true` (Blender's Preserve Volume) where twisting joints such as forearms and necks pinch the mesh: the joints then blend by dual quaternions and keep its volume.

### Rig report

`tsrct project apply --dry-run` reports each rig and weights action under `meshRigs`: `template` (`kind` and the character's `up`, `forward` and `left`, and `bent` joints), `bones` (each bone with the base `vertices` its group weighs), `weights` (`vertices`, `weldedVertices`, `triangles`, `components`, per bone `joints` with `nearestVertices`, `iterations`, `residual` and `converged`, `fallback` pieces weighted by distance), `unweightedVertices` (they stay at rest when posed), `removedGroups` and prose `notes` saying what to change: move a landmark inside the mesh when a bone is no vertex's nearest, join or give a bone to a piece weighted by distance. Then pose a few bones, render, adjust the landmarks and run the action again.

## Pose and constrain

Use the model actions on the Armature3D item:

- `addFxScene3DModelNode`, `updateFxScene3DModelNode`, `removeFxScene3DModelNode` and `moveFxScene3DModelNode` edit bone controls; `source` is the bone name.
- `addFxScene3DModelPoseEntry` and the other pose-entry actions schedule them. An armature's pose stack accepts only `localTransform` entries (others are rejected); a control stays inert until an entry applies it.
- `addFxScene3DArmatureConstraint`, `updateFxScene3DArmatureConstraint`, `removeFxScene3DArmatureConstraint` and `moveFxScene3DArmatureConstraint` take the fields of the Model3D constraint actions on an Armature3D. The constraints are the Model3D kinds with the same fields, selecting bones by name: `node` names the owning bone (`tip` for a `twoBoneIk`), and `mid` and `root` name its ancestors. The Model3D constraint actions reject an armature and the armature ones a Model3D; morph, clip and blend actions are Model3D-only.
- Besides `lookAt`, `twoBoneIk` and `transform`, joint stacks take `limitRotation` and `limitLocation` (per-axis `min`/`max`, `null` for a free side; rotation in degrees with `eulerOrder` and optional `legacy` clamping; `ownerSpace` `world`, `local` (the parent bone's frame), or Blender's `pose` (the item's frame), `localWithParent` (the bone's rest frame) or `restLocal` (Blender's Local: the bone's rest under its posed parent)), `dampedTrack` (`target`, `trackAxis`, default `positiveY`) and `stretchTo` (`target`, positive `restLength` in pixels, `volume` `xz`/`x`/`z`/`none`, `keepAxis` `swingY` (default)/`planeX`/`planeZ`, optional `bulge`, `bulgeMin`, `bulgeMax`, `bulgeSmooth`). They follow Blender's Limit Rotation, Limit Location, Damped Track and Stretch To; a bone runs along its +Y. A `transform` (copy) entry's `ownerSpace` takes the same `pose`, `localWithParent` and `restLocal` spaces, and so does its `targetSpace` when every target is a `modelNode`. Copy entries take Blender's options: `copyPosition` `invert` and `mix` (`replace`/`offset`); `copyRotation` `axes`, `invert`, `eulerOrder` (default `XYZ`) and `mix` (`replace`/`add`/`before`/`after`/`legacy`); `copyScale` `axes`, `power`, `uniform` and `mix` (`replace`/`multiply`/`add`). `copyTransforms` (`node`, `target`, `ownerSpace`, `targetSpace`, `mix` `replace`/`beforeFull`/`before`/`beforeSplit`/`afterFull`/`after`/`afterSplit`, `removeTargetShear`) is Blender's Copy Transforms. The Blender export writes them where Blender reads them the same way and diagnoses the rest.
- `ikChain` is Blender's IK constraint with its Standard solver, for chains of any length: `node` (the owner), `target`, optional `pole` with `poleAngle` (degrees), `chainCount` (bones counted up from the last one; 0 reaches the root bone), `useTail` (default true: the owner's tail reaches the target; false: the owner's head, with its parent as the chain's last bone) and `iterations` (default 500). Armature3D bones use their own length; never write `length` or `axis` on them. Influence below 1 moves the goal toward the chain's end without a pole, or turns each bone part of its solved turn with one. Spline IK is not available.
- `limitDistance` (`node`, `target`, positive `distance` in world pixels, `limitMode` `inside` (default)/`outside`/`onSurface`) is Blender's Limit Distance. `shrinkwrap` (`node`, `target` `{item, joints?}`, `wrapMethod` `nearestSurfacePoint` (default)/`project`/`nearestVertex`/`targetNormalProject`, `wrapMode` `onSurface` (default)/`inside`/`outside`/`outsideSurface`/`aboveSurface`, `distance` in the target's pixels, `project` `{axis, limit?, opposite?, cull?, invertCull?}` with the `project` method only, `trackNormal` axis) is Blender's Shrinkwrap constraint onto a Mesh3D or Model3D. A Mesh3D the armature deforms is the character's own skin: the bone wraps onto it as the entries before it pose it, and `joints` (bone names) keeps only triangles weighted most to those bones, among the bones that deform the vertex (a non-deform bone's vertex group never counts, so listing a non-deform bone selects nothing); without `joints` the triangles weighted most to the bone or bones below it are dropped. A miss leaves the bone where it was. `distance` and `project.limit` are in the target item's own units (Blender measures the project limit in the owner's space; the two agree at unit scale). Normals follow the target's shading: smooth faces interpolate vertex normals, flat faces use the face normal (Blender 5.2 reads a `sharp_face` attribute the other way, so its normal-reading modes agree only for all-smooth meshes). Make Editable refuses a Model3D shrinkwrap onto the model's own surface (it becomes another item).
- `collision` (`node`, `target` `{item, joints}` with `joints` required, `distance` margin in world pixels, default 0) keeps the bone's head outside one capsule per listed bone, derived every frame from the armature's own skin (`item`: a Mesh3D the armature deforms) at the pose the entries before it leave: the axis runs from the listed bone's head toward the vertices weighted most to it among the deforming bones, the radius is the largest cylinder about that axis inside them, the segment their span along it. Put it after an IK to push the reached hand out of the torso; it moves only the head, and the Blender export diagnoses and omits it. Hand-on-heart contact: `twoBoneIk` to a point just inside the chest, `collision` with the spine bones, `shrinkwrap` of the hand onto the chest's bones with `wrapMode` `outsideSurface`, a `distance` of half the hand's thickness and `trackNormal` `negativeZ` (a fitted biped's right palm then faces the chest), a twist `copyRotation` onto `forearm_twist.R`, and per finger a non-deforming goal bone at the fingertip under the hand, wrapped onto the chest and reached by an `ikChain` (`chainCount` 3) on the finger's last bone. List in `joints` every bone the chest's skin is weighted most to (generated weights can give part of a pectoral to the upper arm).

Bone controls animate with the same property names as Model3D node controls: `setFxAnimator` with a `styleProperty` target on the control's id and `propertyName` `rotationX`, `rotationY`, `rotationZ`, `position`, `scale` or `anchorPoint`.

## Retarget a clip

A Model3D's clip plays on another skeleton (a Model3D or an Armature3D) with other joint names, proportions and rest poses in two steps. `tsrct project prepare` with

```json
{"type":"prepareScene3dModelRetarget","compositionId":"main","layerId":1,"itemId":501,
 "request":{"sourceItemId":40,"frameRate":30,
   "map":{"type":"preset","source":"mixamo","target":"rigify"},
   "pairs":[{"source":"mixamorig:Spine2","target":"chest"}]}}
```

samples the source item's clip (`animation`, a persistent animation key, defaults to the item's own clip) over its whole duration at `frameRate`, retargets every sample and freezes the result into a `retargetFxScene3DModelClip` action, which `project apply` installs; the action needs no asset.

- Joint map: explicit `pairs` (source and target node or bone names; a `mixamorig:` style namespace may be left off) win; `map` adds the pairs they do not name. Presets pair the humanoid joints of `rigify` (the biped template's names), `mixamo` and `unreal` (UE mannequin); `{"type":"sameNames"}` pairs equal names, for two skeletons from one template such as the quadruped. Names a skeleton lacks are reported, not errors; a joint named by two pairs is rejected.
- Rotation is rest-relative: each mapped target joint turns, in model space, as its source joint turns from its own rest. Rest poses are not aligned for you: a T-posed target keeps its arms out under an A-posed source's hanging arms. Pose the target like the source's rest and apply it as rest (above) first when they differ. Both skeletons must face the same way in their glTF model axes (+Y up).
- The root (the mapped joint highest in the target hierarchy, normally the hips) also takes the source root's model-space travel, scaled by the leg-length ratio: each root's rest height above its lowest mapped joint. Other joints keep their own rest offsets, so the target keeps its proportions. Unmapped target joints keep their rest.
- The result is a `replace` control per mapped joint with Hold keys on content time `0` to the clip's duration (reduced with the bake's optional `tolerance`), applied first in the pose stack. A control already on that joint keeps its id; other controls on it stop applying. A Model3D target's own clip and blend are cleared. Constraints stay and run after the retargeted pose.
- The prepare report lists `pairs`, `missing` pairs, `unmappedSource` and `unmappedTarget` joints, the `root` pair, `scale`, both leg lengths, `sampleCount`, `keyCount` and `checkTimesMs` (start, middle and end samples: render them to check the result).

### Clean up sliding feet

In the retarget request's `request` object, add `"contactJoints":["foot.L","foot.R"]` to report planted source spans (`startMs`, `endMs`) and target joint `slide` in target units (Model3D metres or Armature3D pixels). On a Model3D target, add a `twoBoneIk` entry to each foot, then lock the planted spans with `tsrct project prepare`:

```json
{"type":"prepareScene3dModelContacts","compositionId":"main","layerId":1,"itemId":20,"legs":[{"entry":30,"contacts":[{"startMs":400,"endMs":750,"rampMs":80}]}]}
```

Use composition milliseconds: these equal Scene3D content milliseconds only when the layer starts at zero and is unretimed. The optional `copyRotation` names a following copy-rotation entry that uses the same IK foot control, to lock orientation too. Apply the generated `actions.json` with `tsrct project apply` to install the merged tracks. Evaluate or preview before, during and after each contact.

## Edit a Model3D's skin weights

A Model3D's skin weights can be edited without a new asset: the project stores sparse per-vertex overrides on the model Data (shared by its users) and draws the asset with them. `tsrct project prepare` with

```json
{"type":"prepareScene3dModelSkinWeights","compositionId":"main","layerId":1,"itemId":20,
 "operations":[
   {"type":"smoothVertexGroup","factor":1,"iterations":12,
    "selection":{"within":{"sphere":{"center":[1,0,0],"radius":0.4}}}},
   {"type":"assignVertexGroup","group":"forearm.L","weight":0.5,"mode":"add",
    "selection":{"nodes":[0],"within":{"box":{"min":[0.8,-1,-1],"max":[1.2,1,1]}}}}]}
```

runs the operations in order and freezes a `setFxScene3DModelSkinWeights` action for `project apply`.

- A vertex group is a joint, named by its node name. Operations: `assignVertexGroup` (`weight`, `mode` `replace`/`add`/`subtract`), `removeFromVertexGroup`, `smoothVertexGroup` (`group` optional: every unlocked group; `factor` 0.5, `iterations` 1; neighbours on the node's welded surface), `normalizeVertexGroup` (largest weight becomes 1), `normalizeAllVertexGroups` (unlocked weights fill `1 − locked sum`), `mirrorVertexGroup` (`axis`, `tolerance` 1e-4 m; into the side-flipped joint), `lockVertexGroup` (`locked`), `pruneVertexGroups` (`threshold` 0.001, `maxInfluences`), `revertSkinWeights` (`node`, `primitive` optional).
- `selection`: `nodes` (skinned mesh node indices; all when empty) and `within`, a `{"sphere":{"center","radius"}}` or `{"box":{"min","max"}}` in glTF model space (metres, +Y up) at the rest pose. An edit leaving a vertex unweighted, or naming a locked joint, is rejected.
- Weights are relative: the model draws each edited vertex's weights divided by their sum. Any number of influences per vertex.
- `prepareScene3dModelRig` and `prepareScene3dModelAsset` keep the overrides when the new asset's primitives have the same topology and joints, reporting them under `skinWeights.reapplied`; otherwise they fail listing each mismatch. Revert those first.
- Check the result as for any rig: render frames with joints turned, or read the posed `worldBounds` in the `scene3d.items` report of `tsrct evaluate`.

## Apply

- Bake a pose into a mesh: `applyFxScene3DMeshModifiers` with `"time"` (Scene3D content seconds, default 0) bakes the first `count` modifiers as that time draws them; set `count` to the `armature` modifier's position + 1 to bake it and the modifiers before it (omitting `count` bakes the whole stack). The faces and every vertex group stay, the applied modifiers are removed and later modifiers stay unchanged on top. A mesh with shape keys is rejected, as in Blender; remove the keys first.
- Make a pose the rest pose (Blender's Apply Pose as Rest Pose): `{"type":"applyFxScene3DArmaturePoseAsRest","compositionId":"main","layerId":1,"itemId":501,"time":0.5}` moves the bones of the item's armature Data (for every Armature3D using it) to the pose at `time` and clears the item's bone controls: an `additive` control becomes the identity, a `replace` control the bone's new rest. Constraints and keys stay and keep posing the bones from the new rest (keys are re-based like any rest edit's), and other Armature3D items using the Data keep their controls, re-based to the new rest; remove them for a clean rest. Meshes do not change, so a mesh still deformed by the armature then draws its undeformed base. To keep a posed character as it is, apply the `armature` modifier (with `count` as above) on each of its meshes at the same `time` first, then apply the pose as rest, then add the `armature` modifier back with `addFxScene3DMeshModifier` and `"index":0`, so the modifiers that followed it still act on the posed mesh.

## Converted from a skinned Model3D

Make Editable on a skinned `Model3D` node (`prepareScene3dModelPart` with `tsrct project prepare`, then `tsrct project apply`) produces an Armature3D whose bones keep the glTF joints' rest frames (bone +Y is the joint's glTF +Y; the root joint's parent becomes a static `deform: false` bone) and one Mesh3D per skinned part with vertex groups named after the bones and an `armature` modifier. Its bone controls and constraints are in bone space: compared with the model's node controls, Y and Z of positions, anchors and Euler angles are negated (quaternions `(x, -y, -z, w)`), axis selectors swap `positiveY`/`negativeY` and `positiveZ`/`negativeZ`, and Y and Z limits are negated and swapped. Clip-driven motion, script-animated controls, controls and constraint influences that scene drivers set (drivers stay on the model), and constraints without an exact bone-space counterpart arrive baked as `replace` bone controls with keys; the conversion report's `baked.reasons` lists what was baked and why. Edit such a rig like any other Armature3D.

## Corrective shape keys and sculpting on the posed mesh

`addCorrectiveShapeKey` on a mesh with an `armature` modifier authors the shape on the skinned mesh and stores base-space offsets, as Blender's Corrective Shape Keys and sculpting on a deformed mesh do:

```json
{"type":"editFxScene3DMesh","compositionId":"main","layerId":1,"itemId":20,"dataEditMode":"shared","operation":
 {"type":"addCorrectiveShapeKey","id":70,"name":"elbow","pose":{"time":1},
  "from":{"type":"sculpt","samples":[
    {"brush":"grab","center":[57,-50,0],"radius":20,"direction":[0,-4,0]}]}}}
```

- The armature is posed as the frame at `pose.time` (seconds) draws it, through the same pose solve as rendering and Apply; the mesh's modifier controls and key weights come from that frame too, drivers included. `time` is required: an armature has no stored pose, so without `time` the edit is refused ("give pose.time"). A mesh one of whose key weights a driver sets needs `time` too, even when no armature is in the evaluated modifier range, since a driven weight is drawn only at its driven value. Twist, bend and lattice modifiers before or after it pose in stack order.
- A `sculpt` (or `translate`, `rotate`, `scale`) in `from` is measured on the posed surface, and each vertex's displacement goes back through its blended bone transform into the new key. Key the key's `weight` to 1 where the pose is reached; then the posed mesh draws the edit. `tsrct project apply --dry-run` reports what it would store under `meshEdits`.
- A vertex in no deform bone's group (or with a total weight at most 0.0001) does not move, and its offset is the edit itself. A vertex whose bones' blended transform flattens it (two bones turning opposite ways at equal weight) cannot be moved: the edit is rejected naming that vertex.
- Sculpting into an existing key or the base in the pose is not available: add another corrective, or remove and re-author one. To open the key as the joint bends instead of keying its weight, drive the weight (below).

## Drive a property

A driver sets one property every frame from variables, as Blender's drivers do; use one to open a corrective shape key as an elbow bends, or to turn one bone with another. `addFxScene3DDriver`, `updateFxScene3DDriver` (replace by `driver.id`) and `removeFxScene3DDriver` (`driverId`) edit the scene's `drivers`:

```json
{"type":"addFxScene3DDriver","compositionId":"main","layerId":1,"driver":
 {"id":72,"target":{"itemId":70,"propertyName":"weight"},"type":"scripted",
  "expression":"clamp(degrees(bend) / 90)",
  "variables":[{"name":"bend","type":"transformChannel",
    "target":{"type":"modelNode","model":501,"node":"forearm.L"},
    "channel":"rotationX","space":"restLocal"}]}}
```

- `id` is a new composition-unique id. `target` is the property's owner `itemId` and animation `propertyName` (with `index` for one component of a vector), as an `fxItemProperty` animation target addresses it: a node or bone control's transform channel (`rotationX`, `position` with `index`, ...), a Model3D morph weight, a shape key's `weight`, a constraint's `influence` or a scalar material parameter. One driver per property.
- The driver replaces the property's animated value every frame; removing it restores the animation. Its value is clamped to the property's range, as Blender clamps driven values to hard ranges (an `influence` to 0–1). Shape key and morph weights take any value, so wrap their expression in `clamp(...)` to keep it in 0–1.
- `type`: `average`, `sum`, `min`, `max` of the variables, or `scripted` with `expression`: numbers, the variable names, `time` (Scene3D content seconds; `.blend` import reads Blender's `frame` as `time * fps + frame_start`, and Blender export writes `time` as `(frame - 1) / fps`), `+ - * / **`, parentheses and `min max abs sqrt sin cos tan asin acos atan atan2 pow clamp lerp radians degrees` (`clamp(x)` is 0–1). Division by zero or a result that is not a number keeps the animated value and is reported.
- Variables (each a `name`, letters, digits and `_`):
  - `singleProperty`: `itemId`, `propertyName`, optional `index`: another property's value, after its own driver.
  - `transformChannel`: `target` (`{"type":"item","item":id}` or a `modelNode` bone), `channel` (`locationX/Y/Z` in pixels, `rotationX/Y/Z/W` in radians, `scaleX/Y/Z`, `scaleAverage`), `rotationMode` (`auto`, the target's own Euler order, with angles kept continuous with its Euler channels past ±180°; `xyz`…`zyx`; `quaternion`; `swingTwistX/Y/Z`: W the swing angle, the axis channel the twist angle) and `space`: `world` (default), `transform` (an item's own channels, or a bone's motion from rest by its clips and the controls its pose stack applies, whatever their mode, before constraints and parents; a bone's location in its rest frame), `local` (an item in its parent's frame, constraints included), and for a bone Blender's `pose` (the armature's frame), `localWithParent` and `restLocal` (Blender's Local Space: the bone's own motion from rest, constraints included).
  - `rotationalDifference`: `targets` (two): the angle between them in radians (a bone in the armature's frame, an item in the world, as Blender compares them).
  - `distance`: `targets` (two `{"target":…,"space":…}`): the distance between an item's origin or a bone's head, in pixels.
- `curve` (optional): points `{"input","output","easing"}` mapping the combined value through a keyframe curve, flat beyond its ends (Blender's driver F-curve with Constant extrapolation).
- Drivers that read a pose run after the solve that poses what they read, so a driver reading a bone another driver turns sees the turned bone. A driver reading its own target, a bone it turns or one below it, or a bone a constraint solves from one of those (an IK reaching from a bone it bends), is on a cycle: it is skipped (its property keeps its animation). Constraints that do not move the bone read are not on it, whatever their order. `transform` space reads only channels: an item's are properties, and a bone's wait only for a driver of that bone's own control. Cycles through item frames or other drivers alone are rejected.
- Renaming a bone renames it in the drivers that read it; a bone a driver reads cannot be removed, and removing an item a driver reads or sets removes the driver.

## Inspect

```sh
tsrct evaluate --project scene.tsrct --time-ms 1500 --target scene3d:main:1/60 \
  --report scene3d.pose,scene3d.rig --report-arg scene3d.pose:node=hand.R
```

For either an Armature3D or a Model3D, `scene3d.pose` reports the posed `world` frame and `worldAxes` for each selected node. An Armature3D bone also has `bone.head` and `bone.tail` in Scene3D world pixels. Look under `drivers` for evaluated `value` or `error`, and under `issues.cycles` for dependency cycles that skipped drivers.

`scene3d.rig` lists the authored armatures and their `bones` with rest `length` and `axes` in armature-local space. Use these names for `--highlight-bone`. Its driver list includes a one-line `summary` for each definition.

## See the bones

`tsrct preview` draws every visible armature's bones as Blender's gray octahedra at their posed transforms; exports do not. A mesh in front hides them, so move the armature or view from another side to see bones inside a body. `--highlight-bone scene3d:<compositionId>:<layerId>/<armatureItemId>=<boneName>` (repeatable) draws a bone in light blue; use a name from the armature Data entry’s `bones` in `tsrct project inspect`, and a target that names no bone of an Armature3D in that layer is rejected. Bones are drawn at every motion-blur tap too.

## Export to Blender

`tsrct-conv convert <project.tsrct> --to blender` writes an Armature3D as a Blender armature object:

- Bones keep their names, heads, tails, parents and Deform flags, and their roll unchanged, so the Blender bone keeps the same axes and bone-local values carry over unchanged. A bone whose head is its parent's tail is Connected unless a control, key, `position` driver or location-setting constraint (`limitLocation`, `limitDistance`, `shrinkwrap`, `copyPosition`, `copyTransforms`) moves it off. Blender keeps 63 bytes of a name: a longer name is cut (listed in the `export_names` note), and two bones whose names agree in those bytes fail the export.
- The pose controls, folded in stack order, become pose channels, and keyed control properties (`position`, quaternion `rotation`, `rotationX/Y/Z`, `orientation`, `scale`, `anchorPoint`) become one pose key per frame.
- Constraints become Blender bone constraints with keyed influence: `lookAt` as Damped Track (Track To with a world-up `up` and a positive `upAxis`); `twoBoneIk` over the tip's parent and grandparent (the tip's head at its parent's tail; with a `pole`, the rest chain must bend, and the pole angle is derived from that bend) and `ikChain` as IK (without `useTail`, the owner needs a parent whose tail is its head); `limitRotation` (in `restLocal` or `localWithParent` space), `limitLocation`, `dampedTrack` and `stretchTo` as the constraints of those names in their owner space (`world`, `pose`, `restLocal` as Local, `localWithParent`); `limitDistance` as Limit Distance; `shrinkwrap` onto another Mesh3D as Shrinkwrap; copy entries and `copyTransforms` as Copy Location, Copy Rotation, Copy Scale and Copy Transforms with their spaces, options, mix and bone targets (a world `copyPosition` may read an item; copies of an item's rotation or scale, in any space, are omitted).
- Blender poses parents before children, solves an IK chain after its bones' other constraints and before the bones below it, and runs an entry reading a bone after that bone is posed. An entry Blender would run before an earlier one is omitted, unless the earlier one is a `restLocal` limit or a `restLocal` copy whose target the later entry does not move. List parents' entries before children's and a chain's bone entries before the chain. IK chains that share a bone (for example two `chainCount` 0 chains, which both reach the root) are written with a note: Blender solves them together, Scene3D one after the other. A `twoBoneIk` whose lower bone is longer than its upper one is written with a note: Blender's pole flips the bend for goals near the root.
- Drivers of bone controls (a bone whose only control is additive, unkeyed and Euler, with a zero `anchorPoint`), of constraint influence and of shape-key weights become Blender drivers; `time` is written as `(frame - 1) / fps`.
- A Mesh3D's `armature` modifier becomes an Armature modifier with the mesh's vertex groups (and Preserve Volume with `preserveVolume`).

The rest is reported as a diagnostic (`export_armature_constraint`, `export_driver`) and omitted. That includes a second IK (`twoBoneIk` or `ikChain`) on a bone that already has one (Blender solves only the first), a `collision` (Blender has no capsule constraint) and a `shrinkwrap` onto the armature's own skin (a dependency cycle in Blender) or onto a Model3D, so the hand-on-heart contact above does not survive export; other look-at `up` directions (written as Damped Track), a `twoBoneIk` over other bones, an IK whose target is an Armature3D item (Blender's IK ignores an armature without a bone; target a bone instead), `limitRotation` in `world` or `pose` space, `local` spaces, copies Blender reads differently (such as a per-axis `copyRotation` in `world` space) and targets that are neither written items nor bones of the armature.
