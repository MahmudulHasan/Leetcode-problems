# 1795. Rearrange Products Table

## Idea

Turn three price columns (`store1`, `store2`, `store3`) into rows of `(product_id, store, price)`. This is called unpivoting.

## How the code works

- Each `SELECT` handles one store column and adds the store's name as text.
- `WHERE storeX IS NOT NULL` skips products not sold there.
- `UNION` stacks the three results.

## Complexity

- **Time:** The table is read three times (O(3n)), and `UNION` also removes duplicates, so about **O(n log n)** in total.
- **Space:** **O(n)**.

## What can be better

Use **`UNION ALL`**. The three parts can never produce the same row (the store name differs and `product_id` is unique), so checking for duplicates is wasted work.
