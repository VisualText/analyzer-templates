# XOUT

Masks a text: every letter becomes `x` or `X` and every digit becomes `9`. The layout stays, and nothing of what the text said.

## Analyzer Notes

Use it to share the shape of a document (a resume, a form, a report) without its content, for example to show a layout problem to someone who must not see the data.

The input line

```
Phone: (217) 555-0142   Email: jordan.example@example.com
```

is masked to

```
Xxxxx: (999) 999-9999   Xxxxx: xxxxxx.xxxxxxx@xxxxxxx.xxx
```

- A capital letter becomes `X`, any other letter `x`, and a digit `9`. Letters with an accent too: `É` becomes `X`.
- Punctuation, spaces, tabs and line ends are not changed, so every line keeps its length and its columns.

To run the analyzer, put a text file in the `input` folder and run it. The masked text is written to `input/X/` under the same file name. The folder `input/X` must exist.

`input/Resumes` has six invented resumes in different layouts (plain, with accents and bullets, with tabs, an academic CV, a very short one, and one drawn with lines and dots). `input/X` has their masked copies. The people, companies, addresses and numbers in them do not exist.

## How it works

| Pass | Does |
|---|---|
| `Lines` | Groups the tokens into lines |
| `words` | Gives each word and number its masked form as the name of its node |
| `output` | Writes the tokens, by the names of their nodes, to `input/X/` |

The output pass writes the name of each node and not its `$text`: `$text` gives one space for any run of white space, which would lose the indents and the tabs.

## Good to know

- The mask hides what the text says, not everything about it. The length of each word and the place of each capital and digit stay visible. A short text with a known layout can still be guessed.
- File names are not masked.

## Extending it

- **To keep some words** (headings such as `EXPERIENCE`, or the words of a dictionary), add a test in `words.nlp` before the node is renamed.
- **To mask only some things** (names, telephone numbers), find them first with passes such as those of the Telephone Numbers or Email Addresses templates, and rename only those nodes.
