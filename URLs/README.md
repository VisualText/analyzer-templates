# URLs

Finds links in text and splits each into its parts: scheme, host, port, path, query and fragment.

## Analyzer Notes

Needs **NLP Engine 5.2.0** or later.

For *Download from ftp://files.example.co.uk/pub/tool-2.1.tar.gz.* the output is:

```
url=ftp://files.example.co.uk/pub/tool-2.1.tar.gz, scheme=ftp, host=files.example.co.uk, subdomain=files, domain=example, tld=co.uk, country=United Kingdom, path=/pub/tool-2.1.tar.gz
```

It reads links with a scheme (`https://`, `ftp://`, `s3://` ...) and without one (`www.visualtext.org`, `mail.google.com/mail/u/0`). The period, comma, quote or bracket after a link is left out, also in a Markdown link such as `[the guide](https://docs.example.org/guide/)`.

To run the analyzer, put a text file in the `input` folder (three samples are provided) and run it. The results are in `output.json` and `urls.kbb` in the output log (e.g. `input/<file>.txt_log/`).

### The fields

| Field | Has |
|---|---|
| `url` | The link as it was in the text |
| `scheme` | `https`, `ftp`, `s3` ... in lower case |
| `user` | The part before an `@`: `anon:secret` |
| `host` | The whole host in lower case: `files.example.co.uk` |
| `subdomain`, `domain`, `tld` | `files`, `example`, `co.uk` |
| `country` | The country of a two-letter ending |
| `ip` | The host, if it is an IP address: `10.0.4.17` |
| `port` | `8080` |
| `path` | `/pub/tool-2.1.tar.gz` |
| `query` | The part after the `?`: `q=nlp+tools&page=2` |
| `fragment` | The part after the `#` |

## How it works

Loose rules find everything with the shape of a link. A strict function then decides whether it is one. A new kind of link therefore needs no new rule.

- **`ends`** marks the punctuation that ends a phrase: a period, comma, quote or bracket with white space after it. Inside a link the same characters have none (`a.b,c`), so they stay part of it.
- **`url`** has the rules: a scheme and everything up to white space, or a name, a dot and a name. Each calls `UrlParse` to check the match and to record it. Email addresses are taken out first, so that `example.com` in `jane@example.com` is not a link.
- **`urlfuncs`** has `UrlParse`. It cuts the text of the link at `://`, `#`, `?`, `/`, `@` and `:`, and reads the host from the end:
  1. A two-letter country code after `co`, `com`, `ac` and the like makes one ending: `co.uk`.
  2. The name before the ending is the domain. Anything before that is the subdomain.
- **`kbinit`** and **`output`** create the `urls` concept and write it with `SaveKB` and `JsonKB`.

A scheme is proof enough: `http://localhost:3000` is a link. Without a scheme, `readme.md` and *no.It was late* look like hosts too (`md` is Moldova and `it` is Italy). A host without a scheme therefore needs a known ending, and one of these:

| | Example |
|---|---|
| `www` in front | `www.example.de` |
| An ending of more than two letters | `example.com`, `example.museum` |
| An ending such as `co.uk` | `example.co.uk` |
| A path | `bit.ly/123xyz` |

## The knowledge

| File in `kb/user` | Has | From |
|---|---|---|
| `url-domains.dict` | The endings: `com`, `org`, `museum`, `photography` ... | `misc` in the VisualText files |
| `url-countries.dict` | The country codes and their countries | `misc` in the VisualText files |
| `url.kbb` | The names that come before a country code: `co`, `com`, `ac` ... | This template |

The rules don't match on the dictionary words. A word such as `co` or `it` is an ending only when it is the last name of a host, and the function looks it up there with `dictfindword`.

## What it leaves out

- A host with a two-letter ending and nothing else, such as `example.de` or `youtu.be`. Write it with a scheme, `www` or a path.
- Links with no `//`, such as `mailto:jane@example.com` and `tel:+15550100`.
- IPv6 hosts: `http://[::1]:8080/`.
- An IP address with no scheme. `2.5.1.3` can be a version number.

## Good to know

- `text3.txt` has the texts the analyzer was tested on after it was written, without changes to them. Use it the same way: write the links you expect, then run.
- A `)` at the end is part of the link only if a `(` in the link needs it: `https://en.wikipedia.org/wiki/NLP_(disambiguation)`.
- The host is written in lower case. Everything else stays as it was written.

## Extending it

- **Stricter or looser checks** go in `UrlParse`, in `urlfuncs.nlp`.
- **The name of a scheme** (`https` is *Hypertext Transfer Protocol Secure*) could come from a dictionary with an attribute per scheme, looked up with `dictfindword` as the endings are.
- **More second-level names** go in `url.kbb`.
