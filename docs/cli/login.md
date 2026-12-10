---
title: cammcat login
parent: CLI Reference
layout: default
---

```
$ cammcat login
```

Authenticate against the SciCat client using the currently configured
credentials and confirm that login succeeds. Useful for validating a config
file or environment variables before running `create`.


## Usage

```bash
cammcat login
```

Uses `--scicat-base-url` / `CAMM_BASE_URL`, plus one of:

- `CAMM_TOKEN` (preferred; takes precedence when both are set)
- `CAMM_USERNAME` + `CAMM_PASSWORD`

These values can also come from the config file. With a token, `login` sends a
test request to SciCat to verify the token. With a username/password pair, it
exchanges the credentials for a token via LDAP.

See [Configuration](../configuration.md) for details. On failure, an
authentication error is raised with details from the SciCat server.


<!-- END -->
