# ImageMagick

[ImageMagick](https://imagemagick.org/) is a free and open-source, cross-platform software suite for
displaying, creating and editing (raster) images.

## Usage

The following section addresses different uses ImageMagick.
For most of ImageMagicks features the [command-line interface](/wiki/linux/system_console.md) can be used.

### Rotate an Image

To rotate an image and save the edited copy of the image run the following command.
`origin.png` is the image to be rotated and `target.png` is the rotated image.
`90` is the degrees the image `origin.png` will be turned by.
Change these values as needed.

```sh
convert origin.png -rotate 90 target.png
```

### Binarization

Binarization converts an image to pure black and white.
This can be useful for improving the readability of scanned documents and removing gray backgrounds.
The following examples use `convert` (ImageMagick 6).
With ImageMagick 7 use `magick` instead of `convert`.

#### Global Thresholding

To apply a fixed threshold to the entire image run the following command.
`origin.png` is the input image while `target.png` is the resulting black and white image.

```sh
convert origin.png -colorspace Gray -threshold 45% -type bilevel -depth 1 target.png
```

Pixels below or equal to the threshold become black and those above it become white.
A lower threshold can help remove gray backgrounds but may also remove faint parts of the text.
A higher threshold can retain more text but may turn dark areas of the background black.

#### Adaptive Thresholding

For images with uneven lighting or shadows the threshold can be calculated locally using surrounding
pixels.

```sh
convert origin.png -colorspace Gray -lat 75x75-8% -type bilevel -depth 1 target.png
```

`75x75` is the size of the local neighborhood in pixels and `-8%` is an offset relative to the
available intensity range.
A more negative offset can suppress background artifacts but may also remove faint details.
A less negative offset can retain more details but may also retain more artifacts.
Both values should be adjusted according to the source image and its resolution.

To binarize all PNG files in the directory `scan_tmp` and save the resulting images to a separate
directory called `scan_bw` run the following commands.

```sh
mkdir -p scan_bw
for f in scan_tmp/seite-*.png; do
    convert "$f" -colorspace Gray -lat 75x75-8% -type bilevel -depth 1 \
        "scan_bw/$(basename "$f")"
done
```

This technique can be used when
[cleaning up scanned PDF files](/wiki/pdf.md#cleaning-up-scanned-pdf-files).
