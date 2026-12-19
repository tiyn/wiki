# tar

tar is a package that acts a an archiving utility.

## Usage

This section addresses the usage of the tar package.

### Uncompressing a tar Archive

A tar archive (`.tar`, `.tar.gz`, etc.) can be uncompressed by running the following command.
In this command `<tar archive>` stands in as a placeholder for the path of the tar archive. 

```sh 
tar -xf <tar archive>
```

### Creating a Split tar Archive

For uploading large directories a compressed tar archive can be split into multiple files using
`split` with the following command.

```sh
tar -czf - <directory> | split -b <part-size> - <archive>.part-
```

In this command `<directory>` is the path of the directory to be archived (e.g. `documents/`),
`<part-size>` is the maximum size of each part (e.g. `500M` for 500 MiB) and `<archive>` is the name
or path of the archive (e.g. `documents.tar.gz`).
The resulting files are named `documents.tar.gz.part-aa`, `documents.tar.gz.part-ab`, etc.
All parts are needed to reconstruct the archive with the following command.

```sh
cat <archive>.part-* > <archive>
```

Alternatively the archive can be uncompressed directly without reconstructing the archive file.

```sh
cat <archive>.part-* | tar -xzf -
```
