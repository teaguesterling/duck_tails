# Write release notes from the commits between two tags

Use this when your commit messages start with a type such as `feat:` or `fix:`.

## Install

```sql
INSTALL duck_tails FROM community;
LOAD duck_tails;
INSTALL markdown FROM community;
LOAD markdown;
```

## Make the input

```bash
git init -q -b main shop
cd shop
git config user.name Ana && git config user.email ana@example.com
save() { git add -A && GIT_AUTHOR_DATE="$1T12:00:00Z" GIT_COMMITTER_DATE="$1T12:00:00Z" git commit -qm "$2"; }
printf 'a\n' > cart.py
save 2026-01-05 "feat: add cart"
git tag v1
printf 'b\n' > cart.py
save 2026-02-10 "fix: round totals"
printf 'c\n' > tax.py
save 2026-03-02 "feat: add tax"
git tag v2
cd ..
```

## Query

```sql
CREATE VIEW notes AS
SELECT split_part(message, ':', 1) AS type,
       trim(split_part(split_part(message, ':', 2), chr(10), 1)) AS change,
       commit_hash[:7] AS commit
FROM git_log('shop', 'v2')
WHERE commit_hash NOT IN (SELECT commit_hash FROM git_log('shop', 'v1'));

COPY (FROM notes ORDER BY ALL) TO 'NOTES.md' (FORMAT markdown);

SELECT content FROM read_text('NOTES.md');
```

## Output

```text
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                                   content                                                   │
├─────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│ | type | change | commit |\n|---|---|---|\n| feat | add tax | 921ddf4 |\n| fix | round totals | def728a |\n │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

## Notes and limits

- `git_log` takes one revision. A range such as `v1..v2` is an error, so the query removes the commits of `v1`.
- `NOTES.md` holds a Markdown table. `read_text` shows it here.

Combines with: `markdown`, which writes the table.

Tested on DuckDB 2.0.1, duck_tails 1.9.0, markdown 1.11.0 (community builds).
