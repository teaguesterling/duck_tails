# List the tracked files of a repository by type and size

Use this to see what a repository holds, hidden folders included.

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
mkdir -p src .github/workflows
printf 'def total(xs):\n    return sum(xs)\n' > src/cart.py
printf 'RATE = 0.2\n' > src/tax.py
printf 'on: push\njobs: {}\n' > .github/workflows/test.yml
printf '# shop\n' > README.md
save 2026-01-05 "first version"
cd ..
```

## Query

```sql
SELECT file_ext, count(*) AS files, sum(size_bytes) AS bytes
FROM git_tree('shop')
WHERE kind = 'file'
GROUP BY file_ext
ORDER BY bytes DESC, file_ext;

SELECT file_path, size_bytes
FROM git_tree('shop')
WHERE kind = 'file' AND file_path LIKE '.%'
ORDER BY file_path;
```

## Output

```text
┌──────────┬───────┬───────┐
│ file_ext │ files │ bytes │
├──────────┼───────┼───────┤
│ .py      │ 2     │ 45    │
│ .yml     │ 1     │ 18    │
│ .md      │ 1     │ 7     │
└──────────┴───────┴───────┘
┌────────────────────────────┬────────────┐
│         file_path          │ size_bytes │
├────────────────────────────┼────────────┤
│ .github/workflows/test.yml │ 18         │
└────────────────────────────┴────────────┘
```

## Notes and limits

- `git_tree` also returns folders, with `kind = 'tree'`. Filter on `kind = 'file'` for files.
- It lists the files of the commit (`HEAD` by default).

Combines with: `sitting_duck`, to parse the source files (not tested on this page).

Tested on DuckDB 2.0.1, duck_tails 1.9.0 (community builds).
