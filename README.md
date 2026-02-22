# Data Engineering Interview Test

**Geographic Hierarchy**: County → Sub-County → Community Health Unit → CHW Area → Household

## Database Schema

### Table 1: `locations`
Maps household IDs to their geography (geo_2=subcounty, geo_4=chw_area)

```sql
CREATE TABLE locations (
    id          VARCHAR(20) PRIMARY KEY,
    geo_2       VARCHAR(50) NOT NULL,      -- sub-county  
    geo_3       VARCHAR(50) NOT NULL,      -- community health unit
    geo_4       VARCHAR(50) NOT NULL,      -- CHW area
    source_county VARCHAR(30) NOT NULL     -- which county database this came from
);
```

**Sample Data:**
```sql
INSERT INTO locations (id, geo_2, geo_3, geo_4, source_county)
VALUES
('hh-101', 'Kisumu East', 'Kajulu CU', 'Amayo Area', 'Kisumu'),
('hh-102', 'Kisumu East', 'Kajulu CU', 'Amayo Area', 'Kisumu'),
('hh-103', 'Hamisi', 'Jepkoyai CU', 'Mudete Area', 'Vihiga'),
('hh-104', 'Kisumu Central', 'Nyalenda CU', 'Obunga Area', 'Kisumu'),
('hh-105', 'Hamisi', 'Jepkoyai CU', 'Mudete Area', 'Vihiga'),
('hh-106', 'Kisumu East', 'Kajulu CU', 'Amayo Area', 'Kisumu'),
('hh-107', 'Matayos', 'Nasira CU', 'Nasira Area', 'Busia');
```

### Table 2: `chw_list`
Community health workers and their assigned areas

```sql
CREATE TABLE chw_list (
    chw_id      VARCHAR(20) PRIMARY KEY,
    chw_name    VARCHAR(100) NOT NULL,
    geo_4       VARCHAR(50) NOT NULL,      -- CHW area they serve
    source_county VARCHAR(30) NOT NULL
);
```

**Sample Data:**
```sql
INSERT INTO chw_list (chw_id, chw_name, geo_4, source_county)
VALUES
('chw-01', 'Alice Wanjiku', 'Amayo Area', 'Kisumu'),
('chw-02', 'Brian Omondi', 'Obunga Area', 'Kisumu'),
('chw-03', 'Catherine Nekesa', 'Mudete Area', 'Vihiga'),
('chw-04', 'Daniel Kipchoge', 'Nasira Area', 'Busia'),
('chw-05', 'Esther Achieng', 'Manyatta Area', 'Kisumu');
```

### Table 3: `home_visits`
Household visit records conducted by CHWs

```sql
CREATE TABLE home_visits (
    visit_id      VARCHAR(20) PRIMARY KEY,
    household_id  VARCHAR(20) NOT NULL,
    chw_id        VARCHAR(20) NOT NULL,
    visit_date    DATE NOT NULL,
    source_county VARCHAR(30) NOT NULL
);
```

**Sample Data:**
```sql
INSERT INTO home_visits (visit_id, household_id, chw_id, visit_date, source_county)
VALUES
('v001', 'hh-101', 'chw-01', '2026-01-05', 'Kisumu'),
('v002', 'hh-102', 'chw-01', '2026-01-08', 'Kisumu'),
('v003', 'hh-103', 'chw-03', '2026-01-12', 'Vihiga'),
('v004', 'hh-104', 'chw-02', '2026-01-15', 'Kisumu'),
('v005', 'hh-105', 'chw-03', '2026-01-20', 'Vihiga'),
('v006', 'hh-999', 'chw-01', '2026-01-22', 'Kisumu'), -- orphan: hh-999 not in locations
('v007', 'hh-106', 'chw-01', '2026-01-25', 'Kisumu'),
('v008', 'hh-107', 'chw-04', '2026-02-03', 'Busia');
```

**Note**: Not every household_id in home_visits has a match in locations.

---

## Question 1: Monthly Summary Query (12 min, 10 pts)

### Requirements
Write a query that shows a monthly summary of household visits per sub-county (geo_2), including the source_county.

**Requirements:**
- Group visits by MONTH and sub-county (geo_2)
- Include source_county in the output
- Count the number of visits per group
- EXCLUDE visits where the household has no matching location
- Order by month ascending, then visit count descending

**Output columns**: month | subcounty | source_county | visit_count

### My Solution

```sql
SELECT 
    DATE_TRUNC('month', v.visit_date) AS month,
    l.geo_2 AS subcounty,
    l.source_county,
    COUNT(*) AS visit_count
FROM home_visits v
JOIN locations l ON v.household_id = l.id
GROUP BY 1, 2, 3
ORDER BY month ASC, visit_count DESC;
```

### Explanation
- **DATE_TRUNC** - aligns all visits to the first day of the respective month so that I can group by month
- **JOIN** - inner join between the visits and the location table, so this excludes where the household has no matching location
- **GROUP BY** - 1,2,3 - grouped my results to the first three columns
- **ORDER BY** - sorts by date then shows which sub-county was leading/busy at that month

