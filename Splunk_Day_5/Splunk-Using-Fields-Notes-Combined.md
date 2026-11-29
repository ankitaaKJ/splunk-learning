# Splunk: Using Fields — Combined Notes (Lessons 1–5)

## Lesson 1: Understanding Fields & Extraction

**What fields are:** searchable key-value pairs (`field=value`) extracted from raw event data, giving structure to unstructured machine logs (e.g. `clientip=202.179.8.245`, `status=200`).

**Default fields** — automatically extracted by Splunk at index time for every event:
- `host` — the hostname, IP address, or domain name of the source machine.
- `source` — the specific file path, directory, or network port where the event originated.
- `sourcetype` — the data format classification (e.g. `access_combined`, `WinEventLog`), which dictates how Splunk parses timestamps and fields.

**Search-time extraction:** most fields are extracted dynamically at search time rather than index time. Discovery depends on Search Mode:
- **Fast Mode** — disables field discovery unless a field is explicitly referenced in SPL.
- **Smart Mode** — discovers fields for raw event searches.
- **Verbose Mode** — discovers all possible fields across every event.

**Field types** (sidebar prefix icons):
- `a` (String) — text values, including IP addresses, hostnames, and status text (e.g. `a clientip`, `a action`).
- `#` (Number) — numeric values that support mathematical and range comparisons (e.g. `# bytes`, `# date_hour`).

---

## Lesson 2: Using the Fields Sidebar

**Selected Fields vs. Interesting Fields:**
- **Selected Fields** — appear directly beneath each event in search results for quick scanning (defaults to `host`, `source`, `sourcetype`). Promote additional fields via *All Fields* or the field detail popup.
- **Interesting Fields** — fields Splunk automatically surfaces because they appear in at least 20% of returned events (e.g. `action`, `bytes`, `categoryId`, `clientip`).

**Field Summary popup:**
- Shows cardinality (distinct values) and coverage (% of events containing the field).
- Quick reports available: *Top values*, *Top values by time*, and *Events with this field* (`field=*`).
- The Top values table shows top values ranked by Count and %.
- **Click-to-filter:** left-click a value to add `field=value`; Alt-click (Windows/Linux) or Option-click (Mac) to exclude `field!=value`.

---

## Lesson 3: Fields in Search Queries

**Case sensitivity:** field *names* are case-sensitive (`clientip` vs. `ClientIP`); field *values* are case-insensitive (`action=purchase` matches `PURCHASE`).

**Wildcards & quotes:**
- Use `*` inside field values for partial matching, e.g. `clientip=202.179.*` or `action=add*`.
- Quote values containing spaces or special characters, e.g. `productName="World of Strategy"`.
- Use `field=*` to find events where a field exists.

**Comparison operators:**
- Strings & numbers: `=` (equals) and `!=` (not equals). Note: `field!=value` only matches events where the field exists with a *different* value; use `NOT field=value` to also catch events missing the field entirely.
- Numbers only: `>`, `>=`, `<`, `<=` (e.g. `bytes>1024`).
- List matching: use `IN` to match multiple values cleanly, e.g. `status IN (400, 401, 403, 404, 500)`.

**`fields` command (keep or remove fields):**
- Keep fields: `| fields + clientip, status, bytes` or `| fields clientip, status, bytes` (keeps the listed fields plus `_raw` and `_time` in Splunk Web, unless removed).
- Remove fields: `| fields - _raw, other_field` strips unwanted fields.
- Supports wildcards, e.g. `| fields + src*, dest*` or `| fields - _*`.

**`rename` command (rename fields):**
- Syntax: `| rename old_field AS new_field`, e.g. `| rename clientip AS "Source IP", status AS HTTP_Status`.
- Once renamed, the old field name no longer exists for downstream commands in that pipeline.
- Often placed after `stats`, `timechart`, or `table` for clean output or dashboard labels.

---

## Lesson 4: Index-Time vs. Search-Time Extraction, `rex`, and `erex`

**Index-Time Extraction:**
- Happens when data is ingested and indexed.
- Adds ingestion and storage overhead; fixed for historical events.
- Example: Splunk automatically assigns `host`, `source`, `sourcetype`, and `_time` as events are indexed.

**Search-Time Extraction:**
- Happens dynamically when a search runs against `_raw`.
- Keeps raw data lean at ingestion and lets you adjust field extractions later without re-indexing.
- Example: parsing a custom application or game-log field during a search, while the underlying indexed events stay untouched.

**`rex` command (regex extraction & modification):**
Extracts new fields with regular expressions, or cleans/modifies text using `mode=sed`. If `field=` is omitted, Splunk defaults to `_raw`.
- User extraction example:
  `index=games sourcetype=SimCubeBeta | rex field=_raw "^[^\n]*'(?<User>[a-zA-Z0-9.-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9.]+)"`
- Extract an IPv4 address:
  `| rex field=_raw "(?<src_ip>\b(?:\d{1,3}\.){3}\d{1,3}\b)"`
- Redacting/masking text (`mode=sed`):
  `| rex mode=sed "s/token=[A-Za-z0-9]+/token=REDACTED/g"`

