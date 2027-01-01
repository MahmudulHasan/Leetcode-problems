# 1795. Rearrange Products Table

## Idea

Turn three price columns (`store1`, `store2`, `store3`) into rows of `(product_id, store, price)`. This is called unpivoting.

## How the code works

- Each `SELECT` handles one store column and adds the store's name as text.
- `WHERE storeX IS NOT NULL` skips products not sold there.
- `UNION` stacks the three results.

## Complexity

- **Time: O(n log n)**, because the table is scanned three times (3n), then `UNION` sorts or hashes the rows to remove duplicates.
- **Space: O(n)**, because up to 3n result rows are held while duplicates are removed.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Use **`UNION ALL`**. The three parts can never produce the same row (the store name differs and `product_id` is unique), so checking for duplicates is wasted work.
