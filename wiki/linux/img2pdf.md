# img2pdf

[img2pdf](https://gitlab.mister-muffin.de/josch/img2pdf) is a free and open-source
[command-line](/wiki/linux/shell.md) tool for converting raster images to [PDF](/wiki/pdf.md) files
without lossy re-encoding.

## Setup

img2pdf can be installed from the `img2pdf` package on Debian-based [Linux](/wiki/linux.md)
distributions or using [pip](/wiki/programming_language/python/pip.md).

## Usage

This section addresses the usage of img2pdf.

### Converting Images to a PDF File

To combine the images `image1.png` and `image2.png` into a single PDF file run the following
command.

```sh
img2pdf image1.png image2.png -o target.pdf
```

The images are included in the PDF file in the order in which they are passed to img2pdf.

The following command converts all PNG files matching `page-*.png` in the `scan_bw` directory into
a PDF file named `pages.pdf`.
The `--imgsize` option specifies a resolution of 300 DPI to determine the physical size of each page
based on the pixel dimensions of the respective image.

```sh
img2pdf --imgsize 300dpi scan_bw/page-*.png -o pages.pdf
```

The file names should be numbered with leading zeros to ensure the correct page order when
using a shell wildcard.
This can be useful when
[cleaning up scanned PDF files](/wiki/pdf.md#cleaning-up-scanned-pdf-files).
