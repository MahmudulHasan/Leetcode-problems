# 1683. Invalid Tweets

## Idea

A tweet is invalid if it has more than 15 characters.

## How the code works

- `FROM Tweets` reads the table.
- `WHERE char_length(content) > 15` keeps the long tweets. `char_length` counts characters, while `length` would count bytes.
- `SELECT tweet_id` returns their ids.

## Complexity

- **Time: O(n)**, because every one of the n rows is read and its length checked (treating tweet length as limited).
- **Space: O(1)**, because rows are filtered one at a time, not counting the result.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

The query is fine. If it ran very often on a big table, you could store the length in an indexed generated column.
