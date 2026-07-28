# Overview and Context

* The province has multiple time zones
* There are multiple scenarios when handling dates and times that need to be considered
  * User enters a standalone date (e.g. Outcome date, Assessment date)
  * User enters a date with a time (e.g. Incident date/time, Discovery date/time)
  * System enters a date with a time (e.g. Created/Updated timestamps)
* Dates are a key field for both monthly reports and for list filters

## Standalone dates

* Must be stored in postgres in a column with type date.
* Must be suffixed _date in the database.
* Should use DateTime custom scalar for GQL.
* Should be able to be stored and displayed to the user without requiring special conversion.

Note: These dates are up to the discretion of the officer.   For example if outcome is recorded at 12:15 am Mountain Time on the night of July 1st the date would be recorded as July 1st by the officer even though in parts of BC at that exact moment it was still June 30th.

The implication of this is that this record would be EXCLUDED from a Province wide Report for the month of June. 

## Dates with times

* Must be stored in two separate columns in postgres.
* Must be of postgres type date and time respectively.
* Could also include the UTC offset if that level of specificity is required.
* Must should be suffixed _utc_date, _utc_time and _utc_offset respectively.
* Must use DateTime custom scalar for GQL.
* Must be converted to UTC before storage.
* Must be displayed in the users local timezone.
* Could use the offset if filtering or reporting at the date level


Note: If reporting is required on any of these fields, consider also storing the offset in order to allow reports to accurately place the date within a constrained boundary depending on the accuracy required of the reporting.

## System generated dates and times

* Must be stored stored in postgres in a column of type timestamp
* Must be suffixed _utc_timestamp
* Must use DateTime custom scalar for GQL.
* Must be converted to UTC before storage.
* Must be displayed in the user's local timezone

## Date and time utilities

Located in `common/date-utils`. Which function is correct depends on the **column type the value came from** — a `DATE`, `timestamp`, and split `DATE`+`TIME` column all serialize to nearly identical strings, so the value alone won't tell you. Check the schema, not the string.

The model is two stages: **parse** a stored value into a local `Date`, then **format** that `Date` for display. All the timezone logic lives in the parse step; formatting never converts timezones.

### Parsing (stored value → local `Date`)

| Column type | Call | Notes |
| --- | --- | --- |
| `timestamp` | `parseUTCTimestampToLocal(value)` | Single value holds date + time. |
| split `DATE` + `TIME` | `parseUTCDateToLocal(dateCol, timeCol)` | Both DATE and TIME columns are needed to resolve time zones correctly. |
| `DATE` | `parseUTCDateToLocal(dateValue, null)` | Date taken literally — never shifts. |

Do **not** call `parseUTCDateToLocal(value)` with a single argument on a `timestamp` — it treats the value as date-only, drops the time, and shifts the day west of UTC. Use `parseUTCTimestampToLocal` for those.

### Formatting (local `Date` → display string)

`formatDateObjectAsString(date, { format, whenAbsent, includeRelative })`

- `format`: `"date"` → `2026-07-01`, `"time"` → `13:05`, `"dateTime"` → `2026-07-01 13:05:00`. Defaults to `"date"`.
- `whenAbsent`: returned for a missing or invalid input. Defaults to `""`.
- `includeRelative`: appends the relative time to today e.g. `(3 months ago)`.

Only pass a `Date` (from one of the parse functions). Passing a stored string returns `whenAbsent`.

### Writing (local `Date` → stored values)

`parseLocalDateTimeToUTC(date, time)` returns `{ utcDate, utcTime }`, the inverse of `parseUTCDateTimeToLocal`. When a time is given, both come from one UTC instant so they can't disagree across UTC midnight.

Three storage conventions for split date/time fields:
- **Date-only** — store a literal calendar date (`format: "date"`), null time.
- **System Generated** — store both fields derived from the same UTC instant, stored in a timestamp column.
- **Locally Timed** — store both fields derived from the same UTC instant, stored in separate date and time columns.

### Common bug

A calendar date (DOB, incident date) run through instant-conversion shifts by a day for viewers west of where it was entered. BC spans Pacific and Mountain, so a date entered in the Peace region can display a day early on the coast. Keep calendar dates on the literal path; never round-trip them through `.toISOString()`.

### Before adding a date helper

These functions are meant to cover every case. If none fits, raise it rather than writing a near-duplicate — a similarly-named helper is what makes the right choice hard to find at the call site.