**`erex` command (example-based extraction):**
Infers a regular expression automatically from sample values, instead of you writing the regex by hand.
- Basic example:
  `index=games sourcetype=SimCubeBeta | erex User examples="player1@example.com, gamer_02@test.org"`
- With counterexamples:
  `| erex status_code examples="404, 500, 503" counterexamples="200, 301"`
- **Best practice:** always inspect extracted values and the generated regex before using it in production queries or alerts.

**Working with fields in search results:**
- Result views & layout: switch between List, Table, and Raw views; adjust page sizing (e.g. 20 Per Page); toggle Hide Fields or All Fields; check the Events, Patterns, Statistics, and Visualization tabs.
- Combining with downstream commands, e.g.:
  `index=games sourcetype=SimCubeBeta | rex field=_raw "^[^\n]*'(?<User>[a-zA-Z0-9.-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9.]+)" | stats count by User | rename User AS "Player Email", count AS "Event Count"`

---

## Lesson 5: `eval`, Calculated Fields, Lookups, and Order of Evaluation

### 1. `eval` command (create or transform fields)
**Basic syntax:** `eval new_field = expression`

**Common functions & operations:**
- Math & strings: arithmetic (`+ - * / %`), string concatenation (`.`), `tostring()`, `tonumber()`, `lower()`, `upper()`, `substr()`.
- Conditional logic: `if(condition, true_value, false_value)` for two-branch logic; `case(cond1, val1, cond2, val2, ..., true(), default_val)` for multi-branch classification.

**Overwriting vs. creating:** assigning to an existing field name overwrites its value for downstream commands in the pipeline; assigning to a new field name creates a new field.

**Example (HTTP status classification):**
```
index=web sourcetype=access_combined
| eval status_class = case(
    status>=200 AND status<300, "Success",
    status>=300 AND status<400, "Redirect",
    status>=400 AND status<500, "Client Error",
    status>=500, "Server Error",
    true(), "Other")
```

### 2. Calculated Fields (reusable `eval` knowledge objects)
**How it works:** evaluates an `eval` expression automatically at search time, whenever events matching its scope (typically a specific sourcetype) are searched.

**Why use this over inline `eval`:**
- **Consistency** — everyone querying that sourcetype gets the exact same derived-field logic.
- **Centralized maintenance** — update the calculation in one place instead of editing dozens of saved searches, panels, or alerts.
- **Cleaner SPL** — filter or group by the calculated field directly, without repeating complex expressions.

**Example:** defining `bytes_mb = round(bytes / 1024 / 1024, 2)` as a calculated field on a sourcetype makes `bytes_mb` available automatically whenever that sourcetype is queried.

### 3. Other Lesson 5 knowledge objects (including lookups)

**Lookups & lookup definitions:**
Enrich event data by matching event fields against an external dataset (such as a CSV lookup table — e.g. mapping HTTP status codes like 100–409 to descriptions like OK, Not Found, or Forbidden).

Key configuration elements:
- Destination app
- Name
- Lookup table
- Apply to (e.g. sourcetype or named)
- Lookup input fields (matching the lookup key column to an event field)
- Lookup output fields (mapping lookup columns to output fields, with the option to overwrite existing field values or add new ones)

**Field Aliases, Event Types & Tags:**
- **Field Aliases** — assign an alternative name to an existing extracted field (e.g. mapping `clientip` to `src_ip`), so searches using either name match without modifying the original field.
- **Event Types** — name and group search criteria (e.g. bundling HTTP 404/500 error conditions into one event type) for easier filtering, sharing, and reuse.
- **Tags** — attach descriptive labels to `field=value` pairs or event types, to group related values under a common tag name.

### 4. Order of Evaluation (sequence of search-time operations)

During search execution, Splunk Enterprise applies search-time knowledge objects in a strict order. Earlier steps cannot reference fields or objects evaluated in later steps:

1. Role-based field filtering (`authorize.conf`)
2. Inline field extraction (`EXTRACT-` in `props.conf`)
3. Field extraction using a field transform (`REPORT-` in `props.conf`)
4. Automatic key-value field extraction (`KV_MODE` in `props.conf`, defaulting to `auto`)
5. Field aliasing (`FIELDALIAS-` in `props.conf`)
6. Calculated fields (`EVAL-` in `props.conf`)
7. Lookups (`LOOKUP-` in `props.conf`)
8. Event types (`eventtypes.conf` — evaluated by priority score first, then lexicographical order)
9. Tags (`tags.conf`)

**Why order matters in practice:**
- Calculated fields (#6) run before lookups (#7), so a calculated field can reference extracted fields or field aliases (#5), but cannot depend on a field added by a lookup.
- Lookups (#7) run after extractions (#2–#4), aliases (#5), and calculated fields (#6), so lookups can match against fields created or transformed in earlier steps.
- Event types (#8) run before tags (#9), while explicit SPL pipeline commands (`rex`, `eval`, `fields`, `rename`, `stats`, `table`) run in pipeline order during search processing.
