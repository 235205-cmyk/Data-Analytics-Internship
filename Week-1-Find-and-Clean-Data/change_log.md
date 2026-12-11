# Change Log: Netflix Titles Cleaning (Week 1)

**Before:** 8,807 rows x 12 columns
**After:** 8,807 rows x 14 columns (added `duration_num` and `duration_unit`)

| # | Column | Issue found | Action taken | Rows affected |
|---|---|---|---|---|
| 1 | All | Duplicate rows | Checked for duplicates (full row and show_id); none found | 0 |
| 2 | duration, rating | Duration (e.g. "74 min") was typed in the rating column and duration was blank | Moved the value into `duration` | 3 |
| 3 | title | Extra space at the end of a title ("Consequences ") | Trimmed spaces | 1 |
| 4 | date_added | Extra space at the start of the date text | Trimmed spaces | 88 |
| 5 | cast | Double spaces between names | Replaced with a single space | 7 |
| 6 | country | Stray leading/trailing commas (e.g. ", France") | Removed the extra commas | 7 |
| 7 | date_added | Dates stored as text ("September 25, 2021") | Converted to one format, `YYYY-MM-DD` | 8,797 |
| 8 | date_added | Blank dates | Left blank on purpose, since the real date is unknown and should not be guessed | 10 |
| 9 | director | Blank cells | Filled with "Unknown" | 2,634 |
| 10 | cast | Blank cells | Filled with "Unknown" | 825 |
| 11 | country | Blank cells | Filled with "Unknown" | 831 |
| 12 | rating | Blank cells (4 originally + 3 created by fix #2) | Filled with "Not Rated" | 7 |
| 13 | duration | Number and unit mixed in one text cell ("90 min", "2 Seasons") | Added `duration_num` (number only) and `duration_unit` (min / Seasons); original `duration` column kept | 8,807 |
| 14 | duration_unit | "Season" and "Seasons" used as two different units | Standardised to "Seasons" | 1,793 |

## Notes
- `release_year` was already a clean 4-digit number, so no change was needed.
- `type` had only two values (Movie, TV Show), so no spelling fixes were needed.
- Rating labels "NR" and "UR" already existed in the data. They were left as they are, and only blank ratings were set to "Not Rated".
