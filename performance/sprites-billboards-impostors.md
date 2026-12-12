# Sprites, billboards and impostors

Load when: sprites, billboards, impostors, SpriteMaterial, camera facing quads, distant detail substitutes, particle sprites.

## Rule

Impostors trade geometry for textured quads: billboards face the camera
(cylindrical or spherical), camera-facing particles, and distant LOD
impostors keep scenes affordable where real geometry would waste the
frame budget on subpixel detail.

## Shapes

- **`THREE.Sprite`**: single centre-anchored quad, fully camera-facing,
  per-sprite material for colour/rotation/scale. Cheap for markers,
  glows, and floating labels; each sprite is still a draw call unless
  you batch custom points/quads with a shared material.
- **Custom billboard shaders**: quads whose vertex stage extracts
  camera right/up (or applies cylindrical-only yaw alignment) from the
  modelView matrix. One draw for many billboards via `Points` with
  size attenuation or instanced quads; point sprites cap maximum size
  on some drivers, instanced quads do not.
- **LOD impostors**: pre-rendered views (textured cards/octahedral
  impostor atlases) replacing distant meshes. The authoring pipeline
  (capture angles, atlas layout, view-dependent shader selection) is
  the cost, paid once, instead of per-frame geometry.

## Transparency discipline

Billboard effects are usually transparent: depth sorting artifacts,
overdraw, and `depthWrite` choices dominate their cost
(see `../performance/geometry-texture-memory.md` and
`../rendering/color-postprocessing-rendertargets.md`). Additive glows
tolerate unsorted order; smoke and glass do not.

## Boundaries

Impostors fail at close range and oblique angles by design: LOD
transitions need distances where the substitution is imperceptible or
cross-faded. Cylindrical billboards (yaw only) look wrong from above;
spherical ones break ground-anchored objects (trees shouldn't pitch).

## Check before merging

- Billboard mode (full/cylindrical) matches object semantics.
- Many-billboard scenes use batched points/instancing, not Sprite sprawl.
- LOD impostor transition distances tested visually.
- Transparency sort/overdraw measured in the densest scene area.
