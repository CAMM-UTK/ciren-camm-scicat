---
title: cammcat help
parent: CLI Reference
layout: default
---

```
$ cammcat help [settings|format]
```

List recognized setting and metadata field names.

## Usage

```bash
cammcat help [settings|format]
```

- `settings` - print the names of all settings recognized by `cammcat`
  (client settings, data lake, and dataset metadata fields), one per line.
  This lists names only, not their values. Use
  [`cammcat config list --all`](config.md) to see current values.
- `format` - print only the dataset metadata field names that can be used
  with `cammcat list --fields` (for example in a config file or as
  `CAMM_<NAME>` environment variables).

With no topic, `help` prints nothing.

## Examples

```bash
cammcat help format
cammcat --config-file camm_config.py help settings
```

<!-- END -->