---

## Question 2: Bug Fix Challenge (12 min, 10 pts)

### Problem Statement
The query below should show ALL CHWs and their January 2026 visit counts, INCLUDING CHWs with ZERO visits. But it has 3 BUGS that cause wrong results.

**Current (WRONG) output** — only 3 rows:
- Brian Omondi | Obunga Area | Kisumu | 1
- Catherine Nekesa | Mudete Area | Vihiga | 2  
- Alice Wanjiku | Amayo Area | Kisumu | 4

**Expected output** — 5 rows (all CHWs):
- Daniel Kipchoge | Nasira Area | Busia | 0
- Esther Achieng | Manyatta Area | Kisumu | 0
- Brian Omondi | Obunga Area | Kisumu | 1
- Catherine Nekesa | Mudete Area | Vihiga | 2
- Alice Wanjiku | Amayo Area | Kisumu | 4

### My Fixed Solution

```sql
SELECT
    c.chw_name,
    c.geo_4,
    c.source_county, -- bug 1: ensure we use the county from CHW_LIST for ALL rows
    COUNT(v.visit_id) AS january_visits
FROM chw_list c
LEFT JOIN home_visits v -- used LEFT JOIN instead of INNER JOIN to include CHWs with 0 visits
    ON c.chw_id = v.chw_id
   AND v.visit_date >= '2026-01-01' -- move the date filters to the ON clause; if we use WHERE it filters out the NULLs
   AND v.visit_date < '2026-02-01'
GROUP BY c.chw_name, c.geo_4, c.source_county
ORDER BY january_visits DESC;
```

### Bugs Found and Fixed

**Bug 1 - Wrong JOIN type**: 
- **Issue**: Used `INNER JOIN` which only returns records where there is a match in both tables
- **Fix**: Changed to `LEFT JOIN` to include all CHWs, even those with zero visits

**Bug 2 - WHERE clause filtering NULLs**: 
- **Issue**: `WHERE v.visit_date >= '2026-01-01'` - after joining CHWs with zero visits, the visit_date would be NULL, so the WHERE clause would filter them out
- **Fix**: Moved date filters to the `ON` clause of the JOIN

**Bug 3 - COUNT not handling NULLs properly**:
- **Issue**: `COUNT(v.visit_id)` when combined with the other clauses fails to show the 0 values needed in the output
- **Fix**: Using `COUNT(v.visit_id)` correctly counts NULL values as 0 when using LEFT JOIN

---

## Question 3: dbt Concepts (16 min, 10 pts)

### Model Context
**MODEL FILE** (`models/intermediate/int_locations.sql`):
```sql
{{ config(materialized='incremental', unique_key='id') }}

WITH source_data AS (
    SELECT * FROM {{ ref('stg_kisumu_locations') }}
    UNION ALL
    SELECT * FROM {{ ref('stg_vihiga_locations') }}
)

SELECT
    id,
    geo_2 AS subcounty,
    geo_3 AS community_unit,
    geo_4 AS chw_area,
    reported_date
FROM source_data
{% if is_incremental() %}
WHERE reported_date > (SELECT MAX(reported_date) FROM {{ this }})
{% endif %}
```

**YAML** (`models/intermediate/_models.yml`):
```yaml
version: 2

models:
  - name: int_locations
    description: "Unified locations from all county sources"
    columns:
      - name: id
        description: "Location identifier"
        data_tests:
          - unique
          - not_null
```

### Q3a: ref() Function (2 pts)
**Question**: What does `{{ ref('stg_kisumu_locations') }}` do? Why use ref() instead of writing the table name directly?

**My Answer**: 
- The `ref()` function creates relationships between models by looking up the name of the table or view in the schema
- We use it because it allows dbt to automatically manage the dependencies

### Q3b: Incremental Materialization (2 pts) 
**Question**: What does `materialized='incremental'` mean? How does it differ from `materialized='table'`?

**My Answer**:
- It tells dbt to only insert or update the records that have changed
- It differs because table materialization drops and recreates the table every time, which is slow and more resource intensive

### Q3c: Incremental Logic (2 pts)
**Question**: In plain English, what does the `{% if is_incremental() %}` WHERE clause do? When would it NOT be applied?

**My Answer**:
- The clause tells dbt to look for new data by filtering for rows where reported_date is greater than the maximum date already in the table
- It would not be applicable during the very first run when the table doesn't exist yet

### Q3d: Data Tests (2 pts)
**Question**: The YAML defines 'unique' and 'not_null' tests on the id column. What happens during 'dbt test' if two rows have the same id value?

**My Answer**:
- The test command will return a failure or error status

### Q3e: Adding New County (2 pts)
**Question**: A new county (Bungoma) has a staging model called `stg_bungoma_locations`. What change would you make to include it?

**My Answer**:
- You need to update the WITH source_data CTE in the int_locations.sql file to add:
  ```sql
  UNION ALL
  SELECT * FROM {{ ref('stg_bungoma_locations') }}
  ```

---
## by gregory