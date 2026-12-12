# Raycasting and picking

Load when: raycasting, picking, Raycaster, mouse intersect, InstancedMesh picking instanceId, BVH acceleration, pointer events 3D.

## Rule

Picking is ray intersection against bounds first, triangles second.
Restrict raycast targets to pickable sets, reuse raycaster/camera
state, and accelerator structures (BVH libraries) when triangle counts
make brute-force intersection the frame budget.

## Mechanics

```ts
const raycaster = new Raycaster();
const pointer = new Vector2();
onPointerMove((event) => {
  pointer.set((event.clientX / innerWidth) * 2 - 1, -(event.clientY / innerHeight) * 2 + 1);
  raycaster.setFromCamera(pointer, camera);
  const hits = raycaster.intersectObjects(pickables, true);
});
```

- `setFromCamera` handles NDC conversion including aspect; NDC is
  [-1,1] with Y flipped (see `../math/vectors-and-coordinate-spaces.md`).
- `intersectObjects(objects, recursive)` walks hierarchies and tests
  bounds before triangles per mesh. Point format decisions: distance
  threshold for `Points`, line threshold for `Line` objects.
- **InstancedMesh** intersects per instance and reports `instanceId`:
  one raycast covers a forest, but every instance's triangles are
  tested inside its bounds; spatial partitioning still wins at scale.
- **BatchedMesh** intersects per geometry batch where supported by the
  installed version; verify behaviour in your Three version instead
  of assuming.

## Performance shape

- Raycast on pointer events throttled to animation frames, against a
  curated pickables list, reusing the raycaster. Raycasting the whole
  scene per mousemove is a frame-rate tax with no user benefit.
- High-triangle meshes in interactive scenes justify BVH acceleration
  (three-mesh-bvh or equivalent): build bounds/volumes once at load,
  query per event. Brute force stays correct for low-poly pickables.
- Hover highlighting writes material/emissive state: shared materials
  mean highlight-all side effects; use per-object materials or
  instance colours for the highlighted set deliberately.

## Boundaries

Raycast hits are geometric facts, not authorization or gameplay
decisions: game rules re-validate the picked entity server-side where
authoritative. Touch pointers need the same NDC computation from
client coordinates, with canvas-relative rects, not window sizes.

## Check before merging

- Pickables list curated; raycaster reused; events frame-throttled.
- Canvas-relative NDC correct under resize/scroll/fullscreen.
- Instanced picks use instanceId in game logic, tested.
- Highlight materials scoped so shared materials are not mutated globally.
