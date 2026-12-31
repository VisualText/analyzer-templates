# Address Parser

Finds United States postal addresses in text and splits each into its parts: number, street, unit, city, state and ZIP code.

## Analyzer Notes

Needs **NLP Engine 5.2.0** or later.

For *She now rents 915 W 3rd St Apt 12, Los Angeles, California 90013* the output is:

```
type=street, number=915, predir=W, street=3rd, suffix=ST, unit=Apt, unitnum=12, city=Los Angeles, state=CA, zip=90013
```

It reads addresses in a sentence and on an envelope, with or without commas:

| Kind | Example |
|---|---|
| Street | `1600 Pennsylvania Ave NW, Washington, DC 20500, USA` |
| Envelope lines | `4321 OAK ST` / `OAKTON MD 12345-6789` |
| No commas | `12 1ST ST NW HAMPTON IA 50441-1902` |
| Unit | `1 Market Plaza, Suite 300, San Francisco, CA 94105` and `55 Water Street, 3rd Floor, ...` |
| No street word | `350 Broadway, Boulder, CO 80305` and `4500 Highway 50, Carson City, NV 89701` |
| PO box | `P.O. Box 5678, Greenville, SC 29607-8901` |
| Rural route, highway contract | `RR 2 BOX 152 A` / `DULUTH MN 55811-9702` and `HC 72 Box 293, Elko, NV 89801` |
| Military | `PSC 802 Box 74, APO AE 09499` |
| Territories | `987 Calle Principal, San Juan, PR 00921-6543` |
| Older forms | `1234 N.E. 45th St., Seattle, Wash. 98105` and `One Liberty Plaza, New York, N.Y. 10006` |
| No capitals | `18 pine st, bend, or 97701` |
| No ZIP code, or no city | `221 Baker Street, Albany, NY.` and `123 Main Street SW, 98106-1234` |

To run the analyzer, put a text file in the `input` folder (five samples are provided) and run it. The results are in `output.json` and `addresses.kbb` in the output log (e.g. `input/<file>.txt_log/`).

### The fields

| Field | Has |
|---|---|
| `type` | `street`, `pobox`, `ruralroute`, `highwaycontract` or `military` |
| `number` | The house number: `915`, `12B`, `123-45`, `One` |
| `predir`, `postdir` | A direction before or after the street name: `N`, `NW` |
| `street` | The street name: `Main`, `3rd`, `Old Mill`, `Highway 50` |
| `suffix` | The street word as the USPS abbreviation: `ST`, `AVE`, `BLVD` |
| `unit`, `unitnum` | `Apt` and `4B`, `Suite` and `300`, `Floor` and `3rd` |
| `route`, `box` | For a PO box, a route or a military address |
| `city`, `state` | The state is always the two-letter code |
| `zip`, `zip4` | `12345` and, of `12345-6789`, `6789` |
| `country` | Only if it follows the address: `USA`, `United States` |
| `text` | The address as it was in the text |

## How it works

A US address is most certain at its end: a state, then a ZIP code. The analyzer finds that end first, and then reads back to a number.

Four loose rules give the shape: a number or a box, some words, perhaps a comma or a line end, some words, a state and ZIP code. A strict function, `AddressParse`, then reads the parts and decides whether they make an address. When it says no, the rule fails and the next number in the text gets its chance. *In 2019, John sold the house at 45 Elm St NW, Portland, OR 97201* therefore starts at `45` and not at `2019`.

| Pass | Does |
|---|---|
| `numbers` | Makes `1st` one word, so that the `ST` of `1ST ST` is not a street. Marks ZIP codes and numbers in words (`One`). |
| `region` | Finds a state right before a ZIP code. The words `in`, `or` and `me` are also state codes, and `Washington` is also a city, so a state counts only in this place. |
| `separators` | Turns commas and line ends into `_sep`, and an empty line into `_break`. |
| `white` | Removes the white space. |
| `boxes` | Finds `PO Box 123`, `RR 2 Box 152`, `HC 72 Box 293`, `PSC 802 Box 74`. |
| `address` | The four rules. Each calls `AddressParse`. |
| `country` | Adds a country that follows the address. |
| `addrfuncs` | `AddressParse` and its helpers. |
| `kbinit`, `output` | Create the `addresses` concept and write it with `SaveKB` and `JsonKB`. |

`AddressParse` reads the street line from both ends:

```
number  direction  NAME  street word  direction  unit
915     W          3rd   St                      Apt 12
```

A street without a street word (`350 Broadway`) needs capitals. A number inside the name needs a street word before it (`Highway 50`). So *3 trucks* and *40112 dollars* are not streets.

## The knowledge

All of it comes from the library dictionaries in `languages/English` of the VisualText files. No pass has a list of states or street words.

| File in `kb/user` | Has | Added here |
|---|---|---|
| `en-usa-states` | State names and codes | DC, the territories, the military codes `AA AE AP`, and abbreviations such as `Calif`, `Mass`, `Wash` |
| `en-usa-streetsuff` | Street words and their USPS abbreviations | |
| `en-directions` | `north`, `N`, `northwest`, `NW` ... | |
| `en-postal-secondary-designators` | `Apt`, `Suite`, `Unit`, `Floor` ... | |
| `en-countries` | Country names | Common names such as `USA`, `United States`, `UK` |

## What it leaves out

- Addresses outside the United States. *14 Rue de la Paix, 75002 Paris* is not found.
- An address with no state and a five-digit ZIP code only. Any five digits could be a ZIP code, so the analyzer asks for a state or for nine digits.
- An address with no ZIP code and no street word: *350 Broadway, Boulder, CO* is too much like *I have 3 dogs in Salem, OR*.
- Names, companies and `ATTN` lines above the address. They are not part of the output.

## Good to know

- `text5.txt` has the texts the analyzer was tested on after it was written, without changes to them. Use it the same way: write the addresses you expect, then run.
- *77 West End Ave* gives the direction `W` and the street `End`. The analyzer can't know that *West End* is one name.
- An address without capitals needs a street word and a street name of one or two words. Without that rule, *he drove 5 miles on the way, alone, or 10000 steps* would be an address in Oregon.

## Extending it

- **Stricter or looser checks** go in `AddressParse`, in `addrfuncs.nlp`.
- **A new kind of box or route** goes in `boxes.nlp`, as one more rule that makes a `_pobox` or `_route`.
- **More states, street words or unit words** go in the dictionaries in `kb/user`.
- **Other countries** need their own end pattern (in the UK, a town and a postcode) in a pass like `region`, and their own checks.
