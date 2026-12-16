# biopilot complete

Print, as JSON, the suggestions BioPilot would show for a command line.

```text
biopilot complete "<input>"
```

The input is the command line as typed so far, in a single argument: put it in quotes. It does not need a session: it reads your settings (`rc.toml`), the Catalog, the active environment and the files of the current folder, like a terminal in a session does, then prints the suggestions and exits.

Use it to see what BioPilot offers for a line without typing it, to report a wrong suggestion, or from a script.

## In plain words

In a session, BioPilot shows its suggestions under the line while you type. `biopilot complete` asks the same question once, from outside: "if I type this, what do you suggest?" It answers with the list and stops. Nothing is shown under your line.

The suggestions you see while typing do not go through this command: the session asks the engine directly. `biopilot complete` uses the same engine, so its answer is the one the session would give in the same folder and environment.

It is a tool for checking and troubleshooting. You do not need it to use BioPilot.

## No options

`biopilot complete` has no options of its own, apart from `--help`. Options such as `--json` or `--print` are refused with an error: the output is always JSON already.

Put the line in quotes. An option inside the quotes is part of the line to complete, not an option of `biopilot complete`: `biopilot complete "fastp --in1 "` asks for the value of fastp's `--in1`.

## The space at the end counts

As in the terminal, the last character of the line changes the question:

- **no space at the end**: "complete the word I am typing". `"samtools so"` gives `sort`.
- **a space at the end**: "suggest the next word". `"samtools sort "` gives the options and the input of `samtools sort`.

Without the quotes, the shell drops the space at the end, and the question changes. Always put the line in quotes.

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
