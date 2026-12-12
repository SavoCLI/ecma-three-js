# Colour, tone mapping, post-processing and render targets

Load when: color space, tone mapping, EffectComposer, bloom, render targets, HalfFloatType, outputColorSpace, post-processing performance.

## Rule

Colour is a pipeline decision: linear workflow (sRGB inputs decoded,
rendered linear, output encoded) with one tone-mapping operator
applied once at the end. Post-processing passes multiply render-target
bandwidth; each pass earns its bytes or it goes.

## Colour pipeline

- Renderer defaults in modern Three: `outputColorSpace = SRGBColorSpace`
  for the final canvas, textures flagged sRGB only when they hold
  colour data. Double-converting (sRGB flag plus manual gamma in custom
  shaders) washes or crushes scenes in ways artists blame on lights.
- Tone mapping (`ACESFilmicToneMapping` the usual filmic default,
  `NeutralToneMapping` for less hue shift) plus `toneMappingExposure`
  is a scene-wide look decision; per-material hacks fighting it
  produce patchwork images.
- Custom shaders (see `../shaders/custom-shaders-onbeforecompile.md`)
  must include the colours/tone-mapping chunks (`#include <colorspace_fragment>`
  etc.) or the same material renders differently built-in vs custom.

## EffectComposer and passes

- `EffectComposer` with render targets (HalfFloatType by default in
  current examples) chains passes: render, bloom, sharpen, output.
  Each fullscreen pass reads+writes full-screen buffers; cost scales
  with resolution × passes, roughly independent of scene triangle count.
- Order matters: tone mapping/color space conversion happen in the
  OutputPass at the end when composing; intermediate passes work in
  linear HDR. Hand-assembling the final conversion twice is the
  classic double-gamma bug.
- Selective bloom/layers and downsampled blur passes exist because
  full-res bloom at 4K is a bandwidth bonfire. Budget passes like
  geometry (see `../performance/geometry-texture-memory.md`).

## Render targets discipline

- Targets are GPU allocations (`setSize`, dispose on teardown/resize):
  composer buffers resize with the canvas, offscreen targets for
  mirrors/reflections/portal views are sized to their use.
- Depth textures and multisampled targets (WebGL2 MSAA render targets)
  are opt-in costs; aliasing solutions are chosen per pass needs, not
  by copying example code blindly.

## Boundaries

Post-processing cannot fix lighting or materials that are wrong in the
linear pass; it grades and accents a correct image. If the raw render
looks wrong without effects, fix the scene first.

## Check before merging

- Colour space/tone mapping set once, renderer-wide, documented.
- Custom shaders include output chunks; built-in/custom parity checked.
- Pass count and target resolutions budgeted on target hardware.
- Render targets disposed/resized with their owners.
