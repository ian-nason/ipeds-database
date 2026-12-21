# IPEDS Database

Query U.S. postsecondary institution data from NCES IPEDS: directory, admissions,
enrollment, completions, tuition, financial aid, graduation rates, staffing and finance.
The database covers 1997 through the available 2025 files, with harmonized historical
tables and separate source-preserving 2024 Cost survey tables.

**November 16, 2026 release:** 27,889,094 rows in 25 source tables, plus three
views, in a 2,388,144,128-byte database file. Twenty-five IC_PY status-flag
fields are text to preserve letter codes. Literal-dot numeric missing markers
are kept as NULL. Raw source archives and field-specific reviews accompany the
release; source equality does not mean lossless raw-text equality for
historical tables.
See [release provenance](https://huggingface.co/datasets/Nason/ipeds-database/resolve/main/sources-2026-11-16.json),
[the dictionary](DICTIONARY.md), and the [source/replay bundle](https://huggingface.co/datasets/Nason/ipeds-database/resolve/main/ipeds-source-replay-2026-11-16.zip).

## Query it remotely

```sql
INSTALL httpfs; LOAD httpfs;
ATTACH 'https://huggingface.co/datasets/Nason/ipeds-database/resolve/main/ipeds.duckdb' AS ipeds (READ_ONLY);
SELECT year, COUNT(*) AS institutions FROM ipeds.hd GROUP BY 1 ORDER BY 1 DESC LIMIT 5;
```

### Python with DuckDB

Install once with `python -m pip install duckdb`.

```python
import duckdb
con = duckdb.connect(config={"memory_limit": "128MiB", "threads": 1,
                             "max_temp_directory_size": "0B"})
try:
    con.execute("INSTALL httpfs; LOAD httpfs;")
    con.execute("ATTACH 'https://huggingface.co/datasets/Nason/ipeds-database/resolve/main/ipeds.duckdb' AS ipeds (READ_ONLY)")
    print(con.execute("SELECT year, COUNT(*) AS institutions FROM ipeds.hd GROUP BY 1 ORDER BY 1 DESC LIMIT 5").fetchall())
finally:
    con.close()
```

These URLs follow the latest publication. For reproducible results, use the immutable
`attach_url` in the [Datapond registry](https://github.com/datapond-db/registry/blob/main/registry.json)
and record the revision. HTTP range queries execute locally and may transfer much of
the database; `LIMIT` does not guarantee a small scan. The buffer limit is not a total
process-memory cap; with spill disabled, larger queries may fail.

### R with DBI and duckdb

Install the dependencies once with `install.packages(c("DBI", "duckdb"))`.

```r
library(DBI)
con <- dbConnect(duckdb::duckdb())
dbExecute(con, "INSTALL httpfs")
dbExecute(con, "LOAD httpfs")
dbExecute(con, "ATTACH 'https://huggingface.co/datasets/Nason/ipeds-database/resolve/main/ipeds.duckdb' AS ipeds (READ_ONLY)")
dbGetQuery(con, "SELECT year FROM ipeds.hd LIMIT 5")
dbDisconnect(con, shutdown = TRUE)
```

DuckDB uses HTTP range requests; queries run on your machine and may need substantial memory or download data. A `LIMIT` does not guarantee a small scan.

Or install the Python `datapond` package or released R `datapond` package and connect to `ipeds-db`.

## Cost data: preserve the source meaning

The Cost files are **provisional**. `year = 2024` identifies the source file/collection,
not the reporting period of every variable. COST1 includes periods from 2021-22 through
2024-25; COST2 includes average net price for 2023-24. Consult each variable's official
[Cost dictionary](https://huggingface.co/datasets/Nason/ipeds-database/resolve/9fd4840987da2e5496d7b98814678225f92b8514/cost-field-dictionary.json) before comparing periods or institutions.

`unitid` is BIGINT and joins to institution identifiers in other IPEDS tables. Other
original Cost fields are VARCHAR so codes, formatting, imputation flags and empty
strings remain exactly as published. An empty string is not converted to SQL NULL.
Cast numeric fields explicitly only after reviewing their documented codes.

```sql
SELECT unitid, year FROM ipeds.cost1 ORDER BY unitid LIMIT 5;
```

Avoid joining child tables without checking their grain. A table's row count is not
necessarily a count of institutions, and most historical joins need both `unitid` and `year`.

## IC_PY status-flag fields

The IC2011_PY file uses letter status codes in 25 fields. Those fields in `ic_py`
are VARCHAR so every `R` and `A` code is retained. Other years' numeric values
appear as text (which may include a `.0` suffix), with missing values still NULL.
Codes are not normalized across years; consult the relevant NCES dictionary
before interpreting them.

The release validation lists every affected column. Four PY0/PY1/PY2/PY3
source placeholders are entirely empty and do not add substantive data.

## Known legacy harmonization limits

The harmonization retains a fixed schema rather than silently changing
column types. In `hd`, numeric `close_date` cannot represent 68 slash-formatted date
strings in the 2024 source and retains those as NULL. In `gr`, numeric `line` cannot
represent the source labels `29A`, `12A`, `18A` and `11A`; those labels remain NULL.
Source revisions may change the counts of these unsupported labels. Raw label reviews are retained with the release.
The Cost tables, by contrast, are checked losslessly against the original source fields.

## Sources and reproduction

Underlying data: [NCES IPEDS](https://nces.ed.gov/ipeds/use-the-data), public domain.
Original build pipeline by [Paul Goldsmith-Pinkham](https://github.com/paulgp/ipeds-database),
maintained here for Datapond. The November 16 bundle supplies the historical revision scripts, 436 official source archives,
hashes, validation and replay instructions. No year beyond the existing scope is inferred.
Use DuckDB 1.5.5 for the pinned replay.

The [previous baseline](https://huggingface.co/datasets/Nason/ipeds-database/tree/ff0d8df3742249f33dfab5eb4fff91ad56c2e785)
is retained in repository history. No automatic refresh is promised.


## GitHub release sources

Use [releases/2026-11-16/REPLAY.md](releases/2026-11-16/REPLAY.md) for this snapshot.
The prior [November 9 release sources](releases/2026-11-09) remain available. The root
builder documents the older pipeline; it is not the replay entry point for this release.
