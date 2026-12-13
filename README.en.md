# Transnational Criminal Organization (TCO) Sanctions Database

A SQLite database built by extracting only the entries tagged with the **"TCO" (Transnational Criminal
Organization)** program tag from the US Treasury's OFAC (Office of Foreign Assets Control) Specially Designated
Nationals (SDN) sanctions list. All of it is real sanctions data published by the US government (Yakuza/Yamaguchi-gumi,
Camorra, Thieves-in-law, etc.).

- Source data: https://www.treasury.gov/ofac/downloads/sdn.csv , https://www.treasury.gov/ofac/downloads/alt.csv
- DB: SQLite 3
- File composition: only 3 Python scripts (no SQL/shell scripts)

## File Composition

| File | Role |
|---|---|
| `schema.py` | Contains table definitions (DDL) + seed data (DML); running it newly creates/initializes `crime_org.db` |
| `queries.py` | Runs a total of 22 queries covering the assignment requirements (basic lookups/joins/aggregation/subqueries/UPDATE·DELETE/indexes + bonus) and prints the results |
| `nl_query.py` | A CLI that converts Korean natural-language questions into SQL using the solar-pro3 model and runs them immediately |
| `crime_org.db` | The actual SQLite database file |

## Schema

- `organization` — Sanctioned organizations (expresses parent/child organizational hierarchy via a self-referencing FK, e.g. YAKUZA → YAMAGUCHI-GUMI → KODO-KAI)
- `country` — Nationality/birth country of members
- `member` — Sanctioned individuals (FK to `organization`, `country`)
- `alias` — Aliases of members (FK to `member`)

## Usage

```bash
python3 schema.py            # create/initialize the DB (first run, or to reset)
python3 queries.py           # run all the assignment queries
python3 nl_query.py "question"    # auto-generate/run SQL from a Korean question
```

`nl_query.py` requires an [Upstage Solar](https://console.upstage.ai) API key.

```bash
cp .env.example .env
# open the .env file and fill in UPSTAGE_API_KEY=<your issued key>
```

Or as an environment variable:

```bash
export UPSTAGE_API_KEY=<your issued key>
```

`.env` is registered in `.gitignore`, so it is not pushed to the repository.

### Safeguards

- The model is hardcoded to `solar-pro3` in the code and cannot be changed (other models incur charges).
- After 2027-04-01, model calls are automatically disabled (hardcoded in anticipation of the end of free access).
- SELECT-type queries run immediately, while queries that modify data (INSERT/UPDATE/DELETE, etc.) first show the
  generated SQL and only run after a human confirms (`y`).
