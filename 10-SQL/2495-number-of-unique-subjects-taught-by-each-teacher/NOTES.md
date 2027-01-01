# 2356. Number of Unique Subjects Taught by Each Teacher

## Idea

Count the different subjects per teacher. The same subject taught in several departments counts once.

## How the code works

- `GROUP BY teacher_id` makes one group per teacher.
- `COUNT(DISTINCT subject_id)` counts each subject once.

## Complexity

- **Time: O(n log n)**, because grouping by teacher and removing repeated subjects usually needs sorting.
- **Space: O(n)**, because working memory for grouping.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

The query is fine. An index on `(teacher_id, subject_id)` would let the database skip the sorting.
