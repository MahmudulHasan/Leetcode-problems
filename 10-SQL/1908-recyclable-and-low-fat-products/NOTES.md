# 1757. Recyclable and Low Fat Products

## Idea

Return the products that are both low fat and recyclable.

## How the code works

- `WHERE low_fats = "Y" AND recyclable = "Y"` keeps rows where both are true.
- `SELECT product_id` returns their ids.

## Complexity

- **Time:** **O(n)** without an index.
- **Space:** **O(1)** extra, apart from the result.

## What can be better

Use single quotes (`'Y'`) for text. This is standard SQL; some databases read double quotes as column names.
