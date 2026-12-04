# Rig and pose a Mesh3D character

Tesseract rigs a modeled character with an `Armature3D` skeleton in the
scene, an `armature` modifier that deforms a Mesh3D by vertex groups named after
its bones, and actions that fit a Rigify-style skeleton to a mesh and generate its
weights. Use it for a character modeled as an editable Mesh3D in Tesseract; for an
imported glTF or `.blend` body use the Model3D rig in the
[recipes](scene3d-recipes.md#8-rig-a-static-character-and-place-its-hand-with-ik).
The [armature action reference](scene3d-armature.md)
gives every action's fields.

Do not write your own skeleton, weights, model file or per-frame animation
generator: fitting, weights, IK, constraints and keys are built in, and they stay
editable in the document.

- Look up the exact fields of the rigging records and actions in
  `tsrct project schema` as for any other action (`armature` Data, the
  `Armature3D` item, the `armature` modifier, `rigFxScene3DMesh`,
  `editFxScene3DArmature`, `generateFxScene3DArmatureWeights`, the
  `*FxScene3DArmatureConstraint` actions, `applyFxScene3DArmaturePoseAsRest`,
  `retargetFxScene3DModelClip`, the `*FxScene3DDriver` actions and the
  `limitRotation`, `limitLocation`, `dampedTrack`, `stretchTo`, `ikChain`,
  `limitDistance`, `shrinkwrap` and `collision` constraint kinds);
  `project schema --requests` lists `prepareScene3dModelRetarget`.
  `project apply --dry-run` validates a batch without writing it, and its errors
  name the offending field.
- An older CLI without rigging rejects every one of them (an unknown variant
  error on the dry run below). Then say so and ask for a newer CLI; do not
  rebuild the character as an imported model or a hand-written file.

## Rig a modeled body and put its right hand on its heart

This starts after `base.json` from a body modeled as one editable Mesh3D, item 20,
standing upright with its pelvis at the mesh origin, facing −Z with its own left at
+X, about 190 px tall, arms out to the sides. A welded body (one connected
shell) bends cleanly at the shoulders and hips; overlapping parts that are not
welded together also rig, but show seams where a limb's tube enters the torso.
To weld overlapping parts, add a `remesh` modifier (a voxel size well under the
thinnest part, then `decimate` to thin it out) and apply it with
`applyFxScene3DMeshModifiers` before rigging.

### 1. Place the landmarks

Landmarks are points **inside** the mesh where the joints pivot, in the mesh's
local pixels: the space of its vertex positions, +Y down, so a standing
character's up is −Y. `.L` is the character's own left. Measure the body first:

```sh
tsrct preview --project scene.tsrct --time 0 --output .tesseract-work/body-clay.png \
  --clay scene3d:main:1/20 --views front,side
tsrct evaluate --project scene.tsrct --time-ms 0 --report scene3d.topology \
  --target scene3d:main:1/20 > .tesseract-work/body-topology.jsonl
```

The topology report's `bounds` are local pixels, so they give the height and
where the soles and the top of the head are. Put the pelvis where the legs
join the torso, the neck where the neck leaves the shoulders and the head a little
above it; each shoulder, elbow and wrist on the arm's center line at the bend, and
each hip, knee and ankle on the leg's; elbows a few pixels back (+Z) and knees a
few forward (−Z), so the limbs bend the natural way. Without other cues, use
proportions of the height `H` from the soles: hips 0.52 H, neck 0.82 H, head
0.87 H, shoulders 0.81 H, knees 0.28 H and ankles 0.04 H up; elbow and wrist a
third and two thirds of the way from the shoulder to the fingertips. Correct them
against the clay views: an A-posed arm has its elbow and wrist lower than its
shoulder.

### 2. Rig in one action

Save as `rig.json`:

```json
[
  {"type":"rigFxScene3DMesh","compositionId":"main","layerId":1,"itemId":20,
   "template":{"kind":"biped","landmarks":{
     "pelvis":[0,0,0],"neck":[0,-60,0],"head":[0,-68,0],
     "shoulder.L":[22,-54,0],"elbow.L":[57,-54,3],"wrist.L":[90,-54,0],
     "shoulder.R":[-22,-54,0],"elbow.R":[-57,-54,3],"wrist.R":[-90,-54,0],
     "hip.L":[10,6,0],"knee.L":[10,48,-3],"ankle.L":[10,88,0],
     "hip.R":[-10,6,0],"knee.R":[-10,48,-3],"ankle.R":[-10,88,0]}},
   "armatureId":60,"dataId":61,"modifierId":62}
]
```

```sh
tsrct project apply --project scene.tsrct --actions rig.json --dry-run > .tesseract-work/rig-report.json &&
  tsrct project apply --project scene.tsrct --actions rig.json
```

Read the dry run's `meshRigs[0]` before applying: `notes` should say every solve
converged, and `unweightedVertices` should be 0 (unweighted vertices stay at rest
when the body moves). A bone that is no vertex's nearest means its landmark is
outside the mesh: move it inside and run the dry run again.

The action creates armature Data 61 and Armature3D 60 (named after the mesh, with
its parent and transform), fits the biped bones (`hips`, `spine`, `spine.001`,
`spine.002`, `neck`, `head`, `shoulder.R`, `upper_arm.R`, `forearm.R`,
`forearm_twist.R`, `hand.R`, `thigh.R`, `shin.R`, `foot.R` and the `.L` side),
weights one vertex group per bone, and puts `armature` modifier 62 before every geometry modifier on the mesh (after
any leading `uvProject` modifiers). Run it again with the
same three ids after moving a landmark: it refits and reweights in place, as long
as modifier 62 is still on the mesh (without it, the existing Armature3D id is
rejected as taken). A refit replaces every bone with the fitted ones: bones you
added (such as step 5's goal bones) are removed and `updateBone` edits (roll,
`deform`) are lost, and a removed bone that a constraint, bone control, binding
or driver still names rejects the refit with that reference. Kept bones'
controls are re-based to the new rest, so a control whose animation cannot
follow (interpolated Euler or `rotationX/Y/Z` keys, expressions, drivers,
animation layers) rejects the refit with `ControlNotRebased`. So refit before
adding your own bones, or remove them and what names them first and add them
back after. To move
the whole character later, put the mesh and the armature in one Group3D and move
the group; the armature does not follow the mesh's own animation.

### 3. Reach with IK onto the character's own chest

As in Blender, the hand follows an IK control that moves along the reach, rather
than blending from the rest pose by influence alone (that swings the hand through
the hips on the way up). Measure the body first; every number below follows from
the dry run's bones (`meshRigs[0].bones`, heads and tails in the mesh's local
pixels) and three measures of the body:

