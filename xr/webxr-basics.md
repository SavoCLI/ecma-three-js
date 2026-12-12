# WebXR in Three.js

Load when: WebXR, VR, AR, headset, controllers, hand tracking, XRButton, immersive-vr, spatial anchors.

## Rule

XR is a different frame contract: the browser composites poses, the
renderer must run in `xr` mode with compatible frame rates, and
comfort (latency, scale, locomotion) is a correctness property, not
polish. Feature-detect support and degrade to flat-screen gracefully.

## Bootstrapping

```ts
renderer.xr.enabled = true;
const button = VRButton.createButton(renderer);
document.body.appendChild(button);
// per frame:
renderer.setAnimationLoop((time, frame) => {
  // frame.getPose / controllers update from XR input sources
  renderer.render(scene, camera);
});
```

- `VRButton`/`ARButton` from addons handle session requests and
  support messaging; immersive sessions need user gestures and secure
  contexts (HTTPS/localhost) by platform rule.
- Reference spaces (`local-floor` where available, else `local`):
  origin and scale decisions are comfort decisions. Room-scale
  assumes tracked bounds; seated experiences must not.
- Controllers are raycast-driven objects (`getController(0/1)`) with
  events (`selectstart`, `squeeze`); hand tracking inputs arrive as
  joints with their own confidence/fallback behaviour.

## Performance and comfort

- XR frame rates are headset-locked (72-120Hz): missed frames become
  judder and sickness, so instancing/batching budgets from
  `../performance/` apply with less headroom than desktop.
- Foveated rendering / dynamic resolution where the runtime supports
  it, conservative post-processing (see `../rendering/color-postprocessing-rendertargets.md`),
  and no camera motion the user did not initiate (locomotion options:
  teleport, vignette comfort settings) are baseline requirements.
- Text/UI in XR is world-anchored and distance-aware; flat web UI
  assumptions fail. HUD-at-fixed-distance patterns beat CSS thinking.

## Boundaries

Simulator/emulator testing (WebXR emulators, device labs) catches API
workflow bugs, not comfort or tracking quality. Real-headset passes
per release are part of the definition of done for XR features.

## Check before merging

- XR feature detection and flat fallback tested.
- Reference space, locomotion, and comfort settings deliberate.
- Controller/hand input states handled incl. tracking loss.
- Frame budget profiled on lowest target headset class.
