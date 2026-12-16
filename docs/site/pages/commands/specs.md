# biopilot specs

List the completion specs BioPilot can use for general commands (git, cd, ls…).

```text
biopilot specs list [--shell <shell>]
```

A spec describes the subcommands, options and values of a command. BioPilot inherits its specs for general commands from Inshellisense. The bioinformatics tools of the Catalog and the learned tools do not come from specs: they come from the Catalog and from your Profiles, and are not listed here.

## biopilot specs list

It prints the names of the available specs as one JSON array on a single line:

- the specs built in;
- the local specs found in `~/.fig/autocomplete/build` and in the folders listed under `[specs]` `path` in your settings (`rc.toml`);
- with `--shell`, your shell aliases, first.

| Option | Effect |
|---|---|
| `-s`, `--shell <shell>` | also list the aliases of this shell; `bash` or `zsh` |

An unsupported shell ends with an error and exit code `1`.

## Examples

```shell
biopilot specs list
biopilot specs list --shell bash
biopilot specs list | jq -r '.[]' | grep -x git
```

## See also

[`complete`](complete.md) · [Settings](../reference/settings.md) · [How it works](../usage/how-it-works.md)
