# PDF

PDF (Portable Document Format) is a file format for documents that is designed to preserve
their layout across different systems.
PDF files can contain text, images, vector graphics, interactive forms and annotations.

## Viewers

The following is a list of programs that can be used to view PDF files.

- [Okular](/wiki/okular.md) is a free and open-source document viewer that supports
  annotations, stamps and PDF forms.
- [Zathura](/wiki/linux/zathura.md) is a lightweight document viewer with
  [VIM](/wiki/linux/vim.md)-like keybindings.
- [Adobe Acrobat](/wiki/adobe_acrobat.md) is a proprietary PDF reader that also supports
  certificate-based digital signatures.
- [Episteme Reader](/wiki/android/episteme_reader.md) is a free and open-source
  [e-book](/wiki/e-book.md) reader for [Android](/wiki/android.md) that supports PDF files.
- [Firefox](/wiki/firefox.md) also features a built-in PDF viewer.

## Editing

PDF files can be annotated or edited using various software.

- [Okular](/wiki/okular.md) can be used to annotate PDF files and fill out forms.
- [LibreOffice Draw](/wiki/libreoffice.md) can be used to edit the contents of PDF files.
- [QPDF](/wiki/linux/qpdf.md) is a command-line tool that can be used to split, merge and
  otherwise process PDF files.
- [pdftk](/wiki/linux/pdftk.md) is another command-line tool for processing PDF files.
- [Ghostscript](/wiki/linux/ghostscript.md#compressing-a-pdf-file) can be used to compress PDF files.

### Signing Documents

A handwritten signature can be added to a PDF file as an image using
[the stamp function of Okular](/wiki/okular.md#annotations-and-stamps).
Before distributing the document it is recommended to
[flatten the annotations using QPDF](/wiki/linux/qpdf.md#flattening-annotations)
to prevent the signature from easily being removed as an annotation.

If subsequent modifications are to be detectable, a certificate-based digital signature can be used
instead of or in addition to the graphical signature.
For this see the
[corresponding section of the Adobe Acrobat entry](/wiki/adobe_acrobat.md#adding-digital-signatures).

### Cleaning Up Scanned PDF Files

Scanned PDF files may have dark or uneven backgrounds caused by shadows, uneven lighting or the
quality of the original scan.
For documents consisting mainly of text, readability can be improved by converting the scanned pages
to black and white using adaptive thresholding.

Start by [converting the PDF pages to images using Poppler](/wiki/linux/poppler.md#converting-pdf-pages-to-images).
Then [binarize the images using ImageMagick](/wiki/imagemagick.md#binarization) and
[convert the processed images back to a PDF file using img2pdf](/wiki/linux/img2pdf.md#converting-images-to-a-pdf-file).
Pages such as a cover can be excluded from this process and later
[combined with the processed pages using QPDF](/wiki/linux/qpdf.md#combining-pages-from-multiple-pdf-files).

#### Example: Cleaning Up a Scanned Book

The following example combines these steps for a scanned book on [Linux](/wiki/linux.md).
The first page of `original.pdf` is retained without rasterizing it again while the remaining pages
are converted to black and white at a resolution of 300 DPI.
The resulting PDF file is saved as `finished.pdf`.
The programs mentioned above need to be installed beforehand.

```sh
(
    set -e
    export LC_ALL=C

    input="original.pdf"
    output="finished.pdf"
    dpi=300
    threshold="75x75-8%"

    work=$(mktemp -d ./scan_bearbeitung.XXXXXX)
    mkdir -p "$work/gray" "$work/bw"

    # Use ImageMagick 7 or fall back to ImageMagick 6.
    if command -v magick >/dev/null 2>&1; then
        im=magick
    else
        im=convert
    fi

    # Convert all pages except the cover to grayscale images.
    pdftoppm -f 2 -r "$dpi" -gray -png "$input" "$work/gray/page"

    # Binarize the images using adaptive thresholding.
    for f in "$work"/gray/page-*.png; do
        "$im" "$f" -colorspace Gray -lat "$threshold" -type bilevel -depth 1 \
            "$work/bw/$(basename "$f")"
    done

    # Convert the processed images back to a PDF file.
    img2pdf --imgsize "${dpi}dpi" "$work"/bw/page-*.png -o "$work/pages.pdf"

    # Prepend the cover from the original PDF file.
    qpdf --empty --pages "$input" 1 "$work/pages.pdf" 1-z -- "$output"

    echo "Output: $output"
    echo "Working directory: $work"
)
```

The resolution and threshold may need to be adjusted depending on the source document.
The grayscale images are retained in a separate directory so that other threshold values can be
tested without rasterizing the original PDF file again.

Binarization can affect illustrations and remove faint details.
Rasterizing the pages also removes any existing searchable text layer, annotations and links from
the processed pages, and document-level information such as bookmarks may not be retained.
The original PDF file should therefore be kept and the resulting PDF checked before use.
