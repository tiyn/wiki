# QPDF


[QPDF](https://github.com/qpdf/qpdf) is a free and open-source [command-line](/wiki/linux/shell.md)
tool and library for processing [PDF](/wiki/pdf.md) files.
It can be used to split, merge, encrypt and otherwise modify PDF files.

## Setup

Many [Linux](/wiki/linux.md) [package managers](/wiki/linux/package_manager.md) package QPDF in the
`qpdf` package.

## Usage

This section addresses the usage of QPDF.

### Flattening Annotations

Annotations such as stamps added using [Okular](/wiki/okular.md#annotations-and-stamps) can easily
be removed or moved as they are stored separately from the page contents.
Flattening integrates the visual appearance of these annotations into the page contents without
having to convert the pages to raster images.

The following command flattens annotations that are not marked as hidden or invisible.
`<input-file>` and `<output-file>` are the paths to the input and output PDF files.

```sh
qpdf --flatten-annotations=all <input-file> <output-file>
```

Flattening requires the annotations to have a usable appearance in the PDF file.
It can also affect the interactivity of PDF forms.
It is therefore recommended to keep the original file and check the output PDF to ensure that all
intended annotations and form values are visible.
If a stamp is missing, printing the original document to a PDF file with annotations enabled may be
an alternative, provided the stamp is visible in the print preview.

Flattening prevents annotations from being removed as such but does not prevent modification of the
page contents.
To make subsequent modifications detectable, a certificate-based digital signature can be added
after flattening.

Further information can be found in the
[QPDF documentation](https://qpdf.readthedocs.io/en/stable/cli.html#option-flatten-annotations).

### Combining Pages from Multiple PDF Files

Pages from different PDF files can be selected and combined into a new PDF file without rasterizing
the pages.
To combine all pages of `file1.pdf` and `file2.pdf` in that order run the following command.

```sh
qpdf --empty --pages file1.pdf 1-z file2.pdf 1-z -- target.pdf
```

`1-z` specifies the range from the first to the last page of the respective PDF file.
Individual pages or other page ranges can also be selected.
The following example combines the first page of `original.pdf` with all pages of `pages.pdf` and
saves the result to `finished.pdf`.

```sh
qpdf --empty --pages original.pdf 1 pages.pdf 1-z -- finished.pdf
```

This can be useful for retaining the original cover when
[cleaning up scanned PDF files](/wiki/pdf.md#cleaning-up-scanned-pdf-files).
As `--empty` starts with an empty document, document-level information such as bookmarks from the
input files is not retained.

Further information can be found in the
[QPDF documentation](https://qpdf.readthedocs.io/en/stable/cli.html#page-selection).
