---
title: cammcat config
parent: CLI Reference
layout: default
---

`$ cammcat config list`

Inspect configuration settings. The `config` command itself is not
implemented; use the `list` subcommand.

## Usage

```bash
cammcat --config-file PATH config list [--all]
```

`--config-file` is a global flag (see [Configuration](../configuration.md)). It
can also be set via `CAMM_CONFIG_FILE`.

## Subcommands

`$ cammcat config list`

By default, prints only the non-empty settings defined in the config file, one
per line, as `key=value`, sorted by key.

- If `--config-file` is not set, a warning is printed.
- If the config file does not exist, a `FileNotFoundError` is raised.
- `token` and `password` are printed as `<redacted>`.

`$ cammcat config list --all`

Prints the fully merged settings (config file + environment variables + CLI
flags), excluding unset values. Use this to see the values that commands will
actually use.

## Examples

Show only what is in the config file:

```bash
cammcat --config-file camm_config.py config list
```

Show all settings currently in effect:

```bash
cammcat --config-file camm_config.py config list --all
```

<!-- END -->
