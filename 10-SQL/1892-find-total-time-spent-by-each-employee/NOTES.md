# 1741. Find Total Time Spent by Each Employee

## Idea

For each employee and day, add up the minutes of all their visits.

## How the code works

There is **no solution file** in this folder yet. A solution looks like this:

```sql
SELECT event_day AS day, emp_id, SUM(out_time - in_time) AS total_time
FROM Employees
GROUP BY event_day, emp_id;
```

- `out_time - in_time` is the length of one visit.
- `GROUP BY event_day, emp_id` collects each employee's visits per day.
- `SUM` adds them.

## Complexity

- **Time: O(n log n)**, because the n rows are grouped, usually by sorting; with a suitable index it can be O(n).
- **Space: O(n)**, because working memory for grouping.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Add the solution file to this folder.
