# Analyzer Templates

[![PyPI: NLPPlus](https://img.shields.io/pypi/v/NLPPlus?label=PyPI%20NLPPlus&logo=pypi&logoColor=white)](https://pypi.org/project/NLPPlus/) [![npm: nlpplus](https://img.shields.io/npm/v/nlpplus?label=npm%20nlpplus&logo=npm)](https://www.npmjs.com/package/nlpplus)

These are template analyzers that appear in the **New Analyzer** selection list of the [NLP++ Language Extension for VSCode](https://marketplace.visualstudio.com/items?itemName=dehilster.nlp). When a user creates a new analyzer from the extension, they can pick one of these templates as a starting point and then extend it for their own domain.

For more on the NLP++ language and tooling, see the [VisualText / NLP++ project site](http://vscode.visualtext.org).

## Available Templates

Each folder in this repository is a self-contained analyzer template with its own `README.md`, sample `input/`, knowledge base (`kb/`), grammar/passes (`spec/`), and working directory (`tmp/`).

### [Address Parser](Address%20Parser/README.md)
Finds United States postal addresses in a sentence or on an envelope and splits each into number, street, unit, city, state and ZIP code. Also reads PO boxes, rural routes, highway contracts and military addresses. Built on the library dictionaries, with one strict function that checks every match.

### [Bare English](Bare%20English/README.md)
A bare-minimum parser bundled with the full English dictionary. A good starting point when you need dictionary lookup but don't want any domain-specific grammar pre-wired.

### [Bare Minimum](Bare%20Minimum/README.md)
The smallest possible analyzer skeleton — no dictionary, no rules. Use this when you want to build an analyzer from scratch with nothing in the way.

### [Date and Times](Date%20and%20Times/README.md)
Finds dates and times written in many ways (`25/12/2024`, `Sept 04, 2014`, `the first of May`, `2:21 p.m. PST`, `2017-02-03T09:04:08Z`), checks that each one exists, and gives it in the standard ISO 8601 form. Rules for the shapes and strict functions that check every match.

### [Email Addresses](Email%20Addresses/README.md)
Finds email addresses, also spelled-out ones (*jane at example dot com*), and splits each into name, subdomain, domain, ending and country. One loose rule and one strict function that checks every match.

### [English Morphology](English%20Morphology/README.md)
Finds the root and features of English words (*leaves*: *leaf* or *leave*), uses context to choose between readings, and makes other forms of a word with `inflect` and `inflections`. Needs NLP Engine 5.1.0 or later.

### [Knowledge Base](Knowledge%20Base/README.md)
A starter analyzer that builds, saves, and exports a knowledge base as JSON. Shows the minimal plumbing: an init pass that creates a `kb` global concept and populates it, and an output pass that persists it with `SaveKB` and `JsonKB` from the shared KB function library.

### [NLPPlus Interface](NLPPlus%20Interface/README.md)
A two-way data interface between the NLPPlus packages ([Python](https://pypi.org/project/NLPPlus/) and [NPM](https://www.npmjs.com/package/nlpplus)) and an analyzer: imports JSON handed in by a script into the knowledge base (via the `json2kbb` pass) and exports the knowledge base back out as `output.json`.

### [Paragraphs Sentences](Paragraphs%20Sentences/README.md)
Splits a text into paragraphs and sentences. One function decides whether a period ends a sentence, with a dictionary of abbreviations (`Dr.`, `No. 5`, `Inc.`), initials, `U.S.`, numbers, quotes and lists. A base for analyzers that work sentence by sentence.

### [Telephone Numbers](Telephone%20Numbers/README.md)
Finds telephone numbers written in many ways (North American, international with a country code, national with a leading zero) and gives each in the standard form `+12125550142`, with country, area code, extension and a label such as `fax` or `mobile`. One loose rule and one strict function that checks every match.

### [URLs](URLs/README.md)
Finds links, with or without a scheme, and splits each into scheme, subdomain, domain, ending, country, port, path, query and fragment. Leaves out the punctuation after a link. Loose rules and one strict function that checks every match.

### [XOUT](xout/README.md)
Masks a text: every letter becomes `x` or `X` and every digit `9`, while punctuation, spacing and line ends stay. Use it to share the layout of a document without its content. Comes with six invented resumes.

## Using a Template

1. Install the [NLP++ Language Extension](https://marketplace.visualstudio.com/items?itemName=dehilster.nlp) in VSCode.
2. Create a new analyzer from the extension and choose one of the templates above.
3. Drop the text you want to parse into the analyzer's `input/` folder and run the analyzer.
4. Inspect the generated output (e.g. `input/<file>.txt_log/output.json`) and extend the rules in `spec/` and the knowledge base in `kb/` for your domain.

## Rules for Contributing a Template

These are the rules for submitting a block analyzer to this repository:

1. The folder name should be a two-to-three-word descriptive name for the analyzer.
2. The first line in the README should be the same title with a `#` header.
3. The next non-empty line should be a short description of the analyzer — this text appears in the NLP++ VSCode Extension's template selection list.
4. The rest of the README should explain how to use and extend the analyzer.

Example:

```
# Moose Analyzer

Allows for analyzing text for articles on moose (appears in the description of the selection block analyzer selection list)

## Using the Moose Analyzer

The way in which to best utilize this analyzer is...
```

## Cross-repo release automation

This repo participates in the VisualText cross-repo release "percolation"
system: submodule bumps flow downstream automatically via `repository_dispatch`.
See **[nlp-engine/docs/PERCOLATION.md](https://github.com/VisualText/nlp-engine/blob/master/docs/PERCOLATION.md)** for the full map.
