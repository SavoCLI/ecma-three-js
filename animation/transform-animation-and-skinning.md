# Transform animation and skinning

Load when: animation, skinned mesh, bones, morph targets, AnimationMixer, per-frame transform updates, skeletal animation performance.

## Rule

Animate transforms hierarchically and let the GPU skin vertices:
CPU work per frame is bone/object matrix composition, not per-vertex
math. Morph targets and skinned meshes are GPU features with memory
price tags that belong in the budget conversation.

## Transform animation

- Object3D hierarchies animate by setting local position/quaternion/
  scale; the renderer composes world matrices. Write animation code
  with scratch vectors/quaternions (see `../math/vectors-and-coordinate-spaces.md`)
  and delta-time integration (see `../fundamentals/scene-graph-and-render-loop.md`).
- `AnimationMixer` drives `AnimationClip`s (tracks for position/
  quaternion/scale, morph weights, custom properties) with actions
  for blending layers. Clip authoring (Blender/glTF exports) governs
  track quality more than runtime code does; validate clips at load.
- Shared skeletons across many characters multiply skinning cost:
  one `Skeleton` per skinned mesh clone pattern, bone texture updates
  per frame are bandwidth. Crowds want instanced skinned approaches
  or baked vertex animation textures, chosen by count, not default.

## Skinned meshes

- `SkinnedMesh` binds geometry to a `Skeleton` of bones; the shader
  blends up to four bone influences per vertex (attributes carry
  skin indices/weights). More influences cost vertex shader work and
  attribute bandwidth; author exports accordingly.
- `bindMode` (`attached` vs `detached`) decides whether the mesh
  follows the bone root transform in world space; wrong mode is the
  classic "character slides while limbs animate correctly" bug.
- Morph targets (`morphTargetInfluences`, absolute/relative modes)
  blend whole shapes in shader; each target is a full attribute set.
  Many-target faces are memory you budget (see
  `../performance/geometry-texture-memory.md`).

## Boundaries

Per-frame CPU matrix work for thousands of bones/objects is where
scene-graph discipline (freeze statics, partition dynamics) pays.
GPU compute skinning/CFD-class approaches are custom-renderer
territory; stay with built-in paths until counts prove otherwise.

## Check before merging

- Animation code is allocation-free per frame (scratch objects).
- Skinning influence counts and morph target budgets measured.
- bindMode and skeleton sharing verified visually at extremes.
- Crowd counts have an explicit skinning strategy, not hope.
