# 21. Merge Two Sorted Lists

## Idea

Like merging two sorted piles of cards: always take the smaller front card.

## How the code works

1. If one list is empty, return the other.
2. Create a dummy first node, so there is no special case for the head. `listTail` is the end of the result.
3. While both lists have nodes, link the smaller one to the tail and advance that list.
4. Link whatever is left over.
5. Return `mergedList.next`, skipping the dummy.

Example: `1→2→4` and `1→3→4` → `1→1→2→3→4→4`.

## Complexity

- **Time: O(n + m)**, because every loop step attaches one node, and there are n+m nodes.
- **Space: O(1)**, because existing nodes are re-linked; only one dummy node is created.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Already optimal. A recursive version is shorter, but uses O(n+m) call-stack space.
