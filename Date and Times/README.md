# Date and Times

Finds dates and times in text, checks that each one exists, and gives it in the standard form (ISO 8601).

## Analyzer Notes

Needs **NLP Engine 5.2.0** or later.

For *Thursday, March 14, 2019 at 8:15 PM* the output is:

```
text=Thursday, March 14, 2019 at 8:15 PM, kind=datetime, iso=2019-03-14T20:15, weekday=Thursday, year=2019, month=3, day=14, hour=20, minute=15
```

| Kind | Examples | `iso` |
|---|---|---|
| `date` | `2024-12-31`, `25/12/2024`, `04.12.2023`, `19 February 2013`, `Sept 04, 2014`, `july 3rd 2013`, `the twenty-first of June, 2021` | `2024-12-31` |
| `date`, no year or no day | `July 4`, `the first of May`, `February 2013` | `--07-04`, `2013-02` |
| `time` | `10:04am`, `2:21 p.m.`, `14:30`, `9am`, `6.30pm`, `noon`, `5:30 p.m. PST` | `10:04`, `17:30-08:00` |
| `datetime` | `December 10, 2014, 11:02:21 pm`, `10:06am Dec 11, 2014`, `2017-02-03T09:04:08.001Z`, `Wed Aug 05 12:00:00 EDT 2015` | `2014-12-10T23:02:21` |
| `year` | `in 2008`, `from 1999 to 2004` | `2008` |
| `weekday` | `Friday` | |

To run the analyzer, put a text file in the `input` folder (three samples are provided) and run it. The results are in `output.json` and `dates.kbb` in the output log (e.g. `input/<file>.txt_log/`).

### The fields

| Field | Has |
|---|---|
| `text` | The date or time as it was in the text |
| `kind` | `date`, `time`, `datetime`, `year` or `weekday` |
| `iso` | The standard form. The hour is from 0 to 23 |
| `year`, `month`, `day` | Numbers |
| `weekday` | `Monday` to `Sunday`, if the text gives it |
| `hour`, `minute`, `second`, `fraction` | `fraction` is the part of a second: `001` |
| `offset`, `zone` | The time zone: `Z`, `+02:00`, `-05:00`, and its name if the text has one (`EST`) |
| `ambiguous` | 1 if the day and the month can be read both ways: `3/4/2024` |

## How it works

The rules give the shapes. The functions in `datefuncs` say whether the parts make a date or a time: the 30th of February does not, and neither do a month 13 and `25:61`. When a function says no, the rule fails.

| Pass | Does |
|---|---|
| `parts` | `3rd`, `twenty-first`, `a.m.`, `p.m.` |
| `times` | The times. `TimeParse` checks them and turns `2:21 p.m.` into hour 14 |
| `zones` | Adds `Z`, `+02:00` or `EST` to a time |
| `dates` | The dates. `NumericDate` and `NameDate` check them |
| `join` | Puts the parts together: weekday with date, date with time, and the years that stand alone |
| `record` | Makes a concept for each date and time, with the `iso` form |
| `kbinit`, `output` | Create the `dates` concept and write it with `SaveKB` and `JsonKB` |

`join` is a recursive pass (`rec` in the sequence): it runs again until it finds nothing new. *Fri, 12 Dec 2014 10:55:50* gets its weekday in the first run and its time in the second.

### Which number is the day?

| Written as | Read as |
|---|---|
| `2024-12-31`, `2024/12/31` | Year, month, day |
| `25/12/2024`, `12/25/2024` | The number above 12 is the day |
| `04.12.2023` | With periods the day comes first, as it is written in Europe |
| `3/4/2024` | Can be both. `G.dayfirst` in `kbinit.nlp` decides: 0 gives the 4th of March (United States), 1 gives the 3rd of April. The field `ambiguous` is 1 |

### What keeps other numbers out

- A date or time is not found in the middle of something longer: `192.168.1.1`, `v2.10.2014`, `$12.50`.
- The year of a date in numbers has four digits, or two with `/` and `-`. So `1.2.3` is not a date.
- Nothing is put together over a line end. *12 March* on one line and *2020 units* on the next is a date with no year.
- Without a year, the month needs a capital: *July 4*, and not *you may 5 times*.
- A number such as `2004` is a year only with a reason: a word before it (*in*, *since*, *from*, *by* ...), a year before it (*1999 to 2004*), or a line of its own. *It shipped to 2004 customers* has no year.
- The name of a time zone counts only in capitals. Many are words: `act`, `bit`, `eat`, `west`.

## The knowledge

| File in `kb/user` | Has | From |
|---|---|---|
| `en-monthsdays.dict` | Months and weekdays, with their numbers | `languages/English` in the VisualText files |
| `timezones.dict` | Time zone names, with their difference from UTC | `misc` in the VisualText files |
| `ordinals.dict` | `first` to `twentieth`, `thirtieth` | This template |

## What it leaves out

- Dates in words only (*tomorrow*, *next Friday*, *three days ago*). They need the date of the text itself.
- Week dates and day-of-year dates: `2024-W10`, `2024-070`.
- Times with no separator: `0930 hours`.
- A year of two digits with the name of a month: *Dec 12, '14*.

## Good to know

- `text3.txt` has the texts the analyzer was tested on after it was written, without changes to them. Use it the same way: write the dates you expect, then run.
- A chapter and verse such as `3:16` is found as a time. Nothing in it says otherwise.
- A date and a time next to each other are put together, also in *6.30pm on 4th July*.
- In NLP++ code, put the result of your own function in a variable before you compare with it. `if (L.day > DaysIn(L.month,L.year))` gave an error in engine 5.2.1; `L.days = DaysIn(...)` and then `if (L.day > L.days)` works.

## Extending it

- **Other ways to write a date or a time** are one more rule in `dates.nlp` or `times.nlp`, with a call to the function that checks.
- **Day first or month first** is `G.dayfirst` in `kbinit.nlp`.
- **More words before a year** go in `LoneYear`, in `datefuncs.nlp`.
- **Other languages** need their own `monthsdays` dictionary with the same attributes (`month=1`, `day=1`). The rules stay the same.
