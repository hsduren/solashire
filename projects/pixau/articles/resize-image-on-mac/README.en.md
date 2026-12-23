# How to Resize an Image on Mac

Test two outputs separately. A PNG should meet the upload dimensions. A project should still let you reposition an object after the resize.

## Input and target

Use a 2400 × 1800 image and a layered copy of the same design. The target is 1200 × 900. For another source ratio, calculate the target height as original height × target width ÷ original width.

## Flat image

Open a duplicate in Preview. Choose Tools > Adjust Size, select pixels, enable Scale proportionally and Resample image, and enter 1200 for width. Check that the height becomes 900 before saving.

![Preview calculates the height from the original aspect ratio. Both checkboxes are selected.](images/01-preview.jpg)

## Editable project

1. Duplicate the .pix file. Check that the orbit, record and sky appear as separate layers.
2. Choose Image > Resize Image in Pixau. Enter 1200 and 900 and click Apply. Resize Canvas changes the bounds instead of scaling the contents.
3. Select the orbit and drag the orange planet down. Save the project, then export a PNG.

![The three rows at the left correspond to the orbit, record and sky, from top to bottom.](images/02-layers.jpg)

![The Resize Image dialog with both dimensions entered in pixels.](images/03-resize.jpg)

![Before the drag, the orbit nearly touches the top edge.](images/04-before.jpg)

![After the drag, the orbit sits lower while the record stays centered.](images/05-after.jpg)

## Verify the export on macOS

Run these commands in the folder containing the export. Replace result.png with your filename.

```sh
sips -g pixelWidth -g pixelHeight result.png
stat -f '%z' result.png
```

The example returned 1200 × 900 and 1,300,119 bytes. A quarter of the original pixel count does not guarantee a quarter of the file size. Reopen the project to check layer editability. The exported PNG cannot restore the original layers.

[中文](README.md) · [Pixau website](https://solashire.com/pixau/)
