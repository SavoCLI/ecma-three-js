# Text rendering in 3D scenes

Load when: text in 3D, TextGeometry, font loading, SDF text, troika, labels in 3D, signed distance fields fonts.

## Rule

Choose the text technique by whether text must render crisp at any
distance/size or merely look present: SDF/MSDF text for scalable
labels, canvas textures for static signage, geometry text only for
hero moments. Per-glyph mesh sprawl is a budget failure.

## Techniques

- **SDF/MSDF text (troika-three-text style)**: signed-distance glyph
  atlases rendered in a shader give resolution-independent crisp text
  with outline/shadow controls, batched into few draws. The default
  for in-world labels, HUD-in-3D, and data annotations. Font subsetting
  keeps atlases small; dynamic text still re-layouts cheaply compared
  with geometry text.
- **Canvas textures**: draw text to a 2D canvas, use as texture on
  planes. Simple and universal, resolution-bound: generate at the
  largest display size or accept blur, and regenerate on content or
  DPI changes.
- **Geometry text** (`TextGeometry` from typeface.json fonts): true
  extruded glyphs for logos/titles. Vertex counts explode at small
  sizes; reserve for hero moments, never data labels.
- **DOM overlays**: projected HTML labels (CSS2D-style) for crisp UI
  text tied to 3D anchors, paying layout/compositing costs and
  occlusion limitations. Right for editors/debug overlays, wrong for
  shipped game UI at scale.

## Layout and cost discipline

Text layout (wrapping, alignment, anchoring) is per-text-object work:
cache layouts, dirty only changed strings, and share atlases/materials
across label sets. Outlines/glows in SDF shaders are free-ish;
drop shadows via extra draws are not.

## Boundaries

Font licensing governs redistribution of generated atlases and font
files; subsetting does not remove license duties. Right-to-left and
complex-script shaping quality varies by library: validate with real
strings in your target locales, not Latin placeholders.

## Check before merging

- Technique chosen by distance/scale behaviour, with budget stated.
- Fonts subset/licensed; atlases shared across label sets.
- Dynamic text updates dirty layout only, not whole atlases per frame.
- RTL/complex scripts smoke-tested where locales require it.
