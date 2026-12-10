---
title: Home
layout: default
nav_order: 1
---

# cammcat Documentation

`cammcat` is a Python package for managing CAMM datasets: copying raw data
into a shared CAMM data lake, building and registering dataset
metadata in a [SciCat](https://scicatproject.github.io/) instance, and
querying datasets that already exist there.

This site documents the **command-line interface (CLI)**, which is the
primary way most users will interact with the package.

## Topics

- **[Installation](installation.md)**: Install the `cammcat` CLI.
- **[Configuration](configuration.md)**: Setup your config file and environment variables.
- **[CLI command reference](cli/index.md)**: Using the `cammcat` CLI.

### Links to most common commands

- [`cammcat add`](./cli/add.md) — copy a dataset into the CAMM data lake
- [`cammcat create`](./cli/create.md) — register dataset metadata in SciCat
- [`cammcat list`](./cli/list.md) — list datasets in SciCat
- [`cammcat show`](./cli/show.md) — print full metadata for datasets


## Quick Start

Once installed, a typical workflow looks like this:

```bash
# 1. Copy data files into the CAMM data lake (does not require credentials)
cammcat add \
    --sourceFolder /data/experiment \
    --datalake /camm/datalake \
    --verify-checksums
# Copies /data/experiment -> /camm/datalake/<key[:2]>/<key[2:]>/experiment
# Prints the destination path

# 2. Register the dataset's metadata in SciCat
# 2a. Export your credentials. Put these in a .env file and source it instead
#     of typing this into the prompt so that it's not tracked in your bash history
export CAMM_BASE_URL="https://scicat-ciren.cn.isaac.utk.edu/api/v3"
export CAMM_USERNAME="<Your UTK NetID>"
export CAMM_PASSWORD="<Your UTK Password>"
# 2b. Create the dataset record in SciCat's database
cammcat create \
  --sourceFolder /camm/datalake/<key[:2]>/<key[2:]>/experiment \
  --datalake /camm/datalake \
  --datasetName "Name of experiment" \
  --contactEmail netid@utk.edu \
  --creationLocation "University of Tennessee, Knoxville" \
  --owner "Your Name" \
  --principalInvestigator "PI's Name" \
  --ownerGroup CAMM
# Returns PID of the new dataset

# 3. Confirm
cammcat list
cammcat show <pid>
```

See [Configuration](configuration.md) for how to avoid typing the
`--datalake`, credentials, and base URL every time.


<!-- END -->
