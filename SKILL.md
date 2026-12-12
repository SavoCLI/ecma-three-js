# Three.js

Three.js done properly, one small guide at a time. This file is the
router: keep it lean, load the detail only when a topic is in play.
Pair with the ecma-vite-react pack for the app shell around the canvas.

## When this skill runs

At **initial design/planning**, before scenes harden: geometry and
material budgets, batching strategy, shader approach, and asset
pipeline are architecture decisions that are cheap early and painful
once content depends on them.

And at **review** (`savo stage review` or `savo stage quality-control`),
even if it was not loaded earlier: re-read the guides for the areas that
changed and audit draw calls, allocations per frame, GPU memory, and
shader choices against them. Performance reviewed only at ship time
arrives as a rewrite. Run it at both.

## Stage discipline

- **Research**: route from the task signals below. Name budgets up
  front: draw calls, triangles, texture memory, frame allocation.
- **Confirm**: state the rendering strategy in the plan: batching/
  instancing approach, shader customisation points, asset formats.
- **Execute**: allocate scratch math objects once, share geometries
  and materials, and load/trim assets through the pipeline guides.
- **Quality control / review**: profile with renderer.info and browser
  GPU tools; verify disposal, culling bounds, and post-processing cost.

## Routing table

| When the task mentions | Load |
| --- | --- |
| scene graph, Object3D hierarchy, render loop, delta time, matrix updates | `fundamentals/scene-graph-and-render-loop.md` |
| Vector3, coordinate spaces, world/local/view transforms, allocation-free math | `math/vectors-and-coordinate-spaces.md` |
| quaternions, Euler angles, slerp, rotation order, lookAt orientation | `math/quaternions-and-rotations.md` |
| sin/cos/tan, atan2, radians, periodic motion, trig costs, lookup tables | `math/trigonometry-for-graphics.md` |
| BufferGeometry, attributes, index, interleaved buffers, vertex normals | `geometry/buffer-geometry-essentials.md` |
| procedural geometry, generating meshes, parametric surfaces, winding, grids/terrains | `geometry/procedural-geometry-generation.md` |
| MeshStandardMaterial, lights, environment maps, PMREM, tone mapping, flat shading | `materials/materials-lights-and-env.md` |
| ShaderMaterial, RawShaderMaterial, onBeforeCompile, GLSL chunks, uniforms, customProgramCacheKey | `shaders/custom-shaders-onbeforecompile.md` |
| draw calls, batching, merging geometry, InstancedMesh, BatchedMesh, renderer.info | `performance/draw-calls-batching-instancing.md` |
| InstancedBufferGeometry, instanced attributes, indirect draws, GPU particles, multi-draw | `performance/gpu-instancing-indirect-draws.md` |
| GPU memory, dispose, KTX2, mipmaps, anisotropy, render target leaks | `performance/geometry-texture-memory.md` |
| frustum culling, bounding spheres, LOD, occlusion, layers, overdraw | `performance/culling-lod-and-levels.md` |
| animation, AnimationMixer, skinned meshes, bones, morph targets | `animation/transform-animation-and-skinning.md` |
| cameras, OrbitControls, near/far planes, z-fighting, logarithmic depth | `cameras/camera-controls-and-depth.md` |
| GLTFLoader, DRACO, KTX2 textures, model loading, asset progress | `assets/loading-gltf-and-textures.md` |
| raycasting, picking, Raycaster, instanceId, BVH acceleration | `interaction/raycasting-and-picking.md` |
| color space, tone mapping, EffectComposer, bloom, render targets, HalfFloat | `rendering/color-postprocessing-rendertargets.md` |
| WebGPU, WebGPURenderer, TSL node materials, compute shaders | `rendering/webgpu-and-tsl.md` |
| particles, Points, GPU particle systems, point sprites, overdraw | `particles/gpu-particles-and-points.md` |
| physics, Rapier/cannon, fixed timestep, interpolation, tunneling, character controllers | `physics/collision-and-fixed-timestep.md` |
| shadows, PCF soft shadows, shadow acne/bias, cascade shadow maps, shadow cameras | `shadows/shadow-mapping-deep-dive.md` |
| React Three Fiber, R3F, drei, declarative Three in React, useFrame | `integration/react-three-fiber.md` |
| WebXR, VR/AR, controllers, hand tracking, immersive sessions | `xr/webxr-basics.md` |
| sprites, billboards, impostors, camera-facing quads | `performance/sprites-billboards-impostors.md` |
| text in 3D, SDF/MSDF fonts, Troika, TextGeometry, 3D labels | `assets/text-rendering-in-3d.md` |
| spatial audio, PositionalAudio, AudioListener, Web Audio 3D | `audio/spatial-audio.md` |
| Spector.js, renderer.info deep dive, GPU timer queries, profiling draws | `performance/profiling-with-spector-and-timers.md` |
