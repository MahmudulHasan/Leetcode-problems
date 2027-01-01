# 1281. Subtract the Product and Sum of Digits of an Integer

## Idea

Find the product of the digits and the sum of the digits, then subtract.

## How the code works

1. `productOfNumber` splits the number into digits and multiplies them (starting from 1).
2. `sumOfNumber` does the same but adds them (starting from 0).
3. Return product - sum.

Example: `234` → 24 - 9 = 15.

## Complexity

- **Time: O(d)**, because the d digits are multiplied once and added once.
- **Space: O(d)**, because the digit arrays created by `split`.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

One loop with arithmetic needs **O(1)** space. `Math.abs` is not needed, as `n` is positive.

```ts
let product = 1, sum = 0;
while (n > 0) {
    const digit = n % 10;
    product *= digit;
    sum += digit;
    n = Math.floor(n / 10);
}
return product - sum;
```
