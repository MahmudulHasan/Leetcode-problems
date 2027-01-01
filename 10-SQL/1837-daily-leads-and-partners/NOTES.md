# 1693. Daily Leads and Partners

## Idea

For each date and car make, count the different leads and the different partners.

## How the code works

- `GROUP BY date_id, make_name` makes one group per date and make.
- `COUNT(DISTINCT lead_id)` counts each lead once in the group.
- `COUNT(DISTINCT partner_id)` does the same for partners.

## Complexity

- **Time:** About **O(n log n)**: rows must be grouped and de-duplicated. The real cost depends on the database's plan and indexes.
- **Space:** Up to **O(n)** for grouping.

## What can be better

The query is fine. An index on `(date_id, make_name)` can speed up grouping on large tables.
