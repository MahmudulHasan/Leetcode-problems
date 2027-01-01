# 1603. Design Parking System

## Idea

Keep the number of free spaces for each car size.

## How the code works

1. The constructor stores the spaces for big, medium and small cars.
2. `addCar(type)` (1 = big, 2 = medium, 3 = small) lowers that counter.
3. It returns `true` if the counter is still 0 or more, meaning there was a space.

Example: 1 big space → the first `addCar(1)` is true, the second is false.

## Complexity

- **Time: O(1)**, because each `addCar` does one decrease and one comparison.
- **Space: O(1)**, because three counters, however many cars arrive.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

The counters keep going negative after the lot is full. Check before lowering, and use an array to remove the if/else:

```ts
class ParkingSystem {
    private free: number[];
    constructor(big: number, medium: number, small: number) {
        this.free = [big, medium, small];
    }
    addCar(carType: number): boolean {
        if (this.free[carType - 1] === 0) return false;
        this.free[carType - 1]--;
        return true;
    }
}
```
