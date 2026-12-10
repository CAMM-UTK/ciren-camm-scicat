---
title: cammcat show
parent: CLI Reference
layout: default
---

```
$ cammcat show <pid> [<pid> ...]
```

Print the full metadata record and original data blocks for one or more
datasets, as JSON.

## Usage

```bash
cammcat show [dataset_id ...] [--data-blocks]
```

- `dataset_id` - zero or more dataset PIDs to display. If none are given,
  nothing is printed.
- `--data-blocks` - accepted for compatibility, but currently has no effect:
  the original data blocks are always printed.

## Output

For each PID given, prints two pretty-printed JSON documents: the dataset
record, followed by its original data blocks.

## Example

```bash
cammcat show 20.500.12345/abc-123
```

<!-- END -->
