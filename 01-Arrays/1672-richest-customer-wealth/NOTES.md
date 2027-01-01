# 1672. Richest Customer Wealth

## Idea

Each row is one customer and each number is money in one bank. Add up every row and keep the biggest total.

## How the code works

1. The outer loop goes through customers.
2. The inner loop adds that customer's accounts into `customerWealth`.
3. If it beats `richestCustomerWealth`, save it.

Example: `[[1,2,3],[3,2,1]]` → totals 6 and 6 → answer 6.

## Complexity

- **Time:** **O(m × n)** for m customers and n banks. Every number must be read once.
- **Space:** **O(1)**.

## What can be better

Optimal. A shorter form:

```ts
return Math.max(...accounts.map(a => a.reduce((sum, v) => sum + v, 0)));
```

(This uses O(m) extra space for the totals.)
