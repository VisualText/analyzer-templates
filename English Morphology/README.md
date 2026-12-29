# English Morphology

Finds the root and features of English words, and makes other forms of them with the morphology functions.

## Analyzer Notes

Needs **NLP Engine 5.1.0** or later.

A *reading* is one analysis of a word: its part of speech, root and features. *leaves* has two: the plural of *leaf*, and a form of the verb *leave*. This template finds the readings of each word, uses the context to choose between them, and goes the other way too, from a root to its forms.

For *She leaves the leaves on the ground* the output includes:

```
word2: text=leaves, readings=1, pos=verb, root=leave, vform=pres3sg, tense=present, person=3, number=singular
word4: text=leaves, readings=1, pos=noun, root=leaf, number=plural
...
leave: past=left, form=[leaving,left,leaved,leave,leaves]
leaf: plural=leaves, form=[leaf,leaves,leafs]
```

To run the analyzer, put a text file in the `input` folder (a sample is provided) and run it. The results are in `morphology.kbb` and `output.json` in the output log (e.g. `input/<file>.txt_log/`).

## The passes

- **`dicttokz`** tokenizes the text. It gives each word its readings from the `-morph.kbb` files in `kb/user`.
- **`morphfuncs`** has the functions that record words and make their forms.
- **`kbinit`** creates the `morphs` concept that holds the results.
- **`context`** rules out readings that don't fit: after *she*, *leaves* is a verb; after *the*, it isn't.
- **`words`** records each word with its first remaining reading. `readings` is how many remain, so more than 1 means that the word is still ambiguous.
- **`output`** writes the results.

## The functions

| Function | Gives | Used in |
|---|---|---|
| `readings(N(1))` | All readings of a word in the text | `morphfuncs` |
| `[reading="pos=verb tense=past"]` | In a rule: matches a word that has such a reading | `context` |
| `keepreadings(N(1),"pos=verb")` | Keeps only the readings that fit | `context` |
| `dropreadings(N(1),"pos=verb")` | Rules out the readings that fit | `context` |
| `inflect("write","pos=verb tense=past")` | The best form: *wrote* | `morphfuncs` |
| `inflections("write","pos=verb")` | Every form that fits | `morphfuncs` |
| `findreading(N(1),"pos=verb")` | The first reading that fits, or 0 | |
| `morph("leaves")` | The readings of any string, not only of a word in the text | |

A reading is a knowledge base concept, so `strval(L("reading"),"root")` gets its root.

## Extending it

- **Add your own words** to `kb/user/my-morph.kbb`. One line with a class covers every form: `doomscroll: class=verb-ed`. The file also shows how to guess at unknown words: *podcastized* gets the root *podcastize* and is marked `guess=1`.
- **Add context rules** to `context.nlp`. The ones there are only a start, and many words stay ambiguous.
- **Use another language** by replacing `en-morph.kbb` with `pt-morph.kbb` or `es-morph.kbb` from the VisualText files. Their licenses differ from the English one, so check them before you distribute the analyzer. The rules in `context.nlp` and the forms in `AddLemma` are for English and need changing.

## Good to know

- If you add a dictionary that gives parts of speech, such as `en-full.dict`, the words in it no longer get readings from `en-morph.kbb`.
- `en-morph.kbb` doesn't connect *better* to *good*.
- `inflect` returns 0 if there is no such form.
- `en-morph.kbb` is a copy of `languages/English/en-morph.kbb` in the VisualText files. Keep your changes in `my-morph.kbb`, so that you can replace it with a newer one.
