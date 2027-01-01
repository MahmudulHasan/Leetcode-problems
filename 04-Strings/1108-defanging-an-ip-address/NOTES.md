# 1108. Defanging an IP Address

## Idea

Replace every `.` with `[.]`.

## How the code works

1. Start with an empty string.
2. For each character, add `[.]` if it is a dot, otherwise the character itself.

Example: `"1.1.1.1"` → `"1[.]1[.]1[.]1"`.

## Complexity

- **Time:** **O(n)**.
- **Space:** **O(n)** for the new string.

## What can be better

Built-in methods say it in one line: `return address.replaceAll('.', '[.]');` or `return address.split('.').join('[.]');`.
