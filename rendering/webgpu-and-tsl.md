# WebGPU rendering and TSL node materials

Load when: WebGPU, WebGPURenderer, TSL, node materials, compute shadersThree, WebGPU vs WebGL.

## Rule

Three's WebGPU backend (with TSL node materials and compute) is a
parallel universe to the classic WebGL renderer, not a drop-in flag.
Adopt it per project with a fallback plan: feature-detect support,
keep materials portable where it matters, and measure on real hardware
before promising gains.

## What changes

- **Renderer**: `WebGPURenderer` with async initialization
  (`await renderer.init()`), same scene graph API surface aimed at
  parity, different backend capabilities (compute shaders, storage
  buffers, newer pipeline features) and different performance
  pathologies.
- **TSL (Three Shader Language)**: node-based shader construction
  (`MeshStandardNodeMaterial`, custom nodes via imports from
  `three/tsl`). TSL graphs replace hand-written GLSL `onBeforeCompile`
  string surgery with composable nodes, and unlock compute stages
  that WebGL cannot reach.
- **Compute**: WGSL compute passes (particle updates, culling,
  transforms) run as first-class pipeline stages. Buffer storage
  bindings replace many per-instance attribute updates.

## Adoption discipline

- **Feature detection first**: `navigator.gpu` availability, adapter
  limits, and backend init failure fall back to WebGLRenderer with a
  stated degradation (compute features off, materials approximated).
  Silent black canvas on unsupported browsers is the failure mode to
  engineer away.
- **Material portability**: shared scenes should express critical
  looks in standard materials or TSL nodes with WebGL-compatible
  fallbacks; GLSL `onBeforeCompile` injections do not port to TSL
  automatically. Keep custom-shader surface minimal and tiered.
- **Performance claims measured**: WebGPU wins often come from compute
  and reduced driver overhead, both workload-dependent. Benchmark on
  target devices (integrated GPUs included) before committing.

## Boundaries

Browser support cohorts (Safari/Firefox maturity) and extension
ecosystems (loaders, post-processing addons) differ by backend at any
given release. Pin the Three version, read its WebGPU migration notes
for your version, and keep the WebGL path tested in CI where both
must ship.

## Check before merging

- Renderer selection is capability-driven with a tested fallback.
- Custom shader work declares its backend(s) and fallbacks.
- Compute workloads measured against WebGL instancing baselines.
- Supported-browser matrix stated and tested in e2e runs.
