# Read a data file as it was at an old commit

Use this to answer "what was this value at the last release?".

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
mkdir data
printf 'sku,price\nA,1.50\nB,2.00\n' > data/prices.csv
save 2026-01-05 "add prices"
git tag v1
printf 'sku,price\nA,1.75\nB,2.00\nC,3.00\n' > data/prices.csv
save 2026-02-10 "new prices"
cd ..
```

## Query

```sql
SELECT * FROM read_csv('git://shop/data/prices.csv@v1') ORDER BY sku;

SELECT sku, old.price AS v1, new.price AS now
FROM read_csv('git://shop/data/prices.csv@v1') old
FULL JOIN read_csv('git://shop/data/prices.csv@HEAD') new USING (sku)
WHERE old.price IS DISTINCT FROM new.price
ORDER BY sku;
```

## Output

```text
┌─────┬───────┐
│ sku │ price │
├─────┼───────┤
│ A   │ 1.5   │
│ B   │ 2.0   │
└─────┴───────┘
┌─────┬──────┬──────┐
│ sku │  v1  │ now  │
├─────┼──────┼──────┤
│ A   │ 1.5  │ 1.75 │
│ C   │ NULL │ 3.0  │
└─────┴──────┴──────┘
```

## Notes and limits

- The revision can be a tag or `HEAD`. A branch or a commit hash was not tested.
- The file is read from the repository. Your working copy does not change.
- An empty `v1` price means that the row did not exist at `v1`.

Combines with: `read_csv`, which DuckDB includes.

Tested on DuckDB 2.0.1, duck_tails 1.9.0 (community builds).
