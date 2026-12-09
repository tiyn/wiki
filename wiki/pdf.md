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
