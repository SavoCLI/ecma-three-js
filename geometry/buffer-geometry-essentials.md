# BufferGeometry essentials

Load when: BufferGeometry, attributes, index, interleaved buffers, computeVertexNormals, morph targets, geometry groups, vertex colors.

## Rule

A `BufferGeometry` is typed arrays bound under names (`position`,
`normal`, `uv`, custom attributes) plus an optional index. Everything
about GPU efficiency flows from those arrays: what exists, in what
precision, indexed or not, and whether the CPU ever touches them again.

## The essentials

- **Attributes** are `BufferAttribute` wrappers over typed arrays
  (`Float32Array` positions/normals/uvs, `Uint16/32` indexes).
  `setAttribute('position', new BufferAttribute(arr, 3))` uploads on
  first render. Dynamic data gets `setUsage(DynamicDrawUsage)` and
  partial updates (`updateRanges`/`addUpdateRange`) instead of whole
  buffer re-uploads.
- **Indexed vs non-indexed**: indexed geometry shares vertices (smaller,
  smooth normals at shared verts); non-indexed duplicates vertices per
  triangle (flat facets, more memory). `toNonIndexed()` converts at a
  memory cost; choose per shading need, not by habit.
- **Normals**: `computeVertexNormals()` derives them from winding and
  sharing. Wrong winding flips faces and normals together; flat shading
  is a material flag (`flatShading`) that computes face normals in
  shader derivatives on most materials.
- **Interleaved buffers**: one `InterleavedBuffer` with offset/stride
  views packs position+normal+uv per vertex for cache locality and fewer
  buffer binds. Worth it for custom streaming geometry; built-in
  primitives already use separate attributes acceptably.
- **Groups and multi-material**: `addGroup` ranges let one geometry
  draw with several materials (more draw calls per group). Prefer
  splitting meshes or atlasing over group sprawl for dynamic content.

## Mutation discipline

- After loading/mutating position data on CPU, set
  `attribute.needsUpdate = true` (or an update range) or the GPU keeps
  the old bytes. `computeBoundingSphere/Box` after edits or culling
  tests stale bounds.
- Dispose geometries when scenes unload them (see
  `../performance/geometry-texture-memory.md`); typed arrays held by
  geometry outlive mesh removal otherwise.

## Boundaries

Custom attributes are cheap to add and easy to starve: every extra
attribute is vertex bandwidth every draw. Audit attributes against what
the (custom) shaders actually read.

## Check before merging

- Attribute set matches shader consumption; no dead custom attributes.
- Dynamic buffers declared dynamic and range-updated, not re-created.
- Bounds recomputed after CPU geometry edits.
- Indexed/non-indexed choice justified by shading/storage measurements.
