# 3436. Find Valid Emails

## Idea

Find email addresses that look valid.

## How the code works

- `LIKE "%@%.com"` means: anything, then `@`, then anything, then `.com` at the end.
- `%` matches any number of characters, including none.

## Complexity

- **Time: O(n × L)**, because each of the n emails (length up to L) is scanned against the pattern.
- **Space: O(1)**, because no extra data is kept apart from the result.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

This query is **looser than the rules**. It allows two `@` signs, symbols such as `!` before the `@`, digits in the domain, and an empty name (`@.com`). It also does not sort by `user_id`. A regular expression covers every rule:

```sql
SELECT user_id, email
FROM Users
WHERE email REGEXP '^[A-Za-z0-9_]+@[A-Za-z]+\\.com$'
ORDER BY user_id;
```

In words: letters, digits or `_`, then one `@`, then letters only, then `.com` at the end.
