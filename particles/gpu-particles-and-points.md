# GPU particles and Points systems

Load when: particles, Points, GPU particles, particle systems, point sprites, transform feedback, particle budgets, billboards.

## Rule

Particles are a budget problem disguised as an effect: count × lifetime
× overdraw decides cost. Simulate on the GPU when counts are high
(stateless shader motion or compute), keep CPU simulation for
interaction-heavy small systems, and cap everything with measured limits.

## Shapes

- **`THREE.Points` + custom shader**: positions computed in the vertex
  shader from per-particle attributes (seed, velocity, birth) and
  uniforms (time). Zero per-frame CPU, perfect for ambient fields
  (sparks, dust, rain) whose motion is a pure function of time.
- **GPGPU textures**: position/velocity float textures updated by
  fragment-shader passes (the classic GPUComputationRenderer pattern).
  Richer simulation (attraction, collisions with fields), at the cost
  of texture ping-pong complexity and precision limits.
- **WebGPU compute** (see `../rendering/webgpu-and-tsl.md`): storage
  buffers and compute passes replace texture hacks where supported,
  with WebGL fallbacks for the rest.
- **CPU pools**: small interactive systems (click bursts, debris) on
  pooled CPU particles with `InstancedMesh` quads or `Points`;
  allocation-free updates per `../animation/transform-animation-and-skinning.md`
  discipline.

## Rendering discipline

- Point size is in pixels: attenuation (`size / -mvPosition.z`) plus
  clamping for close particles; round soft sprites via fragment
  discard/alpha falloff, sorted blending assumptions avoided (additive
  fire styles forgive unsorted order; smoke does not).
- Overdraw is the silent killer: large soft particles covering the
  screen at full-screen overdraw cost more than draw calls. Cap size,
  fade by distance, and count screen coverage in profiling.
- Alpha-tested textures and depth interactions (`depthWrite` off for
  additive glows) prevent sorting artifacts being “fixed” by rendering
  cost elsewhere.

## Boundaries

Particles never collide with the world for free: collision fields are
texture/SDF lookups you design, with costs. Deterministic replays want
seeded stateless systems; stateful GPGPU state resists scrubbing.

## Check before merging

- Particle count, size, and overdraw budgeted and profiled on target GPU.
- Simulation home (shader function-of-time, GPGPU, CPU pool) chosen by interaction needs.
- Additive vs alpha blending and sorting behaviour verified visually.
- Lifetime/seed behaviour deterministic where gameplay depends on it.
