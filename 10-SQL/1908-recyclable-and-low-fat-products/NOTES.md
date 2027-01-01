# 1757. Recyclable and Low Fat Products

## Idea

Return the products that are both low fat and recyclable.

## How the code works

- `WHERE low_fats = "Y" AND recyclable = "Y"` keeps rows where both are true.
- `SELECT product_id` returns their ids.

## Complexity

- **Time: O(n)**, because without an index each row is checked once.
- **Space: O(1)**, because no extra data is kept apart from the result.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Use single quotes (`'Y'`) for text. This is standard SQL; some databases read double quotes as column names.
