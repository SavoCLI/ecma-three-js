# ecma-three-js

A Savo skill pack for Three.js done properly. It is a set of small,
single-topic guides an LLM loads on demand through Savo, so only the
context a task actually needs enters the conversation: scene graph and
render loop, vectors and coordinate spaces, quaternions and rotations,
graphics trigonometry, `BufferGeometry` construction (including
procedural generation), materials/lights/environment lighting, custom
shaders and `onBeforeCompile`, draw-call batching with merged
geometry/`InstancedMesh`/`BatchedMesh`, instanced attributes and
indirect draws, GPU memory discipline, frustum culling and LOD,
transform animation and skinning, cameras/controls/depth precision,
glTF loading with DRACO/KTX2, raycasting and picking, and
colour/post-processing/render targets.

This pack runs at two moments that matter. At **initial design and
planning**, because geometry/material budgets, batching strategy,
shader approach, and the asset pipeline are architecture decisions
that are cheap early and painful once content depends on them. And
again at **review** (quality-control and final-review stages), where
draw calls, per-frame allocations, GPU memory, and shader choices are
audited against the guides with `renderer.info` evidence. Performance
reviewed only at ship time arrives as a rewrite.

## Install and use

```bash
savo install github:SavoCLI/ecma-three-js
savo install github:SavoCLI/ecma-three-js -g   # global
savo get-skills threejs
savo read ecma-three-js performance/draw-calls-batching-instancing.md
savo stage review                              # load at review time
```

In a task prompt, ask the LLM to use Savo (`savo introduce`), then let
it route by tag and load guides as topics come up. Pair it with the
`ecma-vite-react` pack for the application shell around the canvas.

## Categories

| Category | Guides |
| --- | --- |
| `fundamentals/` | Scene graph hierarchy, delta-time loop, matrix update costs |
| `math/` | Vectors/coordinate spaces, quaternions/rotation composition, sin/cos/tan/atan2 discipline |
| `geometry/` | BufferGeometry attributes/indexing/interleaving, procedural generation and winding |
| `materials/` | Standard/physical materials, environment lighting, shadow and program budgets |
| `shaders/` | ShaderMaterial vs RawShaderMaterial, onBeforeCompile chunk injection, cache keys |
| `performance/` | Draw-call batching and instancing, GPU instancing/indirect draws, GPU memory/disposal, culling/LOD/overdraw, sprites/billboards/impostors, Spector/GPU-timer profiling |
| `animation/` | Transform animation, AnimationMixer, skinning and morph target budgets |
| `cameras/` | Perspective/orthographic choices, controls integration, depth precision |
| `assets/` | glTF loading, DRACO geometry, KTX2 textures, progress and sharing, SDF text rendering |
| `interaction/` | Raycaster discipline, InstancedMesh picking, BVH acceleration |
| `rendering/` | Linear colour pipeline, tone mapping, composer passes and target budgets, WebGPU/TSL compute |
| `particles/` | GPU particles and Points systems, overdraw budgets |
| `physics/` | Fixed-timestep simulation, interpolation, Rapier-style integration |
| `shadows/` | Shadow mapping in depth: bias, texel density, cascades |
| `integration/` | React Three Fiber declarative scenes with imperative frame loops |
| `xr/` | WebXR sessions, controllers/hand tracking, comfort and frame budgets |
| `audio/` | Positional audio, listener/emitter tuning, voice budgets |

## Stance

Squeeze performance by removing work, in this order: fewer draw calls
(batch, instance, merge), fewer triangles (LOD, culling, honest
meshes), fewer bytes (compression, attribute budgets, disposal), then
cheaper shading (material/program discipline, shader trig on the GPU,
pass budgets in post). Math is written allocation-free with scratch
vectors/quaternions, orientations are quaternions with slerp, and any
performance claim is backed by `renderer.info` or a profiler capture
on target-class hardware. Indirect draws are pursued honestly: the
stock renderer path is `InstancedMesh`/`BatchedMesh` plus instanced
attributes and count control, with true multi-draw-indirect reserved
for custom pipelines where measurements justify leaving the high-level
API.

Part of the `SavoCLI` skill family. See the `savo-skills` contributor
guide (`Creating-A-Skill.md`) for how guides like these are written and
kept small.
