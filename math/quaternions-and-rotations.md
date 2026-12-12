# Quaternions and rotations

Load when: quaternions, Euler angles, slerp, rotation order, lookAt orientation, gimbal lock, angular velocity.

## Rule

Orient with quaternions, interpolate with slerp, and treat Euler angles
as an authoring/display format at boundaries. Euler XYZ (Three's
default order) gimbal-locks and surprises; quaternions compose and
interpolate cleanly everywhere rotation is computed.

## Composition semantics

- `q.multiply(p)` / `q.multiplyQuaternions(a, b)` computes `q * p`:
  applied to a vector, `p` rotates first, then `q`. `premultiply`
  reverses the obvious reading; choose by reasoning in world vs local
  terms, then test with a known vector.
- Local rotation updates compose on the right
  (`obj.quaternion.multiply(qDelta)` rotates in local space);
  world-space adjustments premultiply. Most "it rotates the wrong way"
  bugs are this choice made accidentally.
- `setFromEuler`, `setFromAxisAngle`, `setFromRotationMatrix`,
  `setFromUnitVectors` (shortest arc between directions) cover the
  construction cases; `angleTo` measures between orientations.

## Interpolation and aiming

- `Quaternion.slerpFlat` / instance `slerp(qb, t)` gives shortest-path
  interpolation; `slerpFlat` into preallocated arrays is the hot-loop
  form. For squad/multi-keyframe paths, libraries or manual squad
  interpolation build on slerp.
- `Object3D.lookAt` orients -Z (for cameras) / +Z (for objects,
  `isCamera`/`isLight` flip) toward the target in world space,
  respecting parent rotation. Custom aiming with `setFromUnitVectors(up/forward)`
  plus a roll decision prevents lookAt roll surprises.
- Angular velocity integrates as `q += 0.5 * omega * q * dt` variants
  or incremental `multiply` by an axis-angle delta quaternion per
  step; normalize periodically to stop drift.

## Boundaries

Quaternions double-cover rotations (q and -q are the same orientation):
slerp handles the shortest path, but direct `equals`/distance checks
and UI readouts must account for the sign. When interfacing with
physics engines, match their handedness and update order explicitly.

## Check before merging

- Interpolations use slerp, not Euler lerps, unless angles are tiny and measured.
- Composition order (local vs world) is stated and tested with a probe vector.
- Animated quaternions are normalized/allocated scratch, not per-frame news.
- lookAt up-vector choices documented where roll matters (vehicles, cameras).
