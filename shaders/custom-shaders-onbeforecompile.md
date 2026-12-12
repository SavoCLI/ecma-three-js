# Custom shaders and onBeforeCompile

Load when: ShaderMaterial, RawShaderMaterial, onBeforeCompile, GLSL chunks, uniforms, vertex displacement, customProgramCacheKey, three shader injection.

## Rule

Extend built-in materials with `onBeforeCompile` for surface tweaks
(keep lighting, shadows, fog, instancing), and write `ShaderMaterial`
only when the whole shading model is yours. `RawShaderMaterial` is for
the rare full-custom pipeline where you own every built-in declaration.

## ShaderMaterial essentials

```glsl
// vertex (built-ins auto-declared for ShaderMaterial)
uniform float uTime;
varying vec2 vUv;
void main() {
  vUv = uv;
  vec3 transformed = position;
  transformed.y += sin(uTime + position.x) * 0.1;
  gl_Position = projectionMatrix * modelViewMatrix * vec4(transformed, 1.0);
}
```

- `ShaderMaterial` prepends declarations for `position`, `normal`,
  `uv`, and matrices (`modelMatrix`, `viewMatrix`, `projectionMatrix`,
  `modelViewMatrix`, `normalMatrix`, `cameraPosition`). Redefining them
  is a compile error; forgetting they exist is the usual beginner bug.
- Uniforms are objects `{ value }` shared by reference: mutating
  `uniforms.uTime.value` per frame is the intended update path.
  Per-material uniform instances are not shared between materials
  constructed separately.
- Include chunks (`#include <common>`, `<begin_vertex>`,
  `<project_vertex>`) in `onBeforeCompile` injections let custom code
  compose with fog, shadows, instancing, and skinning defines instead
  of reimplementing them.

## onBeforeCompile discipline

- Inject at named chunks with string replacement; assert the anchor
  strings exist (log/throw in dev), because Three upgrades rename
  chunks and silent no-op replacements ship as "feature does nothing".
- Set `customProgramCacheKey` whenever the injected code varies per
  material instance by more than uniforms; otherwise Three reuses the
  wrong program for different injections.
- Keep the material's `defines`/vertex/fragment extensions consistent
  for instancing: injected code that ignores `instanceMatrix` breaks
  under `InstancedMesh` with wrong transforms under the
  `USE_INSTANCING` define.

## Boundaries

Custom shaders bypass parts of the lighting/shadow/culling contract;
if the effect must receive shadows or fog, onBeforeCompile on a lit
material is the safer vehicle. GLSL precision and WebGL2 (GLSL ES
3.0 through Three's transpilation) differences surface as compile
errors only on real GPUs: test shader changes on target hardware.

## Check before merging

- Injection anchors asserted; cache key set when code varies.
- Uniform updates per frame through `.value`, no per-frame material clones.
- Instancing/fog/shadow defines considered in injected code.
- Shaders compile-checked in CI on representative GPU/driver paths.
