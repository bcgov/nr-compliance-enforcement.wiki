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

All of these live in `common/methods.tsx`. The correct method to use depends on the **column type the value came from**, not on how the value looks — GraphQL serializes `DATE` and `timestamp` columns identically, so the string alone won't tell you.  

As an example: 
* a user selects 7/24/2026 from a date picker.  
* If it stored in a date column it is stored as 7/24/2026 but comes through the API as 7/24/2026 00:00:00
* If it stored in a timestamp column it is stored as 7/24/2026 but comes through the API as 7/24/2026 07:00:00 or 7/24/2026 06:00:00 depending on the timezone of the user.

| Method | What it does | When to use it |
| --- | --- | --- |
| `formatDateColumnAsDate(value, whenAbsent?)` | Takes the date portion of the stored value literally and returns it as `yyyy-MM-dd`. **No timezone conversion** — the value never shifts. | Displaying a value from a `DATE` column (e.g. date of birth). The `T00:00:00.000Z` suffix on these is a serialization artifact and must be ignored. |
| `formatTimestampAsLocalDate(value, includeRelative?)` | Parses a UTC timestamp and returns the **local** date as `yyyy-MM-dd`. Optionally appends a relative suffix, e.g. `2026-07-01 (3 months ago)`. | Displaying the date part of a genuine `timestamp` column — a moment in time such as complaint created/updated. |
| `formatTimestampAsLocalTime(value)` | Parses a UTC timestamp and returns the **local** time as `HH:mm`. | Displaying the time part of a genuine `timestamp` column.  For example in party history where entries are grouped by date. |
| `formatTimestampAsLocalDateTime(value)` | Parses a UTC timestamp and returns the **local** date and time as `yyyy-MM-dd HH:mm:ss`. | Displaying both parts of a genuine `timestamp` column.  For example in the complaint header. |
| `formatDateObjectAsLocalTime(date)` | Reads local hours and minutes off a JS `Date` already in hand and returns `HH:mm`. | Deriving a time string from a `Date` you already hold — typically form state or a picker value. Not for stored column values. |
| `parseUTCDateTimeToLocal(date, time)` | Reassembles separate stored date and time values into a single local JS `Date`. The date portion is taken literally; the time portion is treated as UTC and converted. Returns `null` when no date is supplied. | **Read side.** Loading a record whose date and time are stored in separate columns into a form or date picker. |
| `parseLocalDateTimeToUTC(date, time)` | The inverse: takes a local JS `Date` plus an `HH:mm` string and returns `{ utcDate, utcTime }` for storage. Returns a null `utcTime` when no time is supplied. | **Write side.** Saving a form or picker value back to separate date and time columns. |

### Choosing between `formatDateColumnAsDate` and `formatTimestampAsLocalDate`

These two are the easiest pair to get wrong, and choosing wrong produces a plausible-looking date that is off by one day for some users — with nothing to flag it.

Use `formatDateColumnAsDate` when the value represents a **calendar date**: a day on a calendar, with no meaningful time of day. Use `formatTimestampAsLocalDate` when it represents a **moment in time** that happens to be displayed as a date.

Be aware that a calendar date stored in a `timestamp` column is already vulnerable. A date picked as local midnight is stored as an early-morning UTC time (`07:00Z` from Pacific, `06:00Z` from Mountain), and any viewer in a zone further west reads that back as the previous day. BC spans both Pacific and Mountain time, so this is a live concern: a date entered in the Peace region and viewed on the coast can display a day early. Where this occurs, the column should be migrated to `DATE`; until then, `formatDateColumnAsDate` on the read side is the mitigation.

### Before adding a new date helper

The set above is intended to cover every date and time case in the application. If none of them fits, raise it rather than adding a helper — a near-duplicate with a similar name is what makes the correct choice hard to identify at the call site.






