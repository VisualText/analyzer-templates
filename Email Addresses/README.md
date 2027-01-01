# Email Addresses

Finds email addresses in text and splits each into its parts: the name, the domain, the subdomain, the ending and the country.

## Analyzer Notes

Needs **NLP Engine 5.2.0** or later.

For *Write to jane_doe@mail.example.co.uk today* the output is:

```
address=jane_doe@mail.example.co.uk, local=jane_doe, subdomain=mail, domain=example, tld=co.uk, country=United Kingdom
```

It also reads addresses that are spelled out to hide them from spam robots: *jane at example dot com*, *jane [at] example [dot] com*, *jane(at)example.com*.

To run the analyzer, put a text file in the `input` folder (two samples are provided) and run it. The results are in `output.json` and `emails.kbb` in the output log (e.g. `input/<file>.txt_log/`).

## How it works

One loose rule finds everything with the shape of an address. A strict function then decides whether it is one. A new kind of address therefore needs no new rule.

- **`emailparts`** marks the dots that are inside a name (`example.com`), so that the period at the end of a sentence is left out. It also finds the spelled-out `at` and `dot`.
- **`email`** has the rule: names, an `@`, names. It calls `EmailParse` to check the match and to record it.
- **`emailfuncs`** has `EmailParse`. It reads the names after the `@` from the end:
  1. The last name must be a known ending (`com`, `org`, `uk` ...).
  2. A two-letter country code after `co`, `com`, `ac` and the like makes one ending: `co.uk`.
  3. The name before the ending is the domain. Anything before that is the subdomain.
- **`kbinit`** and **`output`** create the `emails` concept and write it with `SaveKB` and `JsonKB`.

## The knowledge

| File in `kb/user` | Has | From |
|---|---|---|
| `url-domains.dict` | The endings: `com`, `org`, `museum`, `photography` ... | `misc` in the VisualText files |
| `url-countries.dict` | The country codes and their countries | `misc` in the VisualText files |
| `email.kbb` | The names that come before a country code: `co`, `com`, `ac` ... | This template |

The rules don't match on the dictionary words. A word such as `co` or `dot` is an ending only when it is the last name of an address, and the function looks it up there with `dictfindword`.

## What it leaves out

- An address whose ending is not in the dictionaries, such as `user@localhost`. Add the ending to `url-domains.dict` if you need it.
- A plain *at* needs spelled-out dots: *look at example.com* is not an address, and *jane at example dot com* is one.
- Addresses with quotes or spaces in the name (`"jane doe"@example.com`).

## Good to know

- With a plain *at*, the analyzer guesses. *See you at 5 at cafe dot com* gives `5@cafe.com`.
- The domain is written in lower case. The name before the `@` stays as it was written.

## Extending it

- **Stricter or looser checks** go in `EmailParse`, in `emailfuncs.nlp`.
- **Other ways of hiding an address** (`jane AT example DOT com` already works; `jane -at- example` doesn't) go in `emailparts.nlp`, as one more rule that makes an `_at` or a `_dot`.
- **More second-level names** go in `email.kbb`.
