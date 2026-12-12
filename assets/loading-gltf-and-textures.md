# Loading glTF models and textures

Load when: GLTFLoader, loading models, DRACO, KTX2, texture loading, asset pipelines, loading progress, shared geometries.

## Rule

glTF is the interchange currency: load through `GLTFLoader` with its
decoders (DRACO geometry compression, KTX2/Basis textures) configured,
share geometries/materials across instances, and treat load progress
and failure as first-class UX.

## Loader setup

```ts
const loader = new GLTFLoader();
loader.setDRACOLoader(new DRACOLoader().setDecoderPath('/draco/'));
loader.setKTX2Loader(new KTX2Loader().setTranscoderPath('/basis/'));
const gltf = await loader.loadAsync('/models/ship.glb');
scene.add(gltf.scene);
```

- **DRACO** compresses geometry (positions/normals/uvs) dramatically;
  the decoder wasm must be served correctly (path is deployment
  config, not a detail to discover in production).
- **KTX2/Basis** transcodes GPU-ready compressed textures on the fly;
  texture memory savings are large on mobile-class GPUs. Match the
  transcoder path and worker availability to your hosting (CSP/worker
  policies included).
- GLTFLoader creates materials/geometries/textures per load: clone
  scenes via `SkeletonUtils.clone` for skinned characters, share
  static geometry/materials deliberately, and dispose the originals
  your clones do not use.

## Texture pipeline

- Authoring exports should target the budget: max sizes per role,
  sRGB for albedo, linear for data maps, mipmaps on for 3D surfaces,
  anisotropy for grazing floors (see
  `../performance/geometry-texture-memory.md`).
- Async loads report progress (`onProgress`XHR-style events or
  `LoadingManager`); UI shows real progress per asset group, and
  failures surface with retry, not a forever spinner.
- Cache policy for model/texture URLs follows the hosting rules in
  the ecma-vite-react pack's deployment guide (hashed names immutable).

## Boundaries

Runtime procedural generation (see `../geometry/procedural-geometry-generation.md`)
and loader assets follow the same attribute/bounds rules after load.
Post-load mutation (merging, decimation) is a pipeline step with
measured savings, not a default.

## Check before merging

- Decoder/transcoder paths verified in the deployed build, CSP included.
- Clone/share strategy for repeated models decided and measured.
- Load progress/failure UX wired; assets dispose with their scenes.
- Texture colour spaces/sizes match the budget per role.
