# Frustum culling, LOD and occlusion strategy

Load when: frustum culling, LOD, bounding sphere, occlusion culling, layers, level of detail, distant objects performance.

## Rule

Do not draw what the camera cannot see, and do not draw full detail
where the eye cannot resolve it. Frustum culling is automatic but
bounds-driven; LOD and spatial partitioning are your decisions; true
occlusion culling is a solver you add deliberately.

## Frustum culling mechanics

- Each renderable is tested against the camera frustum using its
  geometry `boundingSphere` transformed to world space.
  `frustumCulled = false` opts out entirely (correct for skyboxes,
  fullscreen effects, and batched draws whose bounds span the world).
- Bounds must be honest: after geometry edits or instanced placement,
  recompute (`computeBoundingSphere/Box`) or the culler hides visible
  objects and shows invisible ones. Stale bounds are a bug class.
- `layers` scope culling/raycast visibility per camera/object sets:
  cheap, explicit partitioning that pairs well with debug/editor views.

## LOD

- `THREE.LOD` swaps geometry sets by distance with hysteresis-free
  level selection (add hysteresis in your update logic if popping
  distracts). LOD chains should preserve silhouette-critical features
  longest; decimation that destroys recognition at mid-distance is
  worse than cost.
- Distance-based detail also applies beyond meshes: texture mip bias
  via anisotropy settings, particle counts, shadow casting off at
  range, and update-rate reduction for distant simulation ticks.

## Spatial partitioning

- Batching merges distant things into one cull unit
  (see `draw-calls-batching-instancing.md`): partition batches by
  region/room so culling removes meaningful work.
- Large worlds need sector/cell structures (the dotnet-architecture
  pack's cell architecture applies to scene partitioning directly):
  stream cells in/out, keep per-cell bounds, and never let one
  cell's load hitch the frame by loading synchronously.

## Occlusion

Three.js has no general occlusion culling solver (depth prepass tricks
and portal systems are custom work). The honest levers are frustum
culling, LOD, spatial partitioning, `depthWrite`/transparent ordering
discipline, and avoiding overdraw (large transparent layers are fill
cost, not draw calls). Claim occlusion wins only with measurements
from a solver you actually integrated.

## Check before merging

- Bounds recomputed after procedural/animated geometry changes.
- LOD chains tested at transition distances on target hardware.
- Batched/instanced groups keep meaningful cull granularity.
- Overdraw-heavy transparents inventoried and justified.
