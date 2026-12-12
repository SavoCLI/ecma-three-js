# Cameras, controls and depth precision

Load when: cameras, PerspectiveCamera, OrthographicCamera, OrbitControls, near far planes, z-fighting, logarithmic depth, lookAt controls damping.

## Rule

Camera choice and near/far discipline decide half your visual bugs:
perspective FOV in degrees at construction, near/far ratios that do
not fight the depth buffer, and controls whose damping/inertia you
integrate with the render loop explicitly.

## Cameras

- **`PerspectiveCamera(fov, aspect, near, far)`**: fov is vertical,
  in degrees. Aspect from the drawing buffer size; `updateProjectionMatrix`
  after changing either. Wide FOVs distort edges; narrow FOVs flatten:
  pick by the shot (product viewer vs cockpit), not defaults.
- **`OrthographicCamera`**: parallel projection for UI-ish, isometric,
  and technical views; frustum size is world units across, zoom is a
  separate scalar. Resize handling recomputes left/right/top/bottom.
- **Near/far ratio**: depth precision collapses roughly with the
  ratio far/near. A 0.1-to-10000 range invites z-fighting on coincident
  surfaces; tighten per scene (near as large as the closest content
  allows) or enable `logarithmicDepthBuffer` accepting its cost and
  shader implications.

## Controls

- OrbitControls-style controls need `controls.update(delta)` per frame
  when damping is enabled; forgetting it reads as "controls are laggy"
  only sometimes, so wire it in the loop template.
- Target, min/max distance, polar/azimuth limits are UX contracts:
  clamp them so users cannot go under floors or lose the subject.
  Pointer-event ownership (controls vs your picking/gesture code) is
  decided in one place.
- First-person/pointer-lock controls own mouse sensitivity and
  movement integration; pair with delta time and clamp pitch to avoid
  flips at poles (quaternion aiming usually replaces Euler pitch/yaw
  bookkeeping, see `../math/quaternions-and-rotations.md`).

## Boundaries

Camera-relative gameplay (aiming, movement basis) belongs in your
systems code projecting the camera basis vectors, not in reading
camera matrices ad hoc per feature. Resize handling updates camera
aspect and renderer size together, in one place.

## Check before merging

- Aspect/projection updates on every resize path.
- Near/far ratio justified (or logarithmic depth deliberately chosen).
- Controls updated per frame with damping; limits set.
- Z-fighting tested at closest/farthest content extremes.
