# Oracle PL/SQL Control-Break Reports

Sample Oracle PL/SQL scripts demonstrating **control-break (control-level) reporting** with explicit cursors — a common technique for producing grouped subtotals and grand totals from a flat result set, similar to what `GROUP BY` with `ROLLUP` achieves declaratively, but built by hand using cursor loops and tracking variables.

All scripts operate on a single demo table, `SALESORDER`, representing sales orders placed by salespeople across Canadian provinces and cities.

## Requirements

- Oracle Database (tested against standard Oracle SQL/PLSQL syntax)
- A client capable of running SQL and PL/SQL, e.g. SQL*Plus, SQL Developer, or `sqlcl`
- `SERVEROUTPUT` enabled to see `DBMS_OUTPUT` results:
  ```sql
  SET SERVEROUTPUT ON
  ```

## Setup

Run the schema/seed script first to create the table and load sample data:

```sql
@tbl_salesorder.sql
```

This creates the `SALESORDER` table and inserts 36 sample rows, then computes `COMM` (commission) as 10% of `AMT` for every row.

### Schema

| Column | Type           | Constraint                                                        |
|--------|----------------|--------------------------------------------------------------------|
| STATE  | VARCHAR2(15)   | `ONTARIO`, `SASKATCHEWAN`, `QUEBEC`                                |
| CITY   | VARCHAR2(10)   | `TORONTO`, `SASKATOON`, `MONTREAL`, `OTTAWA`, `REGINA`             |
| SNAME  | VARCHAR2(3)    | `AAA`, `BBB`, `CCC` (salesperson code)                             |
| AMT    | NUMBER(10,2)   | between 10000 and 30000                                            |
| COMM   | NUMBER(10,2)   | computed as `AMT * 0.10`                                           |

> The `CHECK` constraints intentionally restrict values to a small fixed set — this is demo/teaching data, not a real sales system.

## Reports

Each `.pls` file is a standalone anonymous PL/SQL block. Run them with SQL*Plus/SQL Developer after the schema is loaded:

```sql
@Cursor_Name.pls
```

| Script | Grouping levels | Output |
|--------|------------------|--------|
| [Cursor_Name.pls](Cursor_Name.pls) | `SNAME` | Subtotal per salesperson, then grand total |
| [Cursor_City_Name.pls](Cursor_City_Name.pls) | `CITY` → `SNAME` | Subtotal per salesperson within city, city subtotal, then grand total |
| [Cursor_State_City_Name.pls](Cursor_State_City_Name.pls) | `STATE` → `CITY` → `SNAME` | Subtotal per salesperson, city subtotal, state subtotal, then grand total |

### How the control break works

Each script opens a cursor ordered by its grouping columns, then loops through rows one at a time:

1. Tracking variables (e.g. `TNM`, `TCITY`, `TSTATE`) hold the "current group" key.
2. On each fetch, the group key of the new row is compared to the tracker.
3. If it matches, the row is accumulated into the running subtotal(s) and printed as part of the group.
4. If it changes, the completed subtotal is printed, accumulators reset, and the tracker updates to the new group.
5. After the loop ends, one final flush prints the subtotal for the last group (rows don't trigger a "change" after the last fetch, so this has to be handled explicitly).
6. A grand total across the whole cursor is printed at the end.

## Notes

- These scripts use scalar variables per column (via `%TYPE`), not `%ROWTYPE`.
- No exception handling is included — intended for demonstration/learning, not production use.
- `tbl_salesorder.sql` includes one data quirk: `OTTAWA` is inserted under `QUEBEC` in the seed data (Ottawa is actually in Ontario) — pass constraint validation but not geographically accurate.
