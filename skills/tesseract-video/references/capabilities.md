# Capability map for Tesseract

This skill uses the installed Tesseract CLI and its version-matched schemas.
Instructions describe intent; exact fields come from the installed action schema
and document schema (editable JSON).
Save them with `project schema` and `project schema --document`, and look up
fields as [local operation](local-operation.md) describes.
A successful save is not proof
that every requested combination renders correctly; inspect the actual result.

| Area | Tesseract mechanism | Read |
|---|---|---|
| Footage editing | Imported Video layers; independent source/active ranges, source audio, transform and framing | [native authoring](native-authoring.md), [FX authoring](fx-authoring.md#local-footage) |
| Compositing | Native text, shapes, groups, media, masks, adjustments, and effects supported by the document schema | [FX authoring](fx-authoring.md) |
| Motion graphics | Editable keyframe actions, procedural scripts, and coordinated groups | [motion](motion.md), [motion design](motion-design.md) |
| Motion tracking | 2D point tracking of footage (move, and with two or more points turn and scale); attach a layer to the points, stabilize on them, or keep them centered | [motion tracking](motion.md#motion-tracking) |
| Type | Local TTF/OTF/TTC import, editable text, paragraph layout and schema-supported text animators | [text](fx-authoring.md#text-with-an-available-font) |
| Captions | Editable phrase text layers with actual words/timing from supplied or verified material | [bottom captions](fx-authoring.md#bottom-captions) |
| Color grading | Primary, wheels, curves, Creative LUT (`.cube`), log Input Transform, hue/saturation/luminance selections, opt-in ACES color management (ACEScct grading, ACES 2.0 SDR/HDR output, built-in camera input transforms); measured from rendered frames | [color grading](color-grading.md) |
| Custom effects | Bounded premultiplied-alpha WGSL with declared parameters and layer texture inputs | [custom shader contract](custom-shader.md) |
| Audio | Embedded video sound; imported Audio layers, source timing, linear gain and envelopes | [audio and timing](audio-and-timing.md) |
| Audio processing and mixing | A mixer on every track, Audio and Video layer and the master, with insert effects, sidechain ducking and automation; stems, a loudness and stereo report, a spectrogram and waveforms from `export-audio`; waveform PNGs and mono listening copies | [mixer](daw-mixer.md), [automation](daw-automation.md), [waveform editing](waveform-editing.md) |
| Music production | Tracks and audio clips; MIDI clips playing subtractive and FM synth, sampler and drum-kit instruments; tempo and time signatures; tempo, beat and downbeat detection of any audio; `.mid` import and export; procedural WAV accents | [tracks](daw-tracks.md), [MIDI](daw-midi.md), [sound design](sound-design.md) |
| Spatial audio | Binaural placement and movement for headphones, with optional Doppler; goes great with a 3D scene | [mixer](daw-mixer.md), [spatial audio](sound-design.md#spatial-audio-for-headphones) |
| Inspection/output | PNG preview, labeled project/solo filmstrips, H.264/AAC MP4, ProRes 4444 MOV (transparent with silent solo), HEVC HDR (PQ/HLG) MP4 and PQ PNGs | [local operation](local-operation.md), [filmstrip review](filmstrip-review.md), [HDR](hdr.md) |
| 3D scenes | A Scene3D layer with cameras, lights, meshes, imported `.glb`/`.blend` models, materials and environment; keyframes and scripts on scene item properties; model rig, clip and cloth preparation inside `project apply` | [Scene3D basics](scene3d-basics.md), [recipes](scene3d-recipes.md), [Blender map](scene3d-blender.md), [Scene3D properties](scene3d-properties.md) |

## Current boundaries

- A document owns one FX composition. Use groups for scenes and Video layers for
  cuts, not `baseVideoTrack`, `fxCompositions`, or caption/audio tracks.
  DAW tracks are different: they are Track layers inside that composition.
- Import packages local MP4/MOV/M4V footage, TTF/OTF/TTC font files, and
  3D `.cube` LUTs.
  A 3D-enabled CLI also packages models, IES photometry, cloth point caches
  and HDR environment images; see [Scene3D basics](scene3d-basics.md).
  Installed system fonts are not discovered
  automatically. Audio and images use [media import](media-import.md).
  Import helper-generated files before placing layers.
- Export writes H.264 MP4 or ProRes 4444 MOV at 720p, 1080p, or 4K and
  any positive integer frame rate (default: 1080p/30/MP4), for the whole
  timeline or a segment. MP4 bitrate scales automatically. Inspect the encoded
  output before delivery.
  Export a timeline segment with `--start-ms` and/or `--duration-ms`.
  `export-audio` writes only the mix, as a WAV, without rendering video.
  With `--stems`, `--report`, `--spectrogram` and `--waveforms` it also writes
  each bus's stem, a loudness report with each bus's stereo correlation, mono
  fold-down loss and detected tempo, a spectrogram and each bus's waveform from
  the same render. `detect-tempo` gives a file's or an Audio layer's tempo, beats
  and first downbeat. `sample-zone` gives a sample's trim, gain, root note
  and tuning for a sampler zone, and a sustain loop, or a zone per slice of a
  break.
- Canvas choices are listed in [local operation](local-operation.md). A bottom
  shape or the document's `backgroundColor` sets the background.
- Native masks/mattes, effects, and supported 3D layer transforms are available
  only as allowed by the installed schema. `personMatte` and `depthMatte` run
  local models that the CLI downloads and caches the first time a render uses
  them, so that render needs network access; do not install models yourself. Check a real
  matte frame before planning around it. Do not approximate a person with a
  hand-drawn silhouette.
- JS animation is not HTML/React rendering.
  3D transform properties tilt ordinary 2D layers; meshes, imported models,
  rigging and cloth are Scene3D items (see [Scene3D basics](scene3d-basics.md)).
  For path-traced CLI previews and exports, follow [renderer selection](scene3d-basics.md#choose-the-renderer). Browser and iOS playback use raster.
- The CLI edits and renders the media you give it. It does not generate footage
  or avatars, transcribe speech, or remove reverb with a dedicated model.
- Audio processing is native: insert effects and automation on mixer channels,
  with exact fields in the action schema, including noise reduction against a
  profile `learn-noise` measures and compressors keyed by another track or
  layer for ducking. There is no dereverberation; it uses a local FFmpeg
  derivative imported as audio; see [speech cleanup](speech-cleanup.md). A
  document with tracks, MIDI or mixer settings may not open in a later CLI
  build.
- CLI setup follows [installation](installation.md).
- Optional audio helpers need
  Python 3.9+ and local FFmpeg/ffprobe. Font import requires a local TTF/OTF/TTC file;
  subsequent rendering uses the document's packaged bytes.

## Look up only what the edit needs

Look up only the specific layer, property, effect, or action definition, as
[local operation](local-operation.md) describes; never read a whole schema.
Preserve existing fields and animation relationships.
Use action batches where the action schema covers the edit, and direct document
JSON edits otherwise.
The action schema includes only supported standalone operations; use
checkout/commit for the document JSON. Use the installed CLI’s schemas and available tools.
If the requested feature is unavailable, explain the specific
limit, propose the closest supported approach and continue the supported work in
Tesseract. Use another engine for that part only when the user asks for it.
