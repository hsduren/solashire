# Paint on Mac: Preview markup and a layered drawing in Pixau

This reproducible example uses a 1440 × 900 sailboat image. Preview is useful for pointing to an area; Pixau, the Mac image editor I develop, supports drawing on a separate layer.

## A. Add a quick arrow

1. Duplicate the original image and open the copy in Preview.
2. Reveal Markup and select the arrow in Shapes.
3. Drag the arrow toward the white sail and review before saving.

![Arrow in Preview](images/01-preview-arrow.jpg)

Preview's ordinary image annotations cannot be independently edited after the image is saved. Preserve the source copy.

## B. Draw on an editable layer

1. Open the source in Pixau, click the plus button in Layers, and select the new layer.
2. Sample the sun's yellow with the eyedropper, then select Brush.
3. In this example size 18 is used. Draw three strokes of increasing width and erase any stray dot on that new layer.

![New layer and sampled yellow brush](images/02-new-layer.jpg)

![Strokes and an extra dot on the new layer](images/03-yellow-stripes.jpg)

## Verify the result

Toggle the new layer's eye icon:

![Hidden: the white sail returns](images/04-layer-hidden.jpg)

![Visible: yellow stripes return](images/05-layer-visible.jpg)

Keep the editable .pix project separately from flattened PNG/JPEG exports. This verifies brush strokes and layer visibility, not every feature of Microsoft Paint.

[中文](README.md) · [Pixau website](https://solashire.com/pixau/)
