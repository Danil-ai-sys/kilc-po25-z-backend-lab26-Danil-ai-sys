# Report, lab 25

**Name: Sobar Danil**
**Group: PO 25-Z**

## PR

- My `search` PR: https://github.com/Danil-ai-sys/kilc-po25-z-backend-lab25-Danil-ai-sys/pull/1

## Numbers from `python bench.py`

| Request | Before: first id | After: rows | After: first id | After: ms |
|---|---|---|---|---|
| `?limit=20&offset=99000` | 99001 | 20 | 99001 | 8.8 |
| `?limit=20&after=99000` | 1 | 20 | 99001 | 5.7 |
| `?q=green&limit=20` | 1 | 20 | 11 | 6.6 |
| `?q=nothing&limit=20` | 1 | 0 | - | 28.6 |

`SQL only` lines after your changes:

| SQL only | ms | SQLite plan |
|---|---|---|
| `offset=99000` | 2.48 | SCAN lots |
| `after=99000` | 0.10 | SEARCH lots USING INTEGER PRIMARY KEY (rowid>?) |
| `q=nothing` | 26.05 | SCAN lots |

## Check

I searched for a Russian word in small letters. What I typed, what was in the item, and what I got:

I typed `велосипед`, the item title was `Велосипед`, and I got `[]` (nothing found).

Why? One sentence.

SQLite `lower()` changes only Latin letters, so `Велосипед` and `велосипед` are different words for it.

Page 1 was `?limit=3`. Then someone deleted one of those 3 items. Which item does `?limit=3&offset=3` never show? (Hint: `pages.html`.)

The 4th item (the first one of page 2): after the delete every row moves up by one, so `offset=3` starts from the old 5th item.

`q=green` and `q=nothing` both have the plan `SCAN`, but `q=nothing` is much slower. Why? One sentence.

`q=green` stops after the first 20 matches (they are found near the start, `LIMIT` stops the reading). `q=nothing` has no matches, so SQLite reads all 100 000 rows.