- `H`, the body's height (soles to the top of the head, from the topology
  report's `bounds`; about 190 px here).
- The chest's depth: how far the front of the chest lies in front of
  `spine.002`'s head at that bone's height (the clay side view; 20 px here).
- `U`, the upper arm's length: from `upper_arm.R`'s head (the shoulder) to its
  tail (the elbow), 35 px here.

The constraint reads its target and pole from bone `spine.002`, with
`offsetSpace: "target"`: offsets are in pixels along the bone's own axes, which
for a fitted biped's spine are the character's, **+X its left, +Y up, +Z its
front** (see [bone axes](#bone-axes)). From the mesh's local pixels (+Y down,
front −Z), a point's offset from `spine.002`'s head `[0,-45,0]` is
`[dx, -dy, -dz]`. Work out four points:

- **Rest** is the rest wrist: `hand.R`'s head `[-90,-54,0]` → `[-90,9,0]`.
- **Heart.** The heart lies just left of the sternum at about the height of the
  armpits, which on a fitted biped is about `spine.002`'s head: the palm's
  center belongs about 0.05 H to the character's left of the center line and
  0.05 H below that head. IK places the wrist, and the hand runs on past it
  toward the heart, so the wrist goes half a hand (about 0.05 H) to the right of
  and a little below the palm's center: **Heart = `[0, -0.08 H, depth + 0.02 H]`**,
  here `[0,-15,24]`. Keeping the wrist this low is what keeps the hand off the
  collarbone.
- **Mid** passes in front of the body so the forearm rises in front of it instead
  of folding the elbow up: 60% of the way from Rest to Heart in X and Y and a
  quarter of the body's height forward, here `[-36,-5,48]`.
- **Pole.** The elbow points toward the pole, but only as far as the pole stands
  off the line from the shoulder to the control. A pole that this line sweeps
  across flips the elbow mid-reach (up into a chicken wing, or in against the
  ribs), so key it: behind the arm while the hand comes forward, and below, out
  and a little in front when the hand lands. With `S` the shoulder in these
  axes (`upper_arm.R`'s head `[-22,-54,0]` → `[-22,9,0]`): **rest pole = S +
  U·[-0.7, -0.85, -1.3]**, here `[-47,-21,-46]`, and **hold pole = S +
  U·[-1, -1.4, 0.5]**, here `[-57,-40,18]`. The elbow then stays at or below
  its rest height all the way and ends down and out, clear of the torso's side.

Save as `ik.json`:

```json
[
  {"type":"addFxScene3DArmatureConstraint","compositionId":"main","layerId":1,"itemId":60,"constraint":{"type":"twoBoneIk","id":30,"tip":"hand.R","influence":0,"target":{"id":31,"target":{"type":"modelNode","model":60,"node":"spine.002"},"offset":[-90,9,0],"offsetSpace":"target"},"pole":{"id":32,"target":{"type":"modelNode","model":60,"node":"spine.002"},"offset":[-47,-21,-46],"offsetSpace":"target"}}},
  {"type":"setFxAnimator","compositionId":"main","target":{"type":"styleProperty","layerId":1,"itemId":30,"propertyName":"influence"},"animator":{"type":"keyframes","enabled":true,"keyframes":[{"id":"ik-on-0","layerTime":0,"value":{"type":"float","value":0},"easing":{"type":"cubicBezier","x1":0.42,"y1":0,"x2":0.58,"y2":1}},{"id":"ik-on-1","layerTime":300,"value":{"type":"float","value":1},"easing":{"type":"cubicBezier","x1":0.42,"y1":0,"x2":0.58,"y2":1}},{"id":"ik-off-0","layerTime":2750,"value":{"type":"float","value":1},"easing":{"type":"linear"}},{"id":"ik-off-1","layerTime":2950,"value":{"type":"float","value":0},"easing":{"type":"cubicBezier","x1":0.42,"y1":0,"x2":0.58,"y2":1}}]},"dependencies":[],"layerRefBindings":[]},
  {"type":"setFxAnimator","compositionId":"main","target":{"type":"styleProperty","layerId":1,"itemId":31,"propertyName":"offset"},"animator":{"type":"keyframes","enabled":true,"keyframes":[{"id":"reach-0","layerTime":100,"value":{"type":"vector3","value":[-90,9,0]},"easing":{"type":"linear"}},{"id":"reach-1","layerTime":725,"value":{"type":"vector3","value":[-36,-5,48]},"easing":{"type":"cubicBezier","x1":0.3,"y1":0,"x2":0.7,"y2":0.7}},{"id":"reach-2","layerTime":1350,"value":{"type":"vector3","value":[0,-15,24]},"easing":{"type":"cubicBezier","x1":0.3,"y1":0.3,"x2":0.7,"y2":1}},{"id":"reach-3","layerTime":1650,"value":{"type":"vector3","value":[0,-15,24]},"easing":{"type":"linear"}},{"id":"reach-4","layerTime":2250,"value":{"type":"vector3","value":[-36,-5,48]},"easing":{"type":"cubicBezier","x1":0.3,"y1":0,"x2":0.7,"y2":0.7}},{"id":"reach-5","layerTime":2850,"value":{"type":"vector3","value":[-90,9,0]},"easing":{"type":"cubicBezier","x1":0.3,"y1":0.3,"x2":0.7,"y2":1}}]},"dependencies":[],"layerRefBindings":[]},
  {"type":"setFxAnimator","compositionId":"main","target":{"type":"styleProperty","layerId":1,"itemId":32,"propertyName":"offset"},"animator":{"type":"keyframes","enabled":true,"keyframes":[{"id":"pole-0","layerTime":100,"value":{"type":"vector3","value":[-47,-21,-46]},"easing":{"type":"linear"}},{"id":"pole-1","layerTime":1350,"value":{"type":"vector3","value":[-57,-40,18]},"easing":{"type":"cubicBezier","x1":0.42,"y1":0,"x2":0.58,"y2":1}},{"id":"pole-2","layerTime":1650,"value":{"type":"vector3","value":[-57,-40,18]},"easing":{"type":"linear"}},{"id":"pole-3","layerTime":2850,"value":{"type":"vector3","value":[-47,-21,-46]},"easing":{"type":"cubicBezier","x1":0.42,"y1":0,"x2":0.58,"y2":1}}]},"dependencies":[],"layerRefBindings":[]}
]
```

```sh
tsrct project apply --project scene.tsrct --actions ik.json &&
  tsrct project check --project scene.tsrct &&
  tsrct filmstrip --project scene.tsrct --timestamps-ms 0,300,500,725,1000,1350,1500,2250,2600,2950 \
    --frame-rate 30 --output .tesseract-work/reach.png &&
  tsrct preview --project scene.tsrct --time 1.5 --output .tesseract-work/hold-clay.png \
    --clay scene3d:main:1/20 --views front,side
```

- `tip` names the IK's tip, the hand; `mid` and `root` default to its parent and
  grandparent (`forearm.R`, `upper_arm.R`).
- The target and the pole read bone `spine.002` of the same armature (`model` is
  the Armature3D's own id). An armature's own constraints never form a cycle, and
  because the target follows the chest, the hand stays on it when the spine bends
  or the character turns.
- The control's path is the target binding's `offset` (binding id 31) and the
  pole's is binding 32, keyed like any property. A key's `easing` shapes the
  segment that ends at it: into Mid the hand speeds up and out of it slows down,
  each at its segment's average speed at Mid, so it does not stop there.
- **Timing.** A calm reach peaks at about half the body's height per second (about
  1 m/s for an adult); much faster reads as a snap. Whatever the body's size,
  that takes about 1.25 s to the chest and 1.2 s back. In a 3 s shot that leaves a
  0.3 s hold; lengthen the shot rather than the speed for a longer beat. The
  influence rises to 1 over the first 0.3 s, while the control starts moving
  slowly, and falls back to 0 as it arrives at rest, so the arm turns onto the
  IK's plane gradually instead of popping: key it 0 → 1 → 0 as above, never a
  constant 1. At 0 the arm is exactly in its rest pose, the pose the mesh was
  modelled in, so the shot starts and ends there.
- Only the reaching arm gets an IK. Leave the other arm without constraints, at
  rest; an IK holding it still pins it to its control instead of to the rest pose.
- To adjust the reach, replace the whole constraint, keeping its id and keys;
  `constraintId` names the one to replace:

  ```json
  [
    {"type":"updateFxScene3DArmatureConstraint","compositionId":"main","layerId":1,"itemId":60,"constraintId":30,"pruneAnimation":false,"constraint":{"type":"twoBoneIk","id":30,"tip":"hand.R","influence":0,"target":{"id":31,"target":{"type":"modelNode","model":60,"node":"spine.002"},"offset":[-90,9,0],"offsetSpace":"target"},"pole":{"id":32,"target":{"type":"modelNode","model":60,"node":"spine.002"},"offset":[-47,-21,-46],"offsetSpace":"target"}}}
  ]
  ```

Step 4 makes the contact; check the motion after it.

### 4. Rest the hand on the chest, not in it

IK only reaches a point; contact comes from two more entries on `hand.R`, after
the IK in the bone's stack, and a third spreads the hand's twist along the
forearm. Save as `contact.json`:

```json
[
  {"type":"addFxScene3DArmatureConstraint","compositionId":"main","layerId":1,"itemId":60,"constraint":{"type":"collision","id":33,"node":"hand.R","target":{"item":20,"joints":["spine","spine.001","spine.002"]},"distance":2}},
  {"type":"addFxScene3DArmatureConstraint","compositionId":"main","layerId":1,"itemId":60,"constraint":{"type":"shrinkwrap","id":34,"node":"hand.R","influence":0,"target":{"item":20,"joints":["spine","spine.001","spine.002","shoulder.L","shoulder.R"]},"wrapMode":"outsideSurface","distance":5,"trackNormal":"negativeZ"}},
  {"type":"setFxAnimator","compositionId":"main","target":{"type":"styleProperty","layerId":1,"itemId":34,"propertyName":"influence"},"animator":{"type":"keyframes","enabled":true,"keyframes":[{"id":"rest-0","layerTime":850,"value":{"type":"float","value":0},"easing":{"type":"linear"}},{"id":"rest-1","layerTime":1350,"value":{"type":"float","value":1},"easing":{"type":"cubicBezier","x1":0.42,"y1":0,"x2":0.58,"y2":1}},{"id":"rest-2","layerTime":1650,"value":{"type":"float","value":1},"easing":{"type":"linear"}},{"id":"rest-3","layerTime":2130,"value":{"type":"float","value":0},"easing":{"type":"cubicBezier","x1":0.42,"y1":0,"x2":0.58,"y2":1}}]},"dependencies":[],"layerRefBindings":[]},
  {"type":"addFxScene3DArmatureConstraint","compositionId":"main","layerId":1,"itemId":60,"constraint":{"type":"transform","node":"forearm_twist.R","operation":{"type":"copyRotation","id":36,"influence":1,"target":{"id":37,"target":{"type":"modelNode","model":60,"node":"hand.R"},"offset":[0,0,0],"offsetSpace":"world"},"axes":[false,true,false],"eulerOrder":"YXZ","ownerSpace":"restLocal","targetSpace":"restLocal"}}}
]
```

- `collision` keeps the hand outside capsules derived from the body itself: one
  per listed bone, from the bone toward the skin weighted to it, as thick as the
  torso's core. With the spine bones it pushes the IK-reached hand back out of
  the torso whenever the control passes too close, all through the reach.
- `shrinkwrap` onto the mesh itself (item 20, which the armature deforms) reads
  the skin as the IK left it. `joints` keeps only the triangles weighted most
  to those bones among the bones that deform them (a non-deform bone's group
  never counts), so the hand never wraps onto its own arm. `outsideSurface`
  with `distance` 5 (about half the hand's thickness) puts the wrist exactly
  that far off the skin: resting on it, neither inside nor floating. Its
  influence rises over the last 40% of the reach (0.85–1.35 s), once the hand
  is in front of the chest, and falls over the first 40% of the return: rising
  earlier turns the hand toward a chest it is still far from.
- `trackNormal` `negativeZ` turns the hand so its −Z follows the chest's
  normal. A fitted right hand's −Z is the back of the hand (its Z points out of
  the palm, which finger landmarks place and which is otherwise taken to lie
  across the arm in the character's frontal plane), so the palm lies flat on
  the chest instead of edge-on.
- The `transform` entry copies the hand's twist about its bone (its Y, in
  `restLocal`, Blender's Local Space) onto `forearm_twist.R`, the twist bone
  along the wrist half of the forearm. However far the shrinkwrap turns the
  hand, the turn then spreads along the forearm instead of wringing the skin
  at the wrist into a pinch. It goes last: it reads the hand's final turn.
- List every bone the chest's skin is weighted most to. Generated weights can
  give part of a pectoral to `upper_arm.L` or a shoulder; a triangle weighted
  most to an unlisted bone is not part of the surface. If the wrist lands off
  to one side of where the control is, add the bone that owns the skin there.
- Place them after the IK (`addFxScene3DArmatureConstraint` appends): an entry
  reads the pose the entries before it leave.

Check the hold for contact, not only the filmstrip:

```sh
tsrct evaluate --project scene.tsrct --time-ms 1500 --report scene3d.mesh \
  --target scene3d:main:1/20 > .tesseract-work/hold-mesh.jsonl &&
  tsrct preview --project scene.tsrct --time 1.5 --output .tesseract-work/hold-close.png \
    --clay scene3d:main:1/20 --views side,top
```

- `surfaceIntersections` lists where the posed skin crosses itself. An entry
  whose `point` and `bounds` lie on the chest, or along the forearm or upper arm
  against the torso, means the arm sinks into the body there; raise `distance`,
  list the bone that owns that skin in `joints`, move Heart forward or the hold
  pole further out. One entry inside the bent elbow is the arm's own skin
  folding, as a real elbow does.
- The side and top clay views show the palm flat on the chest over the heart
  (below the collarbone, left of the sternum), the forearm in front of the
  chest, the elbow down and out from the torso's side and the wrist without a
  pinch; the front view hides most of this. For a closer look, filmstrip the
  hold from a copy of the project with its camera moved near the chest
  (orthographic, its scale about a third of the body's height), from the side
  and from above.

Then check the motion between keys, on a copy so the shot keeps no helpers. Small
markers follow the elbow (`forearm.R`'s head), the wrist (`hand.R`'s head) and a
point about 0.04 H along the hand (`offset` `[0,8,0]` in `target` space: along
the bone's own +Y). Save as `markers.json`:

```json
[
  {"type":"addFxScene3DFragment","compositionId":"main","layerId":1,"data":[{"type":"mesh","id":900,"name":"Marker","geometry":{"type":"box","size":[2,2,2]},"regions":[{"key":"primary","name":"Primary"},{"key":"side","name":"Side"}]}],"items":[
    {"type":"Mesh3D","id":91,"parentId":null,"name":"Elbow marker","dataId":900,"packing":"whole","transform":{"position":[0,0,0],"relationships":{"constraints":[{"type":"copyPosition","id":910,"targets":[{"id":911,"target":{"type":"modelNode","model":60,"node":"forearm.R"},"offset":[0,0,0],"offsetSpace":"world","weight":1}]}]}},"materialSlots":[{"id":912,"name":"Marker","binding":{"id":913,"inputs":{"baseColor":{"type":"constant","value":[1,0,0]}}}}],"regionSlots":[{"region":"primary","slotId":912},{"region":"side","slotId":912}]},
    {"type":"Mesh3D","id":92,"parentId":null,"name":"Wrist marker","dataId":900,"packing":"whole","transform":{"position":[0,0,0],"relationships":{"constraints":[{"type":"copyPosition","id":920,"targets":[{"id":921,"target":{"type":"modelNode","model":60,"node":"hand.R"},"offset":[0,0,0],"offsetSpace":"world","weight":1}]}]}},"materialSlots":[{"id":922,"name":"Marker","binding":{"id":923,"inputs":{"baseColor":{"type":"constant","value":[1,0,0]}}}}],"regionSlots":[{"region":"primary","slotId":922},{"region":"side","slotId":922}]},
    {"type":"Mesh3D","id":93,"parentId":null,"name":"Hand marker","dataId":900,"packing":"whole","transform":{"position":[0,0,0],"relationships":{"constraints":[{"type":"copyPosition","id":930,"targets":[{"id":931,"target":{"type":"modelNode","model":60,"node":"hand.R"},"offset":[0,8,0],"offsetSpace":"target","weight":1}]}]}},"materialSlots":[{"id":932,"name":"Marker","binding":{"id":933,"inputs":{"baseColor":{"type":"constant","value":[1,0,0]}}}}],"regionSlots":[{"region":"primary","slotId":932},{"region":"side","slotId":932}]}]}
]
```

```sh
cp scene.tsrct .tesseract-work/motion.tsrct &&
  tsrct project apply --project .tesseract-work/motion.tsrct --actions markers.json &&
  tsrct evaluate --project .tesseract-work/motion.tsrct --checks scene3d.motion \
    --check-arg scene3d.motion:max-speed=0.35 --target scene3d:main:1/92 \
    --start-ms 0 --duration-ms 3000 &&
  tsrct evaluate --project .tesseract-work/motion.tsrct --report scene3d.items \
    --target scene3d:main:1/91 --target scene3d:main:1/92 --target scene3d:main:1/93 \
    --start-ms 0 --duration-ms 3000 --fps 10 > .tesseract-work/arm-path.jsonl
```

- **Speed.** The motion check measures the wrist marker on screen, in frame
  pixels per second. `max-speed` is a fraction of the frame's width per
  second: set it to half the body's on-screen height (its `frameBounds` in a
  `scene3d.items` report at 0 s) divided by the frame's width (0.35 for a body
  760 px tall in a 1080 px frame), so `tooFast` flags a reach faster than about
  half a body height per second. Slow the
  reach (move Heart's and the return's keys later) until it passes or nearly
  does.
- **Transit.** Read each sample's marker positions (the last column of each
  `worldMatrix`; world +Y is down) and check that the elbow never rises above
  its height at 0 s by more than about 0.02 H, and that the angle between the
  forearm (elbow to wrist) and the hand (wrist to the hand marker) stays below
  about 30°:

  ```sh
  python3 - .tesseract-work/arm-path.jsonl <<'EOF'
  import json, math, sys
  rest = None
  for line in open(sys.argv[1]):
      record = json.loads(line)
      items = record.get("reports", {}).get("scene3d", {}).get("items")
      if not items:
          continue
      at = {i["target"]["item"]: [row[3] for row in i["worldMatrix"][:3]] for i in items}
      elbow, wrist, hand = at[91], at[92], at[93]
      rest = elbow[1] if rest is None else rest
      a = [w - e for w, e in zip(wrist, elbow)]
      b = [h - w for h, w in zip(hand, wrist)]
      cos = sum(x * y for x, y in zip(a, b)) / math.hypot(*a) / math.hypot(*b)
      print(record["timeMs"], "elbow rise", round(rest - elbow[1], 1),
            "wrist bend", round(math.degrees(math.acos(max(-1, min(1, cos))))))
  EOF
  ```

  An elbow that rises in transit with the forearm hanging from it reads as a
  hooked wrist even when the hand is in line with the forearm: the pole is
  being swept across (key it as above), or Mid is too low or too close to the
  shoulder. A wrist bend means an entry turns the hand away from the forearm
  while it travels, usually the shrinkwrap rising too early.

### 5. Curl the fingers onto the chest

With finger landmarks in step 1 (`index`/`index_tip`, `middle`/`middle_tip`,
`ring`/`ring_tip`, `pinky`/`pinky_tip`, `thumb`/`thumb_tip` per side, each a
knuckle and a point just inside the fingertip) the rig has three bones per
finger, `f_index.01.R` to `f_index.03.R` and so on. Step 4's `trackNormal` lays
the hand flat on the chest; its fingers follow the chest's curve when each gets a
goal bone at its tip, carried by the hand and deforming nothing, that wraps onto
the chest, with an IK chain reaching it. For the index finger, with the tip
landmark `[-112,-54,-4]`:

```json
[
  {"type":"editFxScene3DArmature","compositionId":"main","layerId":1,"dataId":61,"operation":{"type":"addBone","bone":{"name":"index.goal.R","parent":"hand.R","head":[-112,-54,-4],"tail":[-115,-54,-4],"deform":false}}},
  {"type":"addFxScene3DArmatureConstraint","compositionId":"main","layerId":1,"itemId":60,"constraint":{"type":"shrinkwrap","id":40,"node":"index.goal.R","influence":0,"target":{"item":20,"joints":["spine","spine.001","spine.002","shoulder.L","shoulder.R"]},"distance":2}},
  {"type":"addFxScene3DArmatureConstraint","compositionId":"main","layerId":1,"itemId":60,"constraint":{"type":"ikChain","id":41,"node":"f_index.03.R","chainCount":3,"influence":0,"target":{"id":42,"target":{"type":"modelNode","model":60,"node":"index.goal.R"},"offset":[0,0,0],"offsetSpace":"world"}}}
]
```

- The goal's head is the fingertip at rest and its tail a little further along
  the finger. As a child of `hand.R` it rides with the hand; its shrinkwrap
  (`distance` about the finger's radius) moves it onto the chest under the
  fingertip, and the IK chain bends the finger's three bones so its tip
  reaches it, curling the finger onto the surface. Key both influences as the
  hand's shrinkwrap is keyed.
- Repeat for the middle, ring and pinky fingers with their own ids. These
  entries come after the hand's shrinkwrap, so the goals read the hand where it
  rests. Add every finger's goal shrinkwrap before the fingers' IK chains: the
  result is the same (the chest `joints` leave the finger skin out), and
  consecutive goal wraps share one evaluation of the skin, while an IK chain
  between them turns finger bones and makes the next wrap evaluate it again.
- A body without finger landmarks has a single `hand.R` bone; skip this step.

### 6. Pose a bone by hand

A bone control is a model node whose `source` is the bone name, applied by a
`localTransform` pose entry. This leans the upper spine forward 25°; the hand,
following `spine.002`, stays on the chest:

```json
[
  {"type":"addFxScene3DModelNode","compositionId":"main","layerId":1,"itemId":60,"node":{"id":70,"source":"spine.001","mode":"additive","transform":{"position":[0,0,0],"scale":[100,100,100],"rotation":{"type":"euler","order":"XYZ","orientation":[0,0,0],"rotationX":25,"rotationY":0,"rotationZ":0}}}},
  {"type":"addFxScene3DModelPoseEntry","compositionId":"main","layerId":1,"itemId":60,"entry":{"type":"localTransform","control":70}}
]
```

Key a control like any item property: `setFxAnimator` with a `styleProperty`
target on `itemId` 70 and `propertyName` `rotationX` (also `rotationY`,
`rotationZ`, `position`, `scale`, `anchorPoint`). A control without a pose entry
does nothing. Change one later with `updateFxScene3DModelNode` (the complete
node, same id and source).

## Retarget a clip onto the rig

To play an imported character's clip (Mixamo, a Rigify export, a UE mannequin) on
this armature, `tsrct project prepare` a `prepareScene3dModelRetarget` request with
the source Model3D, a `frameRate`, a joint `map` preset (`rigify` is the biped
template's bone names) and any explicit `pairs`, then `project apply` the
`retargetFxScene3DModelClip` action it prints. The result is ordinary keyed bone
controls, so constraints and drivers still run after it. Pose the armature like the
source's rest and apply it as rest first when the rests differ (an A pose against
a T pose), and lock planted feet with `twoBoneIk` afterwards. The
[armature action reference](scene3d-armature.md#retarget-a-clip)
gives the request, the report and the IK cleanup.

## Fix a Model3D's skin weights

An imported or rigged Model3D that bends badly (a crease, a sleeve pulled
by the wrong bone) is fixed without a new asset: `tsrct project prepare` a
`prepareScene3dModelSkinWeights` request naming the Model3D and a list of
vertex-group operations, then `project apply` the
`setFxScene3DModelSkinWeights` action it prints. Groups are joint node
names; select vertices with `nodes` and a model-space (metres, +Y up)
`sphere` or `box` around the bad joint. Typical fixes: `smoothVertexGroup`
around a creased elbow, `assignVertexGroup` (`replace`/`add`/`subtract`)
then `normalizeAllVertexGroups` with the good bones locked
(`lockVertexGroup`), `mirrorVertexGroup` to copy a fixed side, and
`pruneVertexGroups` to drop stray small weights. Render the bend again to
check. The edits live in the project; regenerating the rig keeps them when
the mesh is unchanged and otherwise fails, listing them. The
[armature action reference](scene3d-armature.md#edit-a-model3ds-skin-weights)
gives every operation and field.

## Drive a bone or a corrective

Blender's drivers are `addFxScene3DDriver`: a property set every frame from other
properties or bone transforms instead of keys. This nods the head as the right
elbow bends during the reach (a neck control, then a driver setting its `rotationX`
to a quarter of the forearm's bend):

```json
[
  {"type":"addFxScene3DModelNode","compositionId":"main","layerId":1,"itemId":60,"node":{"id":71,"source":"neck","mode":"additive","transform":{"position":[0,0,0],"scale":[100,100,100],"rotation":{"type":"euler","order":"XYZ","orientation":[0,0,0],"rotationX":0,"rotationY":0,"rotationZ":0}}}},
  {"type":"addFxScene3DModelPoseEntry","compositionId":"main","layerId":1,"itemId":60,"entry":{"type":"localTransform","control":71}},
  {"type":"addFxScene3DDriver","compositionId":"main","layerId":1,"driver":{"id":72,"target":{"itemId":71,"propertyName":"rotationX"},"type":"scripted","expression":"degrees(bend) / 4","variables":[{"name":"bend","type":"transformChannel","target":{"type":"modelNode","model":60,"node":"forearm.R"},"channel":"rotationX","space":"restLocal"}]}}
]
```

- `restLocal` is Blender's Local Space: `bend` is the forearm's own bend in radians
  from its rest, whatever turns it (keys, IK or constraints), so the IK's elbow
  drives the nod. The expression reads the variables and `time` (content seconds).
- For an elbow corrective, sculpt it at the bent pose (`addCorrectiveShapeKey` with
  `pose`) and drive its `weight` (target the shape key's id, property `weight`) with
  `clamp(degrees(bend) / 90)` instead of keying it; `clamp` keeps the weight in 0–1,
  which a shape key weight itself does not.
- A driver may not turn a bone above or at the one it reads (a driver on
  `spine.001` reading `forearm.R` would move what it reads): it is skipped and the
  pose query reports the cycle. Check driver values with the pose query's
  `drivers` and the result with `tsrct preview --clay` at a bent time.
- The [armature action reference](scene3d-armature.md#drive-a-property)
  lists every variable type, space, the expression functions and the driver curve.
- `.blend` import keeps Blender's drivers of bone location, Euler rotation and scale,
  shape-key values and bone-constraint influence (Blender's `frame` becomes
  `time * fps + frame_start`); a bone an action keys, quaternion bone rotations and
  Python expressions keep the saved value with a `driver` diagnostic. Blender export
  writes drivers of Armature3D bone controls, joint-constraint influence and Mesh3D
  shape-key weights back as Blender drivers (`time` as `(frame - 1) / fps`); read the
  `export_driver` diagnostics for the rest.

## Bone axes

A bone's +Y runs from its `head` to its `tail`. Its X and Z are the same bone's in
Blender, turned by `roll` (radians) about Y: `roll` is exactly Blender's roll. A bone
pointing up with roll 0 has X along +X and Z toward the viewer (−Z). `rigFxScene3DMesh` sets each roll so that **X is the bend axis**:
a positive `rotationX` on a control flexes the joint (a forearm swings forward, a
shin back, the spine and neck forward), `rotationY` twists the bone along its
length and `rotationZ` swings it across its bend plane. For a character facing −Z
with its left at +X, the spine, neck and head bones run up, so their axes are +X
the character's left, +Y up and +Z its front. Read a bone's `head`, `tail` and
`roll` with `project inspect` (the armature Data in the layer's `scene.data`).

## Constraints on bones

`addFxScene3DArmatureConstraint` takes the Model3D constraint kinds and fields
with bone names: `node` is the owning bone (`tip` for `twoBoneIk`), and `mid` and
`root` name its ancestors. Bindings
read a bone as `{"type":"modelNode","model":<Armature3D id>,"node":"<bone name>"}`,
and any other item can follow a bone with the same binding (a prop in a hand).
The [armature action reference](scene3d-armature.md#pose-and-constrain)
lists the fields of each kind:

| Blender | Tesseract |
| --- | --- |
| IK, chain length 2, with a pole | `twoBoneIk` (`tip`, `target`, `pole`) |
| IK on a longer chain, pole angle, Use Tail | `ikChain` (`chainCount`, `poleAngle`, `useTail`, `iterations`) |
| Damped Track, Track To | `dampedTrack`, `lookAt` with `up` |
| Stretch To | `stretchTo` |
| Limit Rotation, Limit Location | `limitRotation`, `limitLocation` (`ownerSpace` `pose`, `localWithParent`, `restLocal` are Blender's Pose, Local With Parent and Local) |
| Copy Location, Rotation, Scale, Transforms | `transform` with a copy operation |
| Limit Distance | `limitDistance` (`target`, `distance` in world pixels, `limitMode`) |
| Shrinkwrap (also onto the character's own mesh) | `shrinkwrap` (`target` `{item, joints}`, `wrapMethod`, `wrapMode`, `distance`, `trackNormal`), as in step 4 |
| No equivalent: keep a bone out of the body | `collision` (`target` `{item, joints}`, `distance`): capsules derived from the listed bones and their skin, as in step 4; the Blender export omits it |

`removeFxScene3DArmatureConstraint` and `moveFxScene3DArmatureConstraint` remove and
reorder bone constraints. Scene3D runs constraints in list order, so a
`limitRotation` on a chain bone listed after its IK clamps the solved joint.
Blender does not: it solves an IK chain after its bones' own constraints, so
such a limit never clamps the IK there, and the Blender export omits it (see
the export ordering rule in
[scene3d-armature.md](scene3d-armature.md#export-to-blender)). Blender limits
an IK chain with its bones' IK limits, which Scene3D does not have: the
`.blend` import notes them and lets the bones turn freely. Every constraint's `influence` keys like the IK's above.

## See the skeleton and the posed shape

- `tsrct preview` draws every visible armature's bones as gray octahedra at their
  posed transforms; exports and filmstrips do not, so use a one-frame
  `filmstrip` for a clean beauty frame. A mesh in front hides the bones inside
  it; without finger landmarks a fitted `hand` bone continues the forearm by
  its length, so it can poke out of a short hand in previews. `--highlight-bone scene3d:main:1/60=hand.R` (repeatable)
  draws one in light blue, and rejects a name that is no bone of that armature.
- `tsrct preview --clay scene3d:main:1/20 --time T` shows the deformed mesh as
  posed at `T`, alone and in clay, from fixed views: use it to judge contact and
  joint deformation without lighting or a camera in the way.

## Bake a pose or make it the rest

- `applyFxScene3DMeshModifiers` with `"time"` and `count` set to the `armature`
  modifier's position + 1 bakes it (and any before it) into the mesh as that
  time draws it; the vertex groups stay. Without `count` it bakes the whole stack.
- `applyFxScene3DArmaturePoseAsRest` makes the pose at `time` the armature's rest.
  The mesh does not change, so apply its `armature` modifier at the same time
  first, then apply the pose as rest, then add the modifier back with
  `addFxScene3DMeshModifier` and `"index":0`, so the modifiers after it still
  act on the posed mesh.

## Rigs converted from a skinned model

A host's Make Editable on a skinned `Model3D` (not a `tsrct` command) turns its
skeleton into an `Armature3D` and each skinned part into a Mesh3D with vertex
groups and an `armature` modifier, as Blender's glTF importer does. Its bones
keep the glTF joints' rest frames, with a static `deform: false` bone for the
skeleton's parent node. Its bone controls and constraints are in bone space:
against the model's node controls, Y and Z of positions and Euler angles are
negated, axis selectors swap `positiveY`/`negativeY` and `positiveZ`/`negativeZ`,
and Y and Z limits are negated and swapped. The model's clips, and controls
or constraint influences that scene drivers set, arrive baked as `replace`
bone controls with keys; the drivers stay on the model. Pose and constrain it like any armature
above.

## Rigs imported from Blender

`tsrct-conv convert scene.blend --to tesseract` imports an armature and the
meshes it deforms as an `Armature3D` (inside a Group3D frame named after the
armature object) and Mesh3D items with vertex groups and an `armature`
modifier. Bones keep Blender's names, parents, axes and Deform flags, so
bone controls and constraint axes read exactly as in Blender (`positiveY`
along the bone). The Blender pose and active action arrive as `replace` bone
controls with keys. Blender drivers on the rig become scene drivers that set
`additive` bone controls (holding the bone's saved channels) and the meshes'
shape key weights. `--rigged-meshes model` keeps the rig in a packaged
`Model3D` instead; read the `rigged_mesh` report (vertex count and inline
bytes per mesh) to choose. A `rig_representation` diagnostic names a rig that
stayed in the model (collection instances, bone-parented objects, NLA tracks).

## Blender equivalents

| Blender | Tesseract |
| --- | --- |
| Armature object, Edit Mode bones | `Armature3D` item and its `armature` Data; `editFxScene3DArmature` adds, renames, reparents and removes bones |
| Rigify metarig + Parent with Automatic Weights | `rigFxScene3DMesh` (or `fitTemplate`, `generateFxScene3DArmatureWeights` and `addFxScene3DMeshModifier` step by step) |
| Armature modifier, Preserve Volume | `armature` modifier, `preserveVolume` |
| Pose Mode bone transforms and keys | bone controls in `nodes` with `localTransform` pose entries, keyed by `setFxAnimator` |
| Apply Armature modifier, Apply Pose as Rest Pose | `applyFxScene3DMeshModifiers`, `applyFxScene3DArmaturePoseAsRest` |
| Bone display, selected bone | preview bones, `--highlight-bone` |
| Retarget an action onto another skeleton | `prepareScene3dModelRetarget`, then `retargetFxScene3DModelClip` |
| Weight Paint tools on a skinned model (Assign, Smooth, Normalize, Normalize All, Mirror, Lock, Clean, Limit Total) | `prepareScene3dModelSkinWeights` operations, then `setFxScene3DModelSkinWeights` |
| Drivers (Single Property, Transform Channel, Rotational Difference, Distance; Averaged, Sum, Scripted, Min, Max; driver F-curve) | scene `drivers`: `addFxScene3DDriver` with `singleProperty`, `transformChannel`, `rotationalDifference`, `distance`; `average`, `sum`, `scripted`, `min`, `max`; `curve` |
