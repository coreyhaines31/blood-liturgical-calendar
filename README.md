# blood-liturgical-calendar

Blood library that computes Western church-year dates and seasons for a given year.

`churchyear` computes Easter, the movable and principal fixed celebrations, the seasons, the liturgical colors, and the Sunday (A, B, C) and weekday (I, II) lectionary cycles for any year from 1583 to 9999. It also describes a single date: its season, the name of its Sunday or weekday (for example "Third Sunday of Advent"), its week and its color. Everything is computed with integer arithmetic. The library bundles no tables or data files, makes no network calls, and works only with dates. It contains no Bible text and no readings.

It has two parts:

- a **library** (package `churchyear`, in the repository root) that other Blood code can depend on. It needs no host capabilities (`caps: []`).
- a **command**, `churchyear` (package `churchyear.cli`, in `cli/`), with text and `--json` output.

> **Blood is pre-alpha.** [Blood](https://github.com/anomalyco/blood) is Anomaly's systems language and has no backward compatibility before 1.0. This library was built and tested with **Blood 0.0.24**, the version pinned in `workspace.blood`.

## Build

You need Blood 0.0.24 and Clang 16 or later on Linux x86-64-v3, Linux arm64, or macOS 15+ arm64.

```sh
ver=0.0.24
curl -fsSLO "https://raw.githubusercontent.com/anomalyco/blood/v$ver/tools/install/install.sh"
sh install.sh --version "$ver"
export PATH="$HOME/.blood/bin:$PATH"

blood pkg fetch
blood check
blood test
blood build churchyear.cli.main -o churchyear
```

The repository is a Blood workspace with two members, `.` (the library) and `cli` (the command). Blood only accepts a `toolchain` pin at the root of a workspace, so the pin is `toolchain: "0.0.24"` in `workspace.blood`, not in `package.blood`. Running `blood build` inside `cli/` also works, because that package names its entry.

## Run the command

```text
churchyear [--json] <year>
churchyear [--json] --date <YYYY-MM-DD>
```

```sh
churchyear 2026                     # the 2026 calendar: Easter, celebrations, seasons, cycles
churchyear --date 2026-12-25        # what the church year says about one date
churchyear --json 2027              # the 2027 calendar as JSON
churchyear --json --date 2026-12-13
churchyear 2026-12-13               # a bare YYYY-MM-DD argument works too
churchyear --help
```

```text
$ churchyear --date 2026-12-13
2026-12-13 (Sunday)
  Name:     Third Sunday of Advent
  Season:   Advent
  Week:     3
  Color:    violet (or rose)
  Year:     liturgical year 2027, Sunday cycle B, weekday cycle I
```

`churchyear --json --date` prints `date`, `weekday`, `season` (a key such as `ordinary_time`), `season_name`, `name`, `celebration` (a key such as `easter`, or `null`), `week` (or `null`), `color`, `alt_color`, `liturgical_year`, `sunday_cycle` and `weekday_cycle`. `churchyear --json <year>` prints `easter`, `orthodox_easter`, the cycles, a `celebrations` list (`key`, `name`, `date`, `weekday`, `color`) and a `seasons` list (`season`, `name`, `start`, `end`, `color`). A color is `null` where no single color applies.

The command exits with status 0 on success, 1 for a date or year that does not exist or is out of range (such as `2026-02-29` or `1582`), and 2 for a usage error such as an unknown option.

## Use the library

Add the package as a dependency, for example from a Git tag or commit:

```blood
Package {
    name: "myapp"
    toolchain: "0.0.24"
    entry: "myapp.main"
    deps: [
        Dep { name: "churchyear", source: .Git { url: "https://github.com/coreyhaines31/blood-liturgical-calendar.git", rev: "<commit SHA>" }, caps: [] }
    ]
}
```

Then run `blood pkg lock` and call it by its qualified names:

```blood
namespace myapp

pub fn main() -> u8 {
    provide { std.sys.Host } {
        try {
            let easter = churchyear.easter(2026)?                       // 2026-04-05
            let advent = churchyear.advent_sunday(2026)?                // 2026-11-29
            let day = churchyear.describe(churchyear.parse_date("2026-12-13")?)?
            // day.name == "Third Sunday of Advent", day.season == .Advent,
            // day.color == .Some(.Violet), day.alt_color == .Some(.Rose), day.sunday_cycle == "B"
            std.sys.Stdio.write_out("${easter.iso()} ${advent.iso()} ${day.name}\n")?
            0
        } catch {
            churchyear.BadDate { message } => { std.sys.Stdio.eprintln(message); 1 },
            _ => 1,
        }
    }
}
```

The main entry points:

| Function | Returns |
|---|---|
| `easter(year)`, `orthodox_easter(year)`, `julian_easter(year)` | Western Easter; Orthodox Easter as a Gregorian date; Orthodox Easter as a Julian date |
| `ash_wednesday`, `palm_sunday`, `maundy_thursday`, `good_friday`, `holy_saturday`, `ascension`, `pentecost`, `trinity_sunday` | The days counted from Easter (−46, −7, −3, −2, −1, +39, +49, +56) |
| `advent_sunday`, `christ_the_king`, `christmas`, `holy_family`, `epiphany`, `baptism_of_the_lord` | The fixed and Sunday-anchored celebrations |
| `celebrations(year)`, `seasons(year)`, `church_year(year)` | A year's celebrations, its seasons from January 1 to December 31, or both together with the cycles |
| `season_of(date)`, `describe(date)`, `liturgical_year(date)` | A date's season; its full `Day` description; the liturgical year it belongs to |
| `sunday_cycle(ly)`, `weekday_cycle(ly)` | `"A"`, `"B"` or `"C"`; `"I"` or `"II"` |
| `year_report(year)`, `day_report(date)` | JSON-ready structs for `std.json.encode` |
| `Date.new`, `parse_date`, `parse_year`, `is_leap_year`, `Date.plus`, `Date.minus`, `Date.weekday`, `Date.iso` | Gregorian date helpers |

Functions that take a year or date fail with `churchyear.BadDate { message }` for a year outside 1583 to 9999 or a date that does not exist.

## Conventions

Calendars differ between traditions. This library follows the **post-1969 Roman Rite (General Roman Calendar)**. For the dates it computes, the Revised Common Lectionary used by many Anglican, Lutheran and other Protestant churches follows the same pattern. Where traditions differ, the Roman choice is used:

- **Western Easter** uses the Anonymous Gregorian algorithm as given by Meeus ("Astronomical Algorithms", 1991), after Jones and Butcher (1876).
- **Advent Sunday** is the fourth Sunday before Christmas Day. That is always the Sunday nearest St Andrew's Day (November 30), between November 27 and December 3.
- **Epiphany** is kept on January 6. It is not moved to a Sunday, as some national conferences move it.
- **The Baptism of the Lord** is the first Sunday after January 6 (January 7 to 13), and it closes Christmastide. Some churches that keep Epiphany on a Sunday move the Baptism to the Monday after; this library does not.
- **The Ascension** is on Thursday, 39 days after Easter, not moved to the following Sunday.
- **Seasons:** Advent runs from Advent Sunday to December 24. Christmastide runs from December 25 to the Baptism of the Lord. Lent runs from Ash Wednesday to the Wednesday of Holy Week. The Paschal Triduum covers Maundy Thursday to Holy Saturday. Eastertide runs from Easter Sunday through Pentecost. Ordinary Time covers the rest of the year. The Easter Vigil, on the evening of Holy Saturday, is not modelled separately.
- **Weeks:** Ordinary Time is numbered the Roman way, so its last week before Advent is always the 34th. After Pentecost, the weeks resume at whatever number makes that true, and some numbers are skipped. The days from Ash Wednesday to the following Saturday are "after Ash Wednesday" (week 0). Palm Sunday week is "Holy Week", the week after Easter Sunday is "in the Octave of Easter", and Pentecost carries no week number.
- **Colors** follow the Roman Missal's General Instruction (no. 346). Advent and Lent are violet, Christmastide and Eastertide white, and Ordinary Time green. Palm Sunday, Good Friday and Pentecost are red. Ash Wednesday is violet, and Maundy Thursday, Easter, Ascension, Trinity Sunday, Christ the King and the Christmas feasts are white. Rose is given as a permitted alternative (`alt_color`) on the Third Sunday of Advent and the Fourth Sunday of Lent. The Triduum as a season and Holy Saturday as a day have no single color (`null`). Other traditions use other colors (for example blue for Advent, or purple instead of violet), so treat these as the Roman defaults.
- **Lectionary cycles:** a liturgical year starts on Advent Sunday and is named for the calendar year it ends in. The Sunday cycle is A when that year divided by 3 leaves remainder 1, B for 2, and C for 0, so 2026 is A and 2027 is B. The Roman weekday cycle is I in odd years and II in even years. The Revised Common Lectionary uses the same Sunday letters.
- **Celebrations included:** Mary, Mother of God (January 1), Epiphany, the Baptism of the Lord, Ash Wednesday, Palm Sunday, Maundy Thursday, Good Friday, Holy Saturday, Easter, Ascension, Pentecost, Trinity Sunday, Christ the King, Advent Sunday, Christmas Day and the Holy Family. The Holy Family falls on the Sunday between December 26 and 31, or on December 30 when Christmas Day is a Sunday.

### Eastern Orthodox dates

**Only Orthodox Easter is included.** `orthodox_easter(year)` computes Pascha with Meeus's Julian algorithm and converts it to the Gregorian calendar through day counts. For example, it gives 2026-04-12 and 2027-05-02. The library does not compute the rest of the Orthodox calendar: no Orthodox seasons, fasts, feasts, colors or week names.

## Limits of v1

- Years 1583 to 9999 only, in the proleptic Gregorian calendar. Earlier years used the Julian calendar in the West and are refused.
- One calendar convention (Roman Rite, shared by the Revised Common Lectionary for these dates). It has no options for Epiphany or Ascension on Sunday, or for Anglican or Lutheran names such as "Sundays after Trinity" or "Sundays after Epiphany".
- No saints' days, other fixed feasts, or transfers when a feast collides with a Sunday or with Holy Week. For example, the Annunciation and St Joseph are not included. Only the celebrations listed above name a day.
- No readings. For appointed readings by date, see [blood-lectionary](https://github.com/coreyhaines31/blood-lectionary).
- English names only.

## Tests

`blood test` runs 27 local tests with no network access. They check:

- the known Easter dates 2024-03-31, 2025-04-20, 2026-04-05, 2027-03-28 and 2038-04-25, plus other years and both range ends, and that every Easter from 1583 to 9999 is a Sunday between March 22 and April 25
- Orthodox Easter for known years
- Advent Sunday (2026-11-29, and its earliest and latest dates), and that every year's Advent Sunday is within three days of November 30
- Ash Wednesday and Pentecost, including Ash Wednesday counted back over a leap day
- season boundaries, and that each year's seasons cover January 1 to December 31 without gaps
- day names, weeks, colors and cycles
- leap years, including 1900, 2000 and 2100
- invalid dates, years and command-line arguments, with their exit statuses

The movable dates for every year from 1583 to 9999 were also compared against python-dateutil's Easter functions while this was built. That check is not part of the test suite.

## Data source and license

This library bundles **no data**: every date is computed by the algorithms named above, so there is no third-party data license to record. It contains no calendar tables, no lectionary tables, and no Bible text. The code is MIT licensed; see [LICENSE](LICENSE).

## Related

[Scholion Bible](https://scholionbible.com) is a free study Bible.

## Other Blood church libraries

- [blood-versification](https://github.com/coreyhaines31/blood-versification): a versification mapper that converts Bible references between numbering systems
- [blood-cross-references](https://github.com/coreyhaines31/blood-cross-references): looks up public-domain Treasury of Scripture Knowledge cross references for a verse
- [blood-strongs](https://github.com/coreyhaines31/blood-strongs): looks up public-domain Strong's Hebrew and Greek dictionary entries by number
- [blood-lectionary](https://github.com/coreyhaines31/blood-lectionary): returns the appointed readings for a date from the 1871 revision of the 1662 Book of Common Prayer Table of Lessons, as references
