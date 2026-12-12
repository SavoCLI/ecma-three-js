# Physics integration and fixed timestep

Load when: physics, Rapier cannon ammo, collision, fixed timestep, interpolation, tunneling, character controllers, physics performance.

## Rule

Physics runs on a fixed timestep decoupled from rendering, with
interpolated transforms for display. Variable-dt physics is
nondeterministic physics: the same input must not produce different
worlds at 30fps and 144fps.

## The step pattern

```ts
let accumulator = 0;
const STEP = 1 / 60;
function frame(delta: number) {
  accumulator += Math.min(delta, 0.25);
  while (accumulator >= STEP) {
    world.timestep = STEP;
    world.step();
    accumulator -= STEP;
  }
  // render interpolation between previous and current states
}
```

- Clamp accumulated time so a hitch does not spiral into dozens of
  catch-up steps (the spiral of death); dropped simulation time is
  slow-motion, preferable to a freeze.
- Interpolate rendered transforms between the last two physics states
  (position + quaternion slerp, see `../math/quaternions-and-rotations.md`)
  so 120Hz displays do not judder against 60Hz physics.
- Sleeping bodies and islands: enable engine sleeping, keep static
  colliders static, and never simulate decorative debris at full rate.

## Engine choices and shapes

- **Rapier** (WASM, deterministic-ish, strong character controllers)
  is the usual modern default for Three projects; **cannon-es** is
  the pure-JS legacy-compatible option. Measure determinism claims on
  your target (same input replay) before multiplayer promises.
- Colliders are simpler than visuals: boxes/capsules approximate
  characters, convex hulls for props, heightfields for terrain.
  Visual meshes stay decoupled via sync groups (copy physics
  transforms to objects each frame, allocation-free scratch).
- Character controllers (capsule sweeps, ground snapping, step
  climbing) are their own subsystem; custom AABB movement code that
  ignores tunneling at high velocities becomes a bug farm once speeds
  rise. CCD (continuous collision) is an engine setting with real
  cost, enabled per fast body, not globally by default.

## Boundaries

Physics determinism across machines/platforms is best-effort in most
JS engines (floating point, WASM JIT variance): networked lockstep
needs fixed-point or server authority with prediction/reconciliation,
a design the ecma-testing/ecma-vite-react packs only touch at the
edges.

## Check before merging

- Fixed-step accumulator with clamp and render interpolation.
- Physics/visual sync allocation-free; static bodies marked static.
- Fast bodies have CCD or swept tests; tunneling cases tested.
- Sleep/island settings reviewed for hero/dynamic objects.
