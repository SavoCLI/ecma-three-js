# Vectors and coordinate spaces

Load when: Vector3, coordinate spaces, world local transformations, transformPoint, transformDirection, normal matrix, dot cross product, allocation-free vector math.

## Rule

Almost every graphics bug is a coordinate-space bug, and almost every
performance bug in math code is allocating `Vector3`s per operation.
Track which space each vector lives in, and write operations into
preallocated result vectors.

## The spaces you will juggle

- **Local/object**: a mesh's own coordinates, before its transform.
- **World**: scene space after parent transforms (`getWorldPosition`,
  `localToWorld`, `worldToLocal`).
- **View/camera**: eye space after the camera transform; lighting and
  view-dependent effects usually want vectors here.
- **Clip/NDC/screen**: post-projection; NDC is [-1, 1] cubed before the
  viewport transform.

Three.js is right-handed with +Y up by convention; cameras look down
their local -Z. `transformDirection` (not `transformPoint`) is for
direction vectors: it normalizes after the upper 3x3, skipping
translation, which is exactly what normals and directions need.

## Allocation-free idioms

```ts
const _v = new Vector3();
const _dir = new Vector3();

// bad (per frame): mesh.localToWorld(new Vector3(0, 0, 1))
// good: module-scope temporaries reused across calls
mesh.getWorldPosition(_v);
mesh.getWorldDirection(_dir); // forward direction, -Z
```

- Methods taking an optional target (`v.addVectors(a, b)`,
  `out.copy(...)`) exist precisely for scratch reuse. Per-frame
  `new Vector3` in loops is GC pressure the renderer did not need.
- Normals are not directions under non-uniform scale: transform with
  the normal matrix (normalMatrix uniform in shaders, or
  `Vector3.transformDirection` with the inverse-transpose in CPU math),
  then normalize.
- Dot/cross are cheap and load-bearing: dot for angles/alignment,
  cross for perpendiculars/surface normals. Normalize only when
  magnitudes will be compared or used as directions; length squared
  comparisons avoid the sqrt.

## Boundaries

Matrix math hides space bugs behind plausible images: things look
almost right. When an effect is subtly wrong (lighting direction,
picking offset, label placement), print vectors in each space before
touching the shader.

## Check before merging

- Every vector in new code has a named space in comments/variables.
- No per-frame `new Vector3/Matrix4/Quaternion` allocations in loops.
- Transform methods match the vector kind (point vs direction vs normal).
- World-space queries use getWorld* / localToWorld explicitly.
