# Okular

[Okular](https://okular.kde.org/) is a free and open-source document viewer developed by KDE.
It supports various document formats including [PDF](/wiki/pdf.md) and EPUB and can be used to
annotate documents and fill out PDF forms.

## Setup

Many [Linux](/wiki/linux.md) [package managers](/wiki/linux/package_manager.md) package Okular in
the `okular` package.

## Usage

This section addresses the usage of Okular.

### Annotations and Stamps

Documents can be annotated by enabling the annotation toolbar via `Tools > Annotations` (`F6`).
Among other things this allows highlighting text, adding notes, drawing and placing stamps.

Custom stamps can be used to add an image of a handwritten signature to a PDF document.
For this a `.png` file with a transparent background can be used.
The background of a scanned signature can be removed using [GIMP](/wiki/gimp.md) or
[rembg](/wiki/rembg.md#remove-background).

To add a custom stamp navigate to `Settings > Configure Okular > Annotations` and click `Add`.
Set the type to `Stamp`, enter a name and specify the full path to the image file in the
`Stamp symbol` field.
Afterward select the stamp from the annotation toolbar on the upper right hand side and click and
drag on the document to place it at the desired position and size.
Save the annotated document as a PDF via `File > Save As`.

Further information can be found in the
[Okular documentation](https://docs.kde.org/stable_kf6/en/okular/okular/configannotations.html).
Custom stamps may not be displayed correctly in other PDF viewers.

A signature added this way is a graphical representation of a signature and not a certificate-based
[digital signature](/wiki/adobe_acrobat.md#adding-digital-signatures).
As stamps are saved as annotations they can easily be moved or removed afterward.
Before distributing the document it is therefore recommended to
[flatten the annotations using QPDF](/wiki/linux/qpdf.md#flattening-annotations) and verify that the
stamp is still visible in the resulting PDF.
