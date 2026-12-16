# biopilot complete

Print, as JSON, the suggestions BioPilot would show for a command line.

```text
biopilot complete "<input>"
```

The input is the command line as typed so far, in a single argument: put it in quotes. It does not need a session: it reads your settings (`rc.toml`), the Catalog, the active environment and the files of the current folder, like a terminal in a session does, then prints the suggestions and exits.

Use it to see what BioPilot offers for a line without typing it, to report a wrong suggestion, or from a script.

## The space at the end counts

As in the terminal, a line that ends with a space asks for the next word; a line without one asks to complete the word being typed.

| Input | Suggestions for |
|---|---|
| `"samtools so"` | the word `so`: `sort` |
| `"samtools sort "` | the next word: the options and the input of `samtools sort` |
| `"fastp --in1 "` | the value of `--in1`: the read files of the project |

## Output

One JSON object on a single line:

| Field | Content |
|---|---|
| `suggestions` | the suggestions, in the order they would be shown |
| `argumentDescription` | the description of the value expected, when there is one |
| `activeToken` | the word being completed, when the line does not end with a space |

Each suggestion has its `name`, its other names (`allNames`), its `description`, its `type` (`subcommand`, `option`, `file`, `folder`…), its `priority` and, when it differs from the name, the text inserted (`insertValue`).

When there is nothing to suggest, it prints `{"suggestions":[]}`. The exit code is always `0`.

## Examples

```shell
biopilot complete "samtools so"
biopilot complete "fastp --in1 "
biopilot complete "bwa mem " | jq -r '.suggestions[].name'
```

## See also

[How it works](../usage/how-it-works.md) · [`check`](check.md) · [`info`](info.md) · [Troubleshooting](../help/troubleshooting.md)
