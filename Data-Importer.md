# Class: DataImporter

## Data file assumptions

- Line 0 will always contain the meter_id and no other number.
- Line 8 starts data

## Database design

Generally speaking, it's more efficient to store the row data in the order you want to read it. As is, parsing the data file for a single meter is slow, and adding more files will only compound the issue.

To try and compensate, and indexes created on the `meter_read` table will be sorted by `read_date`. This will keep a faster insert time, while maintaining the needed sort.

