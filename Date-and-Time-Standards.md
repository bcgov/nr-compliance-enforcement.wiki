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








