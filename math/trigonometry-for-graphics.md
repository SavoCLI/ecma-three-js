# Trigonometry for graphics work

Load when: sin cos tan, atan2, radians degrees, periodic motion, circular motion, trig optimization, lookup tables, MathUtils.

## Rule

Angles in Three.js and WebGL are radians, trig runs on the GPU better
than the CPU for per-vertex work, and per-entity CPU trig in hot loops
deserves the same allocation-and-cost scrutiny as any math. Reach for
`atan2` for angles, dot products for alignment, and precomputed curves
for repeated periodic motion.

## The working set

- **sin/cos pairs** drive circular motion, rotations in 2D planes,
  normals from angles, and wave fields. Compute the pair once:
  `Math.sin` and `Math.cos` of the same angle are separate calls;
  deriving one from the other needs a sign/quadrant decision that
  costs the savings.
- **`atan2(y, x)`** recovers angles from vectors robustly across
  quadrants (unlike `atan(y/x)`); it is the standard way back from a
  direction to a heading. For 3D orientation, prefer quaternion/vector
  ops over atan2 round-trips.
- **dot = cos(angle)** for alignment tests without computing angles:
  facing checks, sun lambert terms, and view-angle falloffs are dot
  products, not `acos` calls. `acos` is expensive and imprecise near
  0/pi: compare dots against thresholds instead.
- **tan** appears in perspective (fov → frustum extents:
  `height = 2 * dist * tan(fov/2)`) and slope work. Keep camera math
  in the projection matrix; CPU tan per frame is for UI/labels, not
  per-vertex work.

## Performance patterns

- Move trig into shaders: per-vertex/per-fragment sin/cos execute on
  GPU lanes in parallel; CPU-side per-entity trig loops are the budget
  to cut first when profiling shows them.
- Precompute periodic curves: orbit positions, easing curves, and wave
  phases from lookup tables filled once (with interpolation if needed)
  beat millions of transcendental calls in particle/field updates.
  Modern JS `Math.sin/cos` are hardware-accelerated and fast; table
  tricks earn their keep only at extreme call rates, measured.
- Hoist angle increments: accumulate phase once per entity per frame
  (`phase += speed * dt`) instead of recomputing from absolute time
  with divisions, and wrap phases to [0, 2π) to keep precision.

## Boundaries and precision

- Degrees-to-radians conversions belong at input boundaries
  (`MathUtils.degToRad`), never scattered through hot code.
- Large absolute angles lose float precision: camera-relative and
  origin-rebased positioning (floating origin for huge worlds) is a
  precision design, not an optimization tweak (see
  `../performance/frustum-culling-and-lod.md` for the related culling side).

## Check before merging

- Radians everywhere inside math code; deg conversions at the edge.
- Dot products used instead of acos for alignment thresholds.
- Per-frame CPU trig inventoried and either GPU-shifted, tabulated,
  or measured acceptable.
- Phase accumulators wrapped; no unbounded angle growth.
