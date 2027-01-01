# 1678. Goal Parser Interpretation

## Idea

Translate the command: `G` → `G`, `()` → `o`, `(al)` → `al`.

## How the code works

1. Go through the characters.
2. `G` adds `G`.
3. `(` followed by `)` adds `o`.
4. `(` followed by `a` adds `al`.
5. Other characters (`)`, `a`, `l`) are ignored, as they were handled by their `(`.

Example: `"G()(al)"` → `"Goal"`.

## Complexity

- **Time:** **O(n)**.
- **Space:** **O(n)** for the output.

## What can be better

One line: `return command.replaceAll('()', 'o').replaceAll('(al)', 'al');`
