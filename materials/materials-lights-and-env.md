# Materials, lights and environment lighting

Load when: MeshStandardMaterial, lights, environment maps, PMREM, tone mapping, flat shading, material variants, instancing-compatible materials.

## Rule

Choose the cheapest material that produces the intended light response,
light the scene with an environment plus a few lights, and share
materials aggressively: every distinct material is a program switch and
a batching boundary on the GPU.

## Material selection

- **`MeshStandardMaterial`** (PBR metalness/roughness) is the default
  for lit surfaces; **`MeshPhysicalMaterial`** adds transmission,
  clearcoat, sheen, iridescence at real cost, reserved for the handful
  of surfaces that need them.
- **`MeshLambertMaterial`/`MeshPhongMaterial`** are legacy cheap options
  with different lighting models; reach for them only in deliberate
  retro/perf-constrained cases, knowing env/light behaviour differs.
- **Unlit** (`MeshBasicMaterial`) for markers, skyboxes, and
  emissive-only UI elements: zero lighting cost, correct choice there.
- `flatShading`, vertex colours (`vertexColors`), and onBeforeCompile
  extensions interact with program caching: distinct defines mean
  distinct programs. Keep material variants counted.

## Lighting architecture

- An **image-based environment** (PMREM-generated from an HDRI or a
  procedural RoomEnvironment) does most standard-material lighting;
  add 1-3 directional/point lights for shadows and accents. Dozens of
  dynamic lights recompile programs per light-count change and tax
  every fragment.
- Shadows are budget items: shadow map size, cascade counts (where
  used), and which casters participate matter more than toggles.
  Static casters/receivers should declare it (`castShadow` selectively).
- Tone mapping (`ACESFilmic`) and `outputColorSpace = SRGBColorSpace`
  are renderer-level decisions applied consistently; mixing material
  colour spaces ad hoc produces washed or neon scenes.

## Instancing/batch compatibility

Materials used by `InstancedMesh`/`BatchedMesh` must be shared across
instances to batch; per-instance colour via `setColorAt` works with
standard materials without new programs. Custom shader chunks must
handle `instanceMatrix` defines (see
`../shaders/custom-shaders-onbeforecompile.md`).

## Boundaries

Physical correctness modes (`useLegacyLights` removed in modern three)
are gone: light intensities are physical by default, so intensities
are tuned as candela/lux-scale values with exposure, not legacy
0..1 guesses.

## Check before merging

- Material count and program variants inventoried per scene.
- Environment lighting present; dynamic light count small.
- Shadow casters budgeted (size/count), static flags set.
- Tone mapping/colour space consistent renderer-wide.
