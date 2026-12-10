---
title: cammcat list-files
parent: CLI Reference
layout: default
---

```
$ cammcat list-files <pid> [<pid> ...]
```

List the files recorded in the original data block(s) for one or more
datasets.

## Usage

```bash
cammcat list-files <dataset_id> [dataset_id ...]
```

- `dataset_id` - one or more dataset PIDs. At least one PID is required; the
  command raises an error if none are given.

## Output

Prints a fixed-width table with columns:

```
PID   UID   GID   Size   mTime   Filepath
```

## Example

```bash
cammcat list-files CAMM/abc-123 CAMM/def-456
```

<!-- END -->
