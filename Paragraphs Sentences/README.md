# Paragraphs Sentences

Splits a text into paragraphs and sentences. Use it as the start of an analyzer that works sentence by sentence.

## Analyzer Notes

Needs **NLP Engine 5.2.0** or later.

*Dr. Maria Lopez met Sen. John R. Tillman at 10 a.m. on Jan. 5. They discussed the U.S. budget, i.e. the $3.5 billion shortfall. Was it approved? No.* gives four sentences:

```
Dr. Maria Lopez met Sen. John R. Tillman at 10 a.m. on Jan. 5.
They discussed the U.S. budget, i.e. the $3.5 billion shortfall.
Was it approved?
No.
```

In the parse tree, each paragraph is a `_paragraph` node with `_sentence` nodes in it. The sentences are also written to `output.json` and `paragraphs.kbb` in the output log (e.g. `input/<file>.txt_log/`), as paragraphs with their sentences.

To run the analyzer, put a text file in the `input` folder (two sample texts and five articles are provided) and run it.

## How it works

| Pass | Does |
|---|---|
| `breaks` | Marks the token after an empty line |
| `paragraphs` | Makes a `_paragraph` of the tokens up to the next empty line. A sentence can go on over a line end |
| `enders` | Finds every `.`, `?` and `!`, with the quotes and brackets that close after it, and asks `EndsSentence` |
| `sentences` | Makes a `_sentence` of everything up to the next end. A title has no period and is a sentence too |
| `record` | Makes a concept for each paragraph and sentence |
| `sentfuncs` | `EndsSentence` and its helpers |
| `kbinit`, `output` | Create the `paragraphs` concept and write it with `SaveKB` and `JsonKB` |

Most of what makes sentences hard is in one function, `EndsSentence`. It asks these questions in order:

| | Question | Example | Ends? |
|---|---|---|---|
| 1 | Nothing after it? | end of the paragraph | yes |
| 2 | No space after it? | `3.5`, `example.com`, `e.g.,` | no |
| 3 | A small letter after it? | *etc. and*, *"Go!" he said* | no |
| 4 | Is it a `?` or `!`? | | yes |
| 5 | A number that starts a line before it? | *1. Buy milk.* | no |
| 6 | An abbreviation before it? | see below | |
| 7 | One capital letter before it, or letters with periods? | *John R. Jones*, *U.S.*, *a.m.* | see 8 |
| 8 | Does the next word start like a sentence? | *the U.S. In 2019* | yes, if so |
| 9 | Anything else | | yes |

A word *starts like a sentence* if it has a capital and is a word such as *The*, *He*, *In* or *It*. These words have a capital only at the start of a sentence; a name has one anywhere (*U.S. Attorney*).

## The knowledge

| File in `kb/user` | Has | From |
|---|---|---|
| `abbreviations.dict` | Abbreviations, and when each is one | This template |
| `en-function-words.dict` | *the*, *he*, *in*, *it* ... | `languages/English` in the VisualText files |

`abbreviations.dict` gives each word an attribute `abbrev`:

| `abbrev` | Means | Examples |
|---|---|---|
| `never` | Its period never ends a sentence | `Dr.`, `Mr.`, `Prof.`, `vs.`, `Jan.` |
| `cap` | An abbreviation only with a capital, before a name or a number. These are words too | *Sen. Smith*, *Mar. 3*, and *We sat in the sun. Then ...* |
| `num` | An abbreviation only before a number | *No. 5*, *p. 12*, and *I said no. Then ...* |
| `maybe` | Its period can also end the sentence (question 8) | *Acme Inc. reported a loss.* and *She works at Acme Inc. The company ...* |

## What it leaves out

- After an abbreviation that can end a sentence, a new sentence is seen only if it starts with a word such as *The* or *He*. *We met at 5 p.m. Negotiators had worked all day* stays one sentence.
- A sentence that starts with a small letter after a period (*iPhones are popular. eBay sells them.*).
- An empty line in the middle of a sentence makes two paragraphs.

## Good to know

- `text.txt` has a paragraph for each kind of difficulty. `text2.txt` has the texts the analyzer was tested on after it was written, without changes to them.
- A quote that closes has no space before it, and one that opens has. That is how `"Go!" he said.` and `Go! "Now."` are told apart.

## Extending it

- **More abbreviations** go in `abbreviations.dict`, each with the `abbrev` that fits. A field has its own (`Fig.`, `et al.`, `v.` in law, `mg.` in medicine).
- **Other tests** go in `EndsSentence`, in `sentfuncs.nlp`.
- **Your own passes** come after `sentences`, with `@PATH _ROOT _paragraph _sentence` to work inside each sentence.
