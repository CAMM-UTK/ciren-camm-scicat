---
title: cammcat create
parent: CLI Reference
layout: default
---

```
$ cammcat create --sourceFolder <path/to/dataset>
```

Build the metadata record for the given dataset and register it (plus its data
block) in SciCat. `--sourceFolder` should normally point at data that has
already been copied into the CAMM data lake with [`add`](add.md).


## Usage

```bash
cammcat create --sourceFolder PATH --datasetName NAME [metadata options] [options]
```

## Required metadata

`--sourceFolder` and `--datasetName` are required on the command line. The
remaining required metadata can be supplied as CLI flags, environment
variables (`CAMM_<FIELD>`), or config-file entries - see
[Configuration](../configuration.md).

|  Flag                             |  Description 
| ---                               | ---
|  `--sourceFolder PATH`            |  Directory containing the dataset's files. Required on the command line. 
|  `--datasetName NAME`             |  Human-readable dataset name. Required on the command line. Pass `.` to use the basename of `--sourceFolder`. 
|  `--contactEmail EMAIL`           |  Contact email for the dataset. 
|  `--creationLocation TEXT`        |  Where the data was created. 
|  `--owner NAME`                   |  Dataset owner. 
|  `--principalInvestigator NAME`   |  PI for the dataset. 
|  `--ownerGroup GROUP`             |  Owning group (also added to `--accessGroups` automatically). 


## Common optional metadata

A large set of SciCat dataset fields is also exposed, including:
`--description`, `--keywords`, `--license`, `--classification`,
`--creationTime`, `--endTime`, `--instrumentId`, `--instrumentGroup`,
`--proposalId`, `--sampleId`, `--scientificMetadata`, `--sharedWith`,
`--techniques`, `--type`, `--version`, and more.

Run `cammcat create --help` for the complete, current list.


## Other options

|  Option                                       |  Description 
| ---                                           | ---
|  `--chkAlg {sha256}`                          |  Compute checksums for files in the data block using this algorithm, and record them in the metadata record. Only `sha256` is implemented. If omitted, no checksums are recorded.
|  `--datalake PATH` (env `CAMM_DATALAKE`)      |  Data lake root. Used to store `sourceFolder` and data-file paths relative to the data lake instead of as absolute paths. 
|  `--get-metadata-from-file PATH`              |  Extract scientific metadata automatically from a file and merge it into the dataset. Supports `.cif` and `.nxs` files (see [Supported file types](#supported-metadata-file-types)). 
|  `--dry-run`, `-n`                            |  Global option: print the dataset and data-block JSON instead of submitting them to SciCat. Place it before `create`. 


## What it does

1. Loads/merges settings (CLI > env > config file).
2. Builds a `CAMMDataset` record from the required/optional metadata fields.
3. Builds a data block by walking `--sourceFolder` and recording every file
   (size, modified time, uid/gid, optional checksum).
4. If `--get-metadata-from-file` is given, extracts additional
   `scientificMetadata` from that file and merges it in.
5. On `--dry-run`, prints the dataset and data block as JSON and exits.
   Otherwise, authenticates with SciCat, creates the dataset, verifies it was
   created, then creates the original data block, and prints the new dataset's
   PID.


## Supported metadata file types

`--get-metadata-from-file` currently supports:

- **`.cif`** - crystallographic information files (via `gemmi`). Extracts
  fields such as chemical formula, space group, cell parameters, authors, DOI,
  temperature/pressure, etc.
- **`.nxs`** - NeXus/HDF5 files (via `h5py`). Extracts instrument name, sample
  name, date, temperature, and pressure.


## Examples

Dry run to inspect the generated metadata before submitting:

```bash
cammcat --dry-run create \
  --sourceFolder /camm/datalake/ab/cdef.../experiment \
  --datalake /camm/datalake \
  --datasetName experiment \
  --contactEmail me@utk.edu \
  --creationLocation "UTK" \
  --owner "Your Name" \
  --principalInvestigator "PI's Name" \
  --ownerGroup CAMM
```

Create it for real, pulling extra metadata from a CIF file:

```bash
cammcat create \
  --sourceFolder /camm/datalake/ab/cdef.../experiment \
  --datalake /camm/datalake \
  --datasetName . \
  --get-metadata-from-file /camm/datalake/ab/cdef.../experiment/structure.cif \
  --contactEmail me@utk.edu \
  --creationLocation "UTK" \
  --owner "Your Name" \
  --principalInvestigator "PI's Name" \
  --ownerGroup CAMM
```
