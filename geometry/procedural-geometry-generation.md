# Procedural geometry generation

Load when: procedural geometry, custom BufferGeometry, parametric surfaces, grids terrains, winding order, generating meshes in code.

## Rule

Generate geometry as explicit typed arrays with correct winding,
indexed sharing where smooth, and bounds computed before first render.
Procedural meshes are data pipelines: the math that builds them is
testable CPU code with GPU consequences.

## Constructing a mesh by hand

- Emit positions/normals/uvs into preallocated
  `Float32Array`s sized from the parameter grid; build the index
  (`Uint32Array` when vertex count exceeds 65535) with consistent
  winding: in Three's right-handed system, counter-clockwise winding
  (seen from the front) yields outward-facing triangles.
- Compute normals analytically when the surface equation allows it
  (planes, spheres, parametric partials); fall back to
  `computeVertexNormals()` for generated grids, accepting smoothing at
  shared indexed vertices.
- Set `index`, bounding sphere/box, and (for morph/skin targets)
  additional attributes before first use, or culling and lighting
  silently use stale/missing data.

## Parametric patterns

- **Grids/terrains**: sample a height function on an (x,z) lattice,
  wrap angle seams (cylinders/spheres need welded seam vertices or
  accepted cracks), and add skirt/edge handling where silhouettes show.
- **Revolution/lathe/extrude shapes**: built-in `LatheGeometry`,
  `ExtrudeGeometry`, `TubeGeometry` cover most cases; custom generation
  earns its queue when the profile/function is domain data (terrain
  from heightmaps, ribbons from paths).
- **Ribbon/tube along paths**: frames along a curve need a stable
  up-vector strategy (parallel transport frames beat naive up-crossing
  at twists); use `Curve.getPoints`/`computeFrenetFrames` aware APIs.

## Performance notes

- Generation cost is paid at load/build time; per-frame geometry
  regeneration (CPU rebuild + GPU re-upload) is the expensive pattern
  to avoid: deform in shaders (displacement) or update ranges instead.
- Resolution is a budget: segment counts multiply vertex counts
  quadratically on grids/spheres; adapt resolution to screen size/LOD
  (`../performance/` guides) rather than generating max detail always.

## Boundaries

Loader-generated geometry (GLTF) follows the same attribute rules; when
customizing loader output, keep its indexing/normal choices unless
measured otherwise. Procedural generation from untrusted parameters
keeps counts bounded, or a parameter becomes a memory DoS.

## Check before merging

- Winding verified visually (front faces) and normals spot-checked.
- Bounds computed; seam/edge cases rendered and inspected.
- Segment counts tied to LOD/screen budgets, inputs bounded.
- No per-frame full geometry regeneration without measured need.
