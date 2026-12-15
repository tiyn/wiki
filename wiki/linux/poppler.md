# Poppler

[Poppler](https://poppler.freedesktop.org/) is a free and open-source library for rendering
[PDF](/wiki/pdf.md) files.
It also provides several [command-line](/wiki/linux/shell.md) tools for processing PDF files.

## Setup

Many [Linux](/wiki/linux.md) [package managers](/wiki/linux/package_manager.md) provide the Poppler
command-line tools in the `poppler-utils` package ([Debian](/wiki/linux/debian.md)) or the `poppler`
package ([Arch Linux](/wiki/linux/arch-linux.md)).

## Usage

This section addresses the usage of the Poppler command-line tools.

### Converting PDF Pages to Images

The `pdftoppm` tool can be used to convert the pages of a PDF file to raster images.
The following commands convert the pages of `original.pdf` to grayscale PNG images in the `scan_tmp`
directory.

```sh
mkdir -p scan_tmp
pdftoppm -r 300 -gray -png original.pdf scan_tmp/seite
```

`-r` specifies the resolution in DPI, `-gray` converts the pages to grayscale and `-png` specifies
the output image format.
Omit `-gray` to retain the colors of the rendered pages.
`scan_tmp/seite` is the output path prefix to which the page numbers and file extension are
appended.

To convert only a range of pages the `-f` and `-l` options can be used to specify the first and last
page to be converted.
For example, to exclude the first page of a PDF file when converting it to images run the following
command.

```sh
pdftoppm -f 2 -r 300 -gray -png original.pdf scan_tmp/seite
```

This can be useful when [cleaning up scanned PDF files](/wiki/pdf.md#cleaning-up-scanned-pdf-files).
