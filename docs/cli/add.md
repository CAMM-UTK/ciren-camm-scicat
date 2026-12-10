---
title: cammcat add
parent: CLI Reference
layout: default
---

`$ cammcat add`

Copy a dataset (a folder or a single file) into the shared CAMM data lake.
This is a plain file-copy step and does **not** talk to SciCat — use
[`create`](create.md) afterward to register metadata.

## Usage

```bash
cammcat add (--sourceFolder PATH | --sourceFile PATH) [--datalake PATH] [options]
```

`--sourceFolder` and `--sourceFile` are mutually exclusive; exactly one is
required.

- `--sourceFolder PATH` — copy the entire directory tree into the data lake.
  Destination: `<datalake>/<key[:2]>/<key[2:]>/<folder-name>/`.
- `--sourceFile PATH` — copy a single file into its own named directory.
  Destination: `<datalake>/<key[:2]>/<key[2:]>/<file-stem>/<file-name>`.

Here `<key>` is a random 40-character hex string (for example
`ab/cdef...`, where `ab` is the first two characters and the remaining 38
characters form the next path component). The key prevents collisions when
more than one directory or file is added with the same basename.

The copied data is made read-only, and destination directories are made
sticky. If the destination already exists, the copy fails.

## Options

|  Option                        |  Description 
| ---                            | ---
|  `--sourceFolder PATH`         |  Directory to copy into the data lake. Mutually exclusive with `--sourceFile`.
|  `--sourceFile PATH`           |  File to copy into the data lake. Mutually exclusive with `--sourceFolder`.
|  `--datalake PATH`             |  Destination root directory for the data. Required; defaults to `$CAMM_DATALAKE` (or `datalake` in the config file).
|  `--checksums`, `-c`           |  Compute checksums (sha256) of the source files before copying.
|  `--verify-checksums`          |  Verify checksums after copying (implies `--checksums`).
|  `--chkAlg {sha256}`           |  Checksum algorithm (default: `sha256`). Only `sha256` is implemented.
|  `--datasetName NAME`          |  Ignored with a warning. The destination name is always derived from the source path.
|  `--dry-run`, `-n`             |  Global option: print what would be copied without copying anything. Place it before `add`.


## Checksums

When `--checksums` or `--verify-checksums` is set, a `checksums.sha256`
file (in standard `sha256sum` format) is written alongside the copied
dataset, e.g.:

```
<camm_datalake>/ab/cdef.../checksums.sha256
<camm_datalake>/ab/cdef.../experiment/...
```

With `--verify-checksums`, each file is re-hashed after the copy and
compared against the original, printing `OK` / `FAILED` per file.


## Examples

Copy a whole directory, with checksums computed and verified:

```bash
cammcat add \
  --sourceFolder /data/experiment \
  --datalake /camm/datalake \
  --verify-checksums
```

Copy a single file with checksums (but don't verify):

```bash
cammcat add \
    --sourceFile /data/sample.cif \
    --datalake /camm/datalake \
    --checksums
```

Preview without copying:

```bash
cammcat --dry-run add \
    --sourceFolder /data/experiment \
    --datalake /camm/datalake
```

After a successful copy, `add` prints the destination directory and a
suggested `cammcat create` command for registering the new dataset.

<!-- END -->
