# Shadow mapping in depth

Load when: shadows, PCFSoftShadowMap, shadow acne, bias, cascade shadow maps, shadow camera bounds, contact shadows.

## Rule

Shadow maps are a resolution budget spent where the camera looks:
tight shadow-camera bounds, tuned bias, and fewer casters beat bigger
maps and more samples in almost every scene.

## The mechanics

- **Map size vs coverage**: a 2048 map over a 100m ortho box gives
  ~5cm texels; the same map over 10m gives 5mm detail. Fit the shadow
  camera to the action (following the camera/character with a snapped
  texel grid to avoid shimmer), not to the world.
- **Bias discipline**: `shadow.bias` (depth bias in texels-ish units)
  fights acne; `normalBias` offsets along normals and is usually the
  better first knob for curved surfaces. Too much of either detaches
  shadows (peter-panning) and light leaks appear at contact points.
  Tune per light with test scenes (grazing angles, thin geometry).
- **Filtering**: `PCFShadowMap` vs `PCFSoftShadowMap` vs `VSM` trades
  softness for cost/artifacts (VSM light bleeding, all-object casting
  requirements). Soft at large radii needs resolution, not hope.

## Cascades and scale

- Cascading shadow maps (custom split cameras, common in open worlds)
  allocate resolution by distance bands; Three has no built-in CSM —
  it is custom camera/light management with per-cascade bounds
  transitions. Adopt when one map cannot cover the view, not before.
- Only casters that matter cast: small props often receive-only.
  `castShadow` inventory is a performance review item like draw calls
  (see `../performance/culling-lod-and-levels.md`).
- Static scenes can bake shadow behaviour via lightmap-style static
  lighting/Baked AO approaches in pipelines that support them; dynamic
  shadow maps are for moving casters/lights.

## Boundaries

Shadow artifacts at grazing angles and thin geometry are physics of
the technique, not driver bugs. Contact hardening tricks (extra
darkening decals, AO textures) are cheaper than global shadow quality
escalation for grounded-object look.

## Check before merging

- Shadow camera bounds fitted to gameplay area, texel size computed.
- Bias/normalBias tuned with grazing-angle test scenes.
- Caster inventory reviewed: only meaningful casters enabled.
- Map size/filtering chosen from profile data on target hardware.
