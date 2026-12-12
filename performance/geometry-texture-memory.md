# Geometry, texture and GPU memory discipline

Load when: GPU memory, dispose, texture compression, KTX2, mipmaps, anisotropy, render targets, memory leaks WebGL.

## Rule

GPU resources are finite, invisible to the JS GC, and freed only by
`dispose()`. Every geometry, texture, material program, and render
target has an owner and a disposal path; leaks present as "the tab
slowly dies after an hour".

## Disposal discipline

- Removing a mesh from the scene does **not** free its geometry/
  material/textures. Call `dispose()` when the last user is gone:
  geometries and textures emit dispose events the renderer listens to;
  materials release programs when no longer used.
- Shared resources are disposed once, by their owner, after all users
  detach. Reference-counted assets (your asset manager) beat ad-hoc
  dispose calls scattered through scene code.
- Render targets (post-processing, shadow maps, cubemap captures)
  allocate framebuffers: `setSize`/dispose on resolution or owner
  changes, and never allocate per frame in effects.

## Texture budgets

- Ship compressed textures for large imagery: KTX2/Basis where the
  pipeline supports it, sensible max sizes per texture role (UI vs
  hero vs background), and `generateMipmaps`/anisotropy set by use
  (floor grazing angles want anisotropy; icons do not).
- Colour space and format are correctness: maps intended as data
  (normal/roughness) stay linear (`NoColorSpace`); albedo maps are
  sRGB. A wrong space looks like a lighting bug and wastes the memory
  anyway.
- Texture atlases collapse many small images into one bind; per-sprite
  textures in a UI scene are draw-call and memory multipliers.

## Geometry budgets

- Vertex counts are budgets per object class (hero, prop, distant
  scenery), enforced by LOD (see `culling-lod-and-levels.md`) and
  loader decimation. Index width (Uint16 vs Uint32) and attribute
  precision are part of the budget (see
  `../geometry/buffer-geometry-essentials.md`).
- Streaming/pooling: level-scoped asset groups load and dispose as
  units; unloading a level that leaks its geometries is a slow-motion
  crash.

## Boundaries

Browser GPU memory limits vary by device; integrated GPUs share memory
with the OS. Budgets must be measured on target-class hardware
(`renderer.info.memory` geometries/textures counts are the starting
point, not the whole story).

## Check before merging

- Every created GPU resource has a named owner and dispose path.
- Texture formats/sizes/spaces chosen per role; compression story exists.
- Level/scene teardown exercised in tests or manual QA with memory readouts.
- Per-frame allocations of geometries/render targets: none.
