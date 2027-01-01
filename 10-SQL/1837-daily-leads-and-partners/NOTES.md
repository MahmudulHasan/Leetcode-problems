# 1693. Daily Leads and Partners

## Idea

For each date and car make, count the different leads and the different partners.

## How the code works

- `GROUP BY date_id, make_name` makes one group per date and make.
- `COUNT(DISTINCT lead_id)` counts each lead once in the group.
- `COUNT(DISTINCT partner_id)` does the same for partners.

## Complexity

- **Time: O(n log n)**, because rows are grouped and duplicates removed, which databases usually do by sorting or hashing (hashing can be near O(n)).
- **Space: O(n)**, because the database may hold all rows while grouping.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

The query is fine. An index on `(date_id, make_name)` can speed up grouping on large tables.
