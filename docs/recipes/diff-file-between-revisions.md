# Compare one file between two revisions, line by line

Use this to see, or to query, exactly what changed in a file.

## Install

```sql
INSTALL duck_tails FROM community;
LOAD duck_tails;
```

## Make the input

```bash
git init -q -b main shop
cd shop
git config user.name Ana && git config user.email ana@example.com
save() { git add -A && GIT_AUTHOR_DATE="$1T12:00:00Z" GIT_COMMITTER_DATE="$1T12:00:00Z" git commit -qm "$2"; }
printf 'def total(xs):\n    return sum(xs)\n\nRATE = 0.1\n' > cart.py
save 2026-01-05 "add cart"
git tag v1
printf 'def total(xs):\n    return round(sum(xs), 2)\n\nRATE = 0.2\n' > cart.py
save 2026-02-10 "round totals"
git tag v2
cd ..
```

## Query

```sql
SET VARIABLE diff = (
  SELECT diff_text FROM read_git_diff('git://shop/cart.py@v1', 'git://shop/cart.py@v2')
);

SELECT line_type, line_number, content
FROM text_diff_lines(getvariable('diff'));

SELECT text_diff_stats(getvariable('diff')) AS stats;
```

## Output

```text
┌───────────┬─────────────┬──────────────────────────────┐
│ line_type │ line_number │           content            │
├───────────┼─────────────┼──────────────────────────────┤
│ CONTEXT   │ 1           │ def total(xs):               │
│ REMOVED   │ 2           │     return sum(xs)           │
│ ADDED     │ 2           │     return round(sum(xs), 2) │
│ CONTEXT   │ 3           │                              │
│ REMOVED   │ 4           │ RATE = 0.1                   │
│ ADDED     │ 4           │ RATE = 0.2                   │
└───────────┴─────────────┴──────────────────────────────┘
┌─────────────────────────────────────────────────────────────────────────────────┐
│                                      stats                                      │
├─────────────────────────────────────────────────────────────────────────────────┤
│ {'lines_added': 2, 'lines_removed': 2, 'lines_modified': 0, 'lines_context': 2} │
└─────────────────────────────────────────────────────────────────────────────────┘
```

## Notes and limits

- A path of the form `git://repo/file@revision` names the file at a tag (a branch or a commit hash was not tested).
- `text_diff_lines` takes a constant. A column of another table gives an error, so the diff goes in a variable first.
- `line_type` is `CONTEXT`, `ADDED` or `REMOVED`.

Combines with: `markdown`, to put the diff in a report (not tested on this page).

Tested on DuckDB 2.0.1, duck_tails 1.9.0 (community builds).
