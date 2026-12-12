# Scene graph and render loop

Load when: scene graph, Object3D hierarchy, render loop, requestAnimationFrame, Clock delta, updateMatrixWorld, render order.

## Rule

Three.js is a scene graph of `Object3D` nodes rendered each frame by
`WebGLRenderer.render(scene, camera)`. Keep hierarchy shallow and
intentional, drive time from a delta clock, and remember the renderer
walks the graph, updates matrices, sorts transparent objects, and
issues draw calls in an order you influence more than you might think.

## The loop

```ts
const clock = new Clock();
renderer.setAnimationLoop((time) => {
  const delta = clock.getDelta();
  const elapsed = clock.elapsedTime;
  update(delta, elapsed);
  renderer.render(scene, camera);
});
```

- `setAnimationLoop` is the preferred driver (handles XR refresh rates
  and visibility correctly versus hand-rolled `requestAnimationFrame`).
- Animation should be a function of elapsed/delta time, never frame
  count: frame-rate dependent motion runs at different speeds on
  60Hz vs 144Hz displays.
- Cap delta for physics/simulation stability (clamp accumulator steps),
  but pass real elapsed time to visual animation.

## Hierarchy costs

- Every node's `matrixWorld` is composed from its local transform
  each render (`updateMatrixWorld` during render). Deep hierarchies
  multiply matrix math and frustum tests; flatten static subtrees or
  freeze them (`matrixAutoUpdate = false` after settling).
- Parent transforms move children implicitly: use parenting for
  genuine attachment (weapon to hand), not as a general organization
  scheme for unrelated objects.
- Render order defaults (opaque front-to-back, transparent sorted
  back-to-front by distance) can be overridden with `renderOrder`,
  material `depthWrite`, and explicit ordering only where the visual
  result demands it.

## Boundaries

The scene graph is a render structure, not your domain model: keep
gameplay/business state in your own systems and project into
Object3D transforms each frame, instead of scattering logic across
node callbacks (`onBeforeRender` abuse is a maintenance smell).

## Check before merging

- Loop uses delta time; no per-frame allocations in update paths.
- Static subtrees have `matrixAutoUpdate` off where safe.
- Object counts and hierarchy depth are profiled, not assumed.
- Render order overrides justified by transparency/stacking needs.
