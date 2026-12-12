# Spatial audio with Three.js

Load when: spatial audio, PositionalAudio, AudioListener, Web Audio 3D sound, distance attenuation, audio budgets.

## Rule

Three's positional audio maps scene objects onto the Web Audio
`PannerNode` graph: listener follows the camera, emitters attach to
moving objects with distance models chosen deliberately. Audio is a
perceptual budget: too many simultaneous positional sources destroy
clarity long before CPU does.

## Mechanics

- `AudioListener` (usually parented to the camera) defines position,
  forward/up vectors from the camera each frame in your update loop.
- `PositionalAudio` attaches a buffer source through a panner with
  `refDistance`, `maxDistance`, and rolloff model (`inverse` default
  physical-ish, `linear`, `exponential`). Tune distances in world
  units against scene scale; defaults tuned for room-scale scenes
  misbehave at world scale.
- Pool audio objects/buffers like other assets: decoded `AudioBuffer`s
  are shared, Web Audio nodes are connected/disconnected on
  start/stop, and long sounds loop or stop with scene teardown
  (see `../performance/geometry-texture-memory.md` disposal discipline
  applied to audio resources).

## Budgets and clarity

- Cap simultaneous audible voices per area; distance-attenuate or
  duck sources beyond audibility instead of summing 200 panners.
- Prefer non-positional audio for UI/global sounds (listener at
  origin, no panner) so interface cues stay intelligible.
- Autoplay policies require user gesture before `AudioContext.resume()`;
  initialize audio on first interaction, and handle suspended-context
  states in code, not hope.

## Boundaries

Head-related transfer accuracy varies by browser/device; gameplay
must not depend solely on pinpoint binaural localization. Captions/
visual indicators for critical audio cues are an accessibility
requirement (see the ecma-vite-react pack's accessibility guide).

## Check before merging

- Listener follows camera every frame; emitter distances tuned to scene scale.
- Voice counts capped by area/distance; UI audio non-positional.
- AudioContext resume on gesture handled; teardown disconnects nodes.
- Critical cues have visual/caption equivalents.
