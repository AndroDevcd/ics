# ics

iCalendar (RFC 5545) for [Sharp](https://github.com/AndroDevcd/Sharp): `.ics` files read and written - events,
to-dos, journal entries, alarms, free/busy, time zones - and recurrence rules expanded to the dates they name.
A port of python [icalendar](https://github.com/collective/icalendar) (the format) and of
[python-dateutil](https://github.com/dateutil/dateutil)'s `rrule` (the recurrence expansion), with their test
suites. Written entirely in Sharp, no native code.

## Install

```
hone install github.com/androdevcd/ics
```

```
import ( ics )
```

(`std.time` is imported as usual for `date`, `date_time`, `duration`.) Needs Sharp 0.8.0 or newer.

## Use

```
import ( std.io, std.time, ics )

def main() {
    cal := ics.calendar {
        event {
            title("Standup"); starts(date_time.of(2026, 1, 5, 9, 0)); lasts(minutes(15)); location("Room 2");
            repeats(weekly).on(monday, wednesday, friday).until(date.of(2026, 6, 30));
            alarm(minutes_before(10));
        };
        todo { title("Renew domain"); due(date.of(2026, 3, 1)); };
    };
    text := cal.write();                                   // the .ics text, CRLF line ends, lines folded at 75 octets
    cal.save(new file("team.ics"));

    again := ics.parse(text);                              // or ics.load(new file("team.ics"))
    foreach(e in again.events()) {
        println(e.title() + " " + e.starts().to_string());  // Standup 2026-01-05T09:00:00
        foreach(at in e.occurrences(date.of(2026, 1, 1), date.of(2026, 1, 16))) {
            println("  " + at.to_string());                // 2026-01-05T09:00:00, 01-07, 01-09, 01-12, 01-14, 01-16
        }
    }
    raw := again.events().at(0).property("X-APPLE-TRAVEL-ADVISORY");   // any other property as text, null when missing
    println("travel advisory: " + (raw ?: "none"));

    // a zoned event: the TZID is answered by std.time's database, or by the file's VTIMEZONE
    vienna := ics.parse("BEGIN:VCALENDAR\r\nBEGIN:VEVENT\r\nDTSTART;TZID=Europe/Vienna:20260105T090000\r\nSUMMARY:Lunch\r\nEND:VEVENT\r\nEND:VCALENDAR\r\n");
    first := vienna.events().at(0);
    println(first.starts().to_string() + " is " + vienna.instant_of(first.starts()).to_string() + " (" + vienna.zone_origin("Europe/Vienna") + ")");

    // a rule on its own
    rule := recurrence.parse("FREQ=MONTHLY;BYDAY=-1FR;COUNT=3");
    foreach(at in rule.occurrences(ics_time.parse("20260101T180000"), 10)) { println(at.to_string()); }
}
```

```
Standup 2026-01-05T09:00:00
  2026-01-05T09:00:00
  2026-01-07T09:00:00
  ...
travel advisory: none
2026-01-05T09:00:00[Europe/Vienna] is 2026-01-05T08:00:00Z (database)
2026-01-30T18:00:00
2026-02-27T18:00:00
2026-03-27T18:00:00
```

The words inside the blocks (`event`, `todo`, `journal`, `timezone`, `title`, `description`, `location`, `uid`, `starts`,
`ends`, `lasts`, `due`, `repeats`, `also_on`, `exclude`, `alarm`, `attendee`, `organizer`, `category`, `status`, `url`,
`priority`, `property`) act on the component whose block is open, the way a guikit screen is written; `weekly`,
`monday`, `minutes(15)`, `minutes_before(10)` are plain values. Chained settings return the object (`: self`), and
`repeats(weekly)` returns the rule so its parts chain onto it: `.on(...)`, `.every(2)`, `.times(10)`, `.until(...)`,
`.by_month(...)`, `.by_month_day(...)`, `.by_position(-1)`, `.week_starts(sunday)`.

The same calendar can be built from the classes alone:

```
e := new event().title("Lunch").starts(zoned_date_time.of(date_time.of(2026, 1, 5, 12, 0), zone_id.of("Europe/Vienna")));
e.lasts(duration.of_hours(1));
e.repeats(frequency.daily).times(3);
e.exclude(ics_time.of_zone(date_time.of(2026, 1, 6, 12, 0), "Europe/Vienna"));
cal := new ics_calendar();
cal.add(e);
```

What comes out of a file:

| | |
|---|---|
| `cal.events()`, `cal.todos()`, `cal.journals()`, `cal.free_busies()`, `cal.timezones()` | the components by kind; `cal.children` has them all, also the unknown ones (`X-...`, `VAVAILABILITY`) |
| `e.title()`, `e.description()`, `e.location()`, `e.uid()`, `e.status()`, `e.categories()`, `e.attendees()`, `e.organizer()` | the texts ("" when missing) |
| `e.starts()`, `e.ends()`, `e.lasts()`, `t.due()`, `e.stamp()`, `e.created()` | the times, as `ics_time` values |
| `e.occurrences(from, to)`, `e.occurrences(limit)` | the expansion: DTSTART, RRULE and RDATE joined, EXDATE taken out, in order |
| `e.rules()`, `e.extra_dates()`, `e.excluded_dates()`, `e.alarms()` | the parts of the recurrence and the VALARMs |
| `e.property("X-NAME")`, `e.find("ATTENDEE")`, `e.all("ATTENDEE")`, `e.properties` | any property: as text, as a `property` with its parameters, all of them |
| `cal.zone(tzid)`, `cal.zone_origin(tzid)`, `cal.instant_of(at)` | the rules behind a TZID and where they come from |

An `ics_time` is a DATE or DATE-TIME as the file has it: a whole day (`is_date()`), a floating wall clock time, UTC
(`is_utc()`) or a wall clock time in a named zone (`zone()`). `date_time()` gives the std.time fields, `to_instant(..)`
the moment on the time line through a zone's rules, `to_string()` the ISO form (`2026-01-05T09:00:00[Europe/Vienna]`).

**Time zones.** A TZID is looked up in std.time's bundled IANA database first - IANA names, Windows names ("Eastern
Standard Time") and vendor-prefixed names (`/mozilla.org/.../Europe/Vienna`) - and when the database does not know the
name, the file's VTIMEZONE with that TZID is expanded into its transitions (RRULE, RDATE, UNTIL honoured). `zone_origin`
answers `"database"`, `"file"` or `"unknown"`. Occurrences of a zoned event are computed on its wall clock, as the RFC
asks, so a weekly 09:00 stays 09:00 across a daylight saving change; an EXDATE or UNTIL given in UTC is moved to that
clock first.

**Recurrence** (`recurrence`, `recurrence_set`) is python-dateutil's algorithm, mask by mask: FREQ from SECONDLY to
YEARLY, INTERVAL, COUNT, UNTIL, BYSECOND, BYMINUTE, BYHOUR, BYDAY with ordinals (`-1FR`), BYMONTHDAY, BYYEARDAY, BYWEEKNO,
BYMONTH, BYSETPOS, WKST; a rule that can never occur (`FREQ=HOURLY;INTERVAL=4;BYHOUR=7,11,15,19` from 09:00) is refused,
an instance on a day that does not exist (30 February) is skipped. A rule is written back in the RFC's order of parts;
parts the RFC does not have (`RSCALE`, `SKIP`, `X-...`) are kept as text. `recurrence_set.parse(text)` reads
`DTSTART` / `RRULE` / `RDATE` / `EXRULE` / `EXDATE` lines the way dateutil's `rrulestr` does.

**The format.** Content lines are unfolded (CRLF or LF, a space or tab continues, a BOM is skipped) and folded at 75
octets without splitting a UTF-8 character or an escape; names in any case; blanks around `;` and `=` forgiven;
parameter values quoted with `\"` inside or with RFC 6868 escapes (`^'`, `^n`, `^^`); TEXT escapes (`\,` `\;` `\\` `\n`);
every value type of the RFC (DATE, DATE-TIME, DURATION, PERIOD, TEXT, INTEGER, FLOAT, BOOLEAN, URI, CAL-ADDRESS, RECUR,
UTC-OFFSET, TIME). Writing keeps the order of the properties and sorts the parameters of each line; `write(true)` sorts
the properties too, as icalendar does. A line inside an event, to-do, journal or free/busy that cannot be read is kept
in the component's `errors` and the rest is read (icalendar's tolerant mode); a broken line elsewhere, an END without
its BEGIN or a BEGIN never ended throws an `ics_exception` with the line.

Errors are `ics_exception`s (a `parse_exception`).

## Tests

```
sharpc -P <this folder> -tests -run
```

125 tests in the groups `ics.lines`, `ics.values`, `ics.recurrence` and `ics.components`. Among them:

- `ics.recurrence.dateutil` runs the 262 cases of python-dateutil's `test_rrule.py` that are rule expansions
  (`tests/data/rrule_cases.txt`, written from the Python file by a converter; every case by its name), and the
  Python-only cases (`between`, `before`, `after`, `count`, `contains`, sets with several starts, TZIDs) are ported
  by hand; the examples of RFC 5545 section 3.8.5.3 are checked one by one.
- `ics.components.calendars` reads 46 of icalendar's test calendars (`tests/data/calendars`), checks what they say and
  that each survives parse, write and parse again unchanged.
- `ics.lines` and `ics.values` are icalendar's `test_icalendar.py` and `test_unit.py` rows.

Not ported from dateutil: the 21 `BYEASTER` cases (a dateutil extension that is not in RFC 5545), the `testToStr*`
round trips of Python's `str(rrule)` (the Sharp rule writes itself in the RFC's order instead, tested on its own),
the caching and pickling tests (there is no cache).

## What is not here

- **RSCALE and SKIP** (RFC 7529, non-Gregorian calendars) are read and written as text but not used in the
  expansion; an RRULE with `RSCALE=HEBREW` expands as if Gregorian.
- **BYEASTER**, dateutil's own extension, is not expanded (kept as text).
- **jCal and xCal** (RFC 7265, RFC 6321), vCard properties (`ADR`, `N`, `ORG`), the RFC 7986 property classes
  (`IMAGE`, `CONFERENCE`, `COLOR`), RFC 9253 links: the properties are read and written as text like any other, there
  are no typed readers for them.
- **Binary attachments** (`ATTACH;ENCODING=BASE64`) are kept as text; nothing decodes them.
- **No validation** of what the RFC requires of a component (that a VEVENT has a UID and a DTSTAMP, that COUNT and
  UNTIL do not come together) - what is written is what you put in; `ics_calendar` gives a calendar VERSION and
  PRODID, nothing else is added.
- **The expansion walks from the start**: asking for the occurrences of 2040 of a rule that starts in 1997 visits
  every period in between (as dateutil does). A set that never ends is cut by the window you ask for; `count()`
  gives up after a million.
- **Time zones** come from std.time's snapshot of the IANA database or from the file; a TZID known to neither is
  read as UTC in `to_instant`. A VTIMEZONE's observances are expanded to 2037 at least and further when asked.
- **Comparison of occurrences** is by wall clock: an EXDATE in another zone than the DTSTART is converted when both
  zones are known, else compared as written.
- Everything else of python icalendar that is about Python (the dict interface, `decoded()`, `errors` of value types,
  the lazy calendar, the CLI) has no counterpart.

## License

Apache 2.0, see LICENSE.

The port carries the notices of its sources (NOTICE): python icalendar, Copyright (c) 2012-2013 Plone Foundation, BSD
2-clause; python-dateutil, Copyright (c) 2003-2011 Gustavo Niemeyer and 2015- Paul Ganssle and the dateutil
contributors, BSD 3-clause and Apache 2.0. The test data in `tests/data` comes from both; their license texts are beside
it.
