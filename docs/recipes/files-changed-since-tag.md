# Find the files that changed since a tag, and the files that change most often

Use this before a release review, or to find the files that need tests.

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
mkdir src
printf 'def total(xs):\n    return sum(xs)\n' > src/cart.py
printf '# shop\n' > README.md
save 2026-01-05 "add cart"
git tag v1
printf 'def total(xs):\n    return round(sum(xs), 2)\n' > src/cart.py
save 2026-02-10 "round totals"
printf 'RATE = 0.2\n' > src/tax.py
printf 'def total(xs):\n    return round(sum(xs) * 1.2, 2)\n' > src/cart.py
save 2026-03-02 "add tax"
cd ..
```

## Query

```sql
SELECT file_path, status FROM git_diff_tree('shop', 'v1', 'HEAD') ORDER BY file_path;

SELECT d.file_path, count(*) AS commits, max(l.author_date)::DATE AS last_change
FROM git_log('shop') l, LATERAL git_diff_tree_each(l.repo_path, l.commit_hash || '~1', l.commit_hash) d
WHERE l.parent_count = 1
GROUP BY ALL ORDER BY commits DESC, d.file_path;
```

## Output

```text
┌─────────────┬──────────┐
│  file_path  │  status  │
├─────────────┼──────────┤
│ src/cart.py │ modified │
│ src/tax.py  │ added    │
└─────────────┴──────────┘
┌─────────────┬─────────┬─────────────┐
│  file_path  │ commits │ last_change │
├─────────────┼─────────┼─────────────┤
│ src/cart.py │ 2       │ 2026-03-02  │
│ src/tax.py  │ 1       │ 2026-03-02  │
└─────────────┴─────────┴─────────────┘
```

## Notes and limits

- `git_diff_tree` compares two revisions. It gives one row for each changed file.
- The second query compares each commit with its first parent.
- `parent_count = 1` removes the first commit and all merge commits from the count.

Combines with: `sitting_duck`, to measure the changed files (see its recipe on complexity of changed files).

Tested on DuckDB 2.0.1, duck_tails 1.9.0 (community builds).
