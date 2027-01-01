# Telephone Numbers

Finds telephone numbers in text and gives each in a standard form, with its country code, area code, extension and label.

## Analyzer Notes

Needs **NLP Engine 5.2.0** or later.

For *Fax: +44 (0)20 7946 0958* the output is:

```
kind=international, e164=+442079460958, countrycode=44, country=Guernsey,Isle of Man,Jersey,United Kingdom, national=2079460958, label=fax, text=+44 (0)20 7946 0958
```

It reads four kinds of number:

| Kind | Examples | Needs |
|---|---|---|
| `international` | `+44 20 7946 0958`, `011 44 20 7946 0958`, `0049 30 12345678` | A known country code, and 8 to 15 digits |
| `nanp` (North America) | `(212) 555-0142`, `212.555.0142`, `1-212-555-0142`, `+1 212 555 0142` | Groups of 3, 3 and 4 digits. The area code and the exchange start with 2 to 9 |
| `national` | `030 12345678`, `01 23 45 67 89`, `(02) 9876 5432` | Starts with 0, two groups or more, 9 to 11 digits |
| `local` | `555-0142` | 3 and 4 digits with a hyphen |

To run the analyzer, put a text file in the `input` folder (four samples are provided) and run it. The results are in `output.json` and `telephones.kbb` in the output log (e.g. `input/<file>.txt_log/`).

### The fields

| Field | Has |
|---|---|
| `kind` | `international`, `nanp`, `national` or `local` |
| `e164` | The number in the standard form `+12125550142`. Not for `national` and `local`: their country is not known |
| `countrycode`, `country` | For `international`. One code can have several countries |
| `area`, `exchange`, `line` | For `nanp`: `212`, `555`, `0142`. All are text, so a zero in front stays |
| `national` | The digits without the country code |
| `extension` | From `ext. 42`, `x204`, `extension 9` |
| `label` | `fax`, `mobile`, `home` or `work`, if a word before the number says so |
| `text` | The number as it was in the text |

## How it works

One loose rule finds groups of digits. A strict function then decides whether they are a telephone number.

- **`phone`** has the rule: up to seven groups of digits, with separators and brackets that may or may not be there. It calls `PhoneParse`.
- **`phonefuncs`** has `PhoneParse`. It reads the groups and looks for the longest run of them that makes one of the four kinds. In *He rang 212 456 7890 24 times* the rule matches four groups and `PhoneParse` keeps three. It tells the rule which elements to reduce, with `singler(G.from,G.to)`.
- **`extension`** adds an extension that follows, and the text of the number.
- **`kbinit`** and **`output`** create the `telephones` concept and write it with `SaveKB` and `JsonKB`.

`phone` is a recursive pass (`rec` in the sequence): it runs again until it finds nothing new. In `646 555 0101 917 555 0102` the rule matches six groups and keeps three, and the next run finds the other three.

A number is not found in the middle of something else. `192.168.212.555`, `2023-12-25`, `$212,456,7890` and `555-0188-A` have digits before or after that belong to them.

## The knowledge

| File in `kb/user` | Has | From |
|---|---|---|
| `tel-country-codes.dict` | The country codes and their countries | `misc` in the VisualText files |
| `phone.dict` | Words that say a number follows (`tel`, `call`, `fax`, `mobile` ...), some with a label | This template |

A run of digits with nothing else, such as `2125550142`, can be an invoice or an order. It is a telephone number only after one of the words in `phone.dict`, on the same line and at most five words back.

## What it leaves out

- Numbers inside a country that don't start with 0, other than in North America: `8 601 12345`. Without the numbering plan of the country, they can't be told from other groups of digits.
- Short numbers (`911`, `112`) and numbers in letters (`1-800-FLOWERS`).
- A national number in one run of digits with no word before it: `02079460958`.

## Good to know

- `text4.txt` has the texts the analyzer was tested on after it was written, without changes to them. Use it the same way: write the numbers you expect, then run.
- The analyzer does not know how long a number is in each country. *+44 20 7946 0958 24 hours* gives a number that ends in `24`.
- `555-0188` is a local number also in *the part weighs 555-0188 grams*.
- `$text` gives a space for a line end too. The functions use the name of the node (`pnname`) to tell a space from a line end, so that two numbers on two lines stay two.

## Extending it

- **Stricter or looser checks** go in `PhoneKind`, in `phonefuncs.nlp`. The numbering plan of a country (how many digits, which first digits) would be one more kind there, or a knowledge base with a concept per country code.
- **More words for a telephone or a label** go in `phone.dict`.
- **Other ways to write an extension** go in `extension.nlp`.
