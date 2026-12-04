# Convert files from other editing tools

The separate `tsrct-conv` CLI converts between `.tsrct` and other editing tools’
project formats, such as Adobe Premiere Pro and After Effects. Check the
[Tesseract Converter repository](https://github.com/mirage-hq/Tesseract-Converter)
for current supported formats and conversion directions, installation, usage,
releases, and known limitations. The converter is installed and versioned
separately from the Tesseract plugin and `tsrct` rendering CLI.
The converter also turns a Blender `.blend` into the model glb that Scene3D
renders (`tsrct-conv model scene.blend --output scene.glb`). A 3D-enabled
`tsrct` accepts the `.blend` directly in `project import-asset --kind model3d`,
so use the converter only when you need the glb itself. The Tesseract: 3D
Scenes skill places the imported model.

To import the saved Blender scene as a project instead, use
`tsrct-conv convert scene.blend --to tesseract --output converted`
(optional `--pixels-per-meter 100`). Objects become editable Scene3D items
(Mesh3D, Group3D, Camera3D, Light3D) with sampled keys. An armature and the
meshes it deforms become an editable `Armature3D` and Mesh3D items with vertex
groups and an `armature` modifier; `--rigged-meshes model` packages them as one
Model3D instead (see the 3D skill's rigging reference).
`tsrct-conv inspect scene.blend` lists the saved scene.
`tsrct-conv convert project.tsrct --to blender --output exported` writes a
project's Scene3D content back to a `.blend`, rigs included. Both directions are
best effort and report what they omit or approximate; consult the Blender support
ledger before relying on fidelity.
Project exports choose their own frame rate.

For glTF 2.0 `.gltf`/`.glb`, use
`tsrct-conv convert scene.gltf --to tesseract --output converted`.
Geometry, skins and morphs stay in a canonical model; materials and variants are
editable Scene3D records, with node-attached cameras/lights. Options:
`--scene INDEX`, `--canvas WxH`, `--pixels-per-meter N`,
`--clip NAME|INDEX|none`, `--duration-ms N`, and
`--lighting-mode standard|unitless|raw`. `inspect scene.glb` lists scenes.
External resources must be inside the source directory. Re-export Draco/meshopt
or KTX2 without compression; WebP is decoded to PNG. This route is import-only;
render fidelity is unmeasured. Consult `docs/gltf-support.md` in the converter.

Conversions may omit or approximate features, so the result can look or behave
differently from the source. Use conversion diagnostics and the repository’s
support documentation to understand those differences. A later converter release
may improve the result without a schema or renderer change.

For compatibility questions or unexpected output, see
[versions and compatibility](versions.md). Keep the original source when converting.
