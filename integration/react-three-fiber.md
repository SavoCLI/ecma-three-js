# React Three Fiber (R3F) integration

Load when: React Three Fiber, R3F, drei, declarative Three in React, useFrame, R3F performance, canvas React Three.

## Rule

R3F is a React reconciler over Three's imperative scene graph: declare
scenes as JSX, mutate hot per-frame state imperatively inside
`useFrame` via refs, and keep React state for configuration and UI
state. Fighting the reconciler with per-frame setState is the central
R3F performance bug.

## Shapes

```tsx
function Spinner() {
  const ref = useRef<Mesh>(null!);
  useFrame((state, delta) => {
    ref.current.rotation.y += delta;
  });
  return (
    <mesh ref={ref}>
      <boxGeometry args={[1, 1, 1]} />
      <meshStandardMaterial color="hotpink" />
    </mesh>
  );
}
```

- **Imperative in frames, declarative in structure**: transforms in
  `useFrame` mutate refs directly; props/config changes reconcile
  declaratively. Anything updated per frame through React state
  re-renders the tree at frame rate.
- **Events**: R3F pointer events (`onClick` on meshes) raycast for you
  with pointer capture semantics; heavy picking still follows
  `../interaction/raycasting-and-picking.md` discipline.
- **drei** helpers (controls, loaders, environment presets, stats)
  accelerate common needs; each helper still obeys the underlying
  Three budgets in this pack.

## Performance specifics

- Canvas configuration (dpr clamping, `frameloop`, `gl` antialias/
  powerPreference, performance breakpoints) is the R3F equivalent of
  renderer tuning in `../performance/` guides. `frameloop="demand"`
  suits mostly-static scenes with explicit invalidations.
- Refs to geometries/materials for sharing across components; cloned
  JSX primitives per mount point allocate GPU resources per instance
  unless shared deliberately (see `../performance/geometry-texture-memory.md`).
- Zustand is the common companion store for scene-adjacent transient
  state accessed inside `useFrame` without subscriptions triggering
  renders.

## Boundaries

R3F does not repeal Three.js costs: draw calls, materials, and GPU
memory rules in this pack apply unchanged underneath the JSX.
Server-side rendering of R3F scenes is a framework concern (none in
plain Vite SPA scope).

## Check before merging

- Per-frame work mutates refs in useFrame; no setState in frame loops.
- Canvas/dpr/frameloop settings deliberate per device class.
- Shared geometries/materials instanced explicitly, not cloned per JSX node.
- drei helpers audited for the imperative costs they wrap.
