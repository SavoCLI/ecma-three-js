# Draw calls: batching, merging and instancing

Load when: draw calls, batching, merging geometry, InstancedMesh, BatchedMesh, draw call budget, many meshes, performance profiling renderer.info.

## Rule

Draw calls are CPU/GPU dispatch cost multiplied by objects. Collapse
them by sharing materials and geometry: static merges for fixed
scenery, `InstancedMesh` for repeated items, `BatchedMesh` for varied
geometry under one material. Count draws with `renderer.info.render.calls`
before and after, every time.

## The ladder

1. **Share materials and geometries** across meshes. Identical
   material + geometry is the prerequisite for every technique below;
   per-mesh cloned materials defeat batching by construction.
2. **Merge static geometry** (`BufferGeometryUtils.mergeGeometries`)
   for immovable scenery with one material. Attributes must match
   across inputs (position/normal/uv minimum). Merged meshes move and
   cull as one unit, so partition merges by behaviour/visibility, not
   the whole level.
3. **`InstancedMesh`** for one geometry repeated with per-instance
   matrices (and optional `setColorAt` colours): one draw call for
   thousands of items. Per-instance updates write `instanceMatrix`
   and set `needsUpdate` (range updates where the API supports them).
4. **`BatchedMesh`** for many *different* geometries sharing one
   material: register geometries, place instances, it emits grouped
   draws with per-instance transforms/colours and internal sorting
   options. The right tool for props-of-many-shapes scenes.

## Frustum culling interactions

- One merged/instanced draw culls as one bounds: set bounds honestly
  (`computeBoundingSphere()` covering all instances) or the whole
  batch vanishes at screen edges. `frustumCulled = false` is the
  deliberate, measured alternative for always-visible batches.
- Batching and culling trade off: partition batches by spatial cell or
  visibility behaviour so culling still removes meaningful work
  (see `culling-lod-and-levels.md`).

## Boundaries

Transparency sorts per object; batched/instanced transparency sorts as
units and can artifact. Opaque batching is the safe default; glassy
things stay individual. Dynamic per-instance behaviour (skinned,
per-instance animation) may need custom shaders
(see `../shaders/custom-shaders-onbeforecompile.md`) or individual meshes.

## Check before merging

- Draw calls measured before/after (renderer.info), in the shipped build.
- Materials/geometries shared, not cloned per mesh by accident.
- Culling bounds correct for merged/instanced draws.
- Transparency sorting verified visually for batched sets.
