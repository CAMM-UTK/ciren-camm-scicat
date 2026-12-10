---
title: Configuration
layout: default
nav_order: 3
---

# Configuration

Options can be passed to the `cammcat` CLI three ways, in order of priority:

1. CLI flags (take priority over other settings)
2. Environment variables
3. Config file (lowest priority)


## Required settings

- Base URL for the REST API
    - `--scicat-base-url`, `CAMM_BASE_URL` env variable, or `base_url` in the
      config file.
- Data lake root directory
    - `--datalake`, `CAMM_DATALAKE` env variable, or `datalake` in the config
      file.
    - Required by `cammcat add`. `cammcat create` uses it to store paths
      relative to the data lake.
- Authentication: provide **either** a token **or** a username/password pair.
  A token takes precedence when both are set.
    - `CAMM_TOKEN` env variable, or `token` in the config file
    - `CAMM_USERNAME` + `CAMM_PASSWORD` env variables, or `username` +
      `password` in the config file
- Public key: The current SciCat server uses a self-signed cert; set this env
  variable so the `requests`/`pyscicat` client can connect.
    - `CURL_CA_BUNDLE` env variable
- Metadata required to create new datasets
    - `--contactEmail`, `CAMM_CONTACTEMAIL`, or `contactEmail`
    - `--creationLocation`, `CAMM_CREATIONLOCATION`, or `creationLocation`
    - `--owner`, `CAMM_OWNER`, or `owner`
    - `--principalInvestigator`, `CAMM_PRINCIPALINVESTIGATOR`, or `principalInvestigator`
    - `--ownerGroup`, `CAMM_OWNERGROUP`, or `ownerGroup`


For example:

```
export CAMM_BASE_URL="https://scicat-ciren.cn.isaac.utk.edu/api/v3"

export CAMM_USERNAME="<Your UT NetID>"
export CAMM_PASSWORD="<Your UT password>"

export CAMM_DATALAKE="/path/to/camm/data/lake"

export CURL_CA_BUNDLE="/path/to/cammcat/certs/scicat.crt"
```


## CLI Flags

```
cammcat \
    --config-file CONFIG_FILE \
    --scicat-base-url BASE_URL \
    [...]
```

**Global options** can be used with any subcommand and precede the subcommand
on the command line (`cammcat [global options] subcommand [options]`):

|  Flag                                                |  Description 
| ---                                                  | ---
|  `--log-level {debug,info,warning,error,critical}`   |  Logging verbosity (default: `warning`). 
|  `--config-file PATH`                                |  Path to a config file (default: `$CAMM_CONFIG_FILE`). 
|  `--scicat-base-url URL`                             |  SciCat base URL (default: `$CAMM_BASE_URL`). 
|  `--dry-run`, `-n`                                   |  Don't make changes; print what would happen. (Used by `add` and `create`.) 


## Environment variables

|  Variable             |  CLI                 | Description
| ---                   | ---                  | ---
|  `CAMM_CONFIG_FILE`   |  `--config-file`     | Path to config file.
|  `CAMM_BASE_URL`      |  `--scicat-base-url` | Base URL of the SciCat REST API
|  `CAMM_TOKEN`         |  -                   | SciCat API token (preferred over username/password)
|  `CAMM_USERNAME`      |  -                   | UTK NetID
|  `CAMM_PASSWORD`      |  -                   | UTK Password
|  `CAMM_DATALAKE`      |  `--datalake`        | Data lake root directory for storing datasets
|  `CAMM_<SETTING>`     |  -                   | Any dataset metadata attribute, e.g. `CAMM_OWNERGROUP`, `CAMM_CONTACTEMAIL` \*

\* Any dataset metadata attribute (the fields used when creating a dataset,
e.g. `contactEmail`, `ownerGroup`, `datasetName`, `keywords`, ...) can be set
via an environment variable of the form `CAMM_<FIELDNAME>` (all uppercase).
Run `cammcat help format` for the list of metadata field names.

**Connect to the REST API**

Export the base url for the SciCat REST API:

```
export CAMM_BASE_URL="https://scicat-ciren.cn.isaac.utk.edu/api/v3"
```


**Authentication**

Provide **either** a token or a username/password pair:

```
export CAMM_TOKEN="<you can get this from the web frontend>"

# --- or ---

export CAMM_USERNAME="<Your UT NetID>"
export CAMM_PASSWORD="<Your UT password>"
```

A token takes precedence when both are set.

> **IMPORTANT** The SciCat server is currently using a self-signed cert. You
> must provide the path to the local copy of the public key in the
> `CURL_CA_BUNDLE` env variable to connect (included in the cammcat repo):

```
export CURL_CA_BUNDLE="/path/to/cammcat-repo/certs/scicat.crt"
```

Export the env variables, and then test your connection:

```bash
cammcat login
```


## Config file

The path can be set with `CAMM_CONFIG_FILE` or `--config-file` (overrides the
env variable). The file is a plain Python file; any recognized setting can be
assigned as a variable. Unrecognized variables are ignored. Note that
`cammcat create` still requires `--sourceFolder` and `--datasetName` on the
command line, even when those values are also present in the config file or
environment. For example:

```python
# camm_config.py
base_url = "https://scicat-ciren.cn.isaac.utk.edu/api/v3"
datalake = "/path/to/camm/data/lake"
contactEmail = "me@utk.edu"
ownerGroup = "CAMM"
principalInvestigator = "PI's Name"
```

Inspect the settings defined in a config file:

```bash
cammcat --config-file camm_config.py config list
```


## Inspecting resolved settings

```bash
cammcat config list --all   # show all merged settings and their values
cammcat help settings       # list all recognized setting names
cammcat help format         # list dataset metadata field names
```

`cammcat config list` (without `--all`) prints only the non-empty settings
defined in the config file. `token` and `password` are redacted.

<!-- END -->
