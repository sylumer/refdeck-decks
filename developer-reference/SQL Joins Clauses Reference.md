---
theme: default
version: 1.0
tags: [sql, database, joins, reference]
plugins: [com.thoughtasylum.callout]
---

# SQL Joins & Clauses Reference

Join types with visual set diagrams, clause execution order, and where MySQL/PostgreSQL/SQLite/SQL Server syntax diverges.

## Join types — hover to see what's returned

Two tables, `A` and `B`. Hover (or tap) a join name to highlight which rows it returns.

<div id="sqlJoins" class="refdeck-sj-wrap">
  <div class="refdeck-sj-list" role="list">
    <button type="button" class="refdeck-sj-item" data-join="inner">INNER JOIN</button>
    <button type="button" class="refdeck-sj-item" data-join="left">LEFT JOIN</button>
    <button type="button" class="refdeck-sj-item" data-join="right">RIGHT JOIN</button>
    <button type="button" class="refdeck-sj-item" data-join="full">FULL OUTER JOIN</button>
    <button type="button" class="refdeck-sj-item" data-join="leftonly">LEFT JOIN … WHERE B IS NULL</button>
    <button type="button" class="refdeck-sj-item" data-join="cross">CROSS JOIN</button>
  </div>
  <div class="refdeck-sj-visual">
    <svg viewBox="0 0 260 160" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
      <path id="sjRegionLeft" class="refdeck-sj-region"
        d="M35,80 A65,65 0 1,0 165,80 A65,65 0 1,0 35,80
           M130,22.34 A65,65 0 0,1 130,137.66 A65,65 0 0,1 130,22.34" fill-rule="evenodd" />
      <path id="sjRegionRight" class="refdeck-sj-region"
        d="M95,80 A65,65 0 1,0 225,80 A65,65 0 1,0 95,80
           M130,22.34 A65,65 0 0,1 130,137.66 A65,65 0 0,1 130,22.34" fill-rule="evenodd" />
      <path id="sjRegionOverlap" class="refdeck-sj-region"
        d="M130,22.34 A65,65 0 0,1 130,137.66 A65,65 0 0,1 130,22.34" />
      <circle cx="100" cy="80" r="65" class="refdeck-sj-outline" />
      <circle cx="160" cy="80" r="65" class="refdeck-sj-outline" />
      <text x="55" y="45" class="refdeck-sj-label">A</text>
      <text x="205" y="45" class="refdeck-sj-label">B</text>
    </svg>
<div id="sqlJoinsDesc" class="refdeck-sj-desc">Hover a join type above.</div>
  </div>
</div>

<style>
.refdeck-sj-wrap {
  display: flex;
  gap: 1em;
  flex-wrap: wrap;
  align-items: flex-start;
  margin: 0.75em 0 1em;
  padding: 0.8em;
  border-radius: 8px;
  background: rgba(127, 127, 127, 0.08);
  border: 1px solid rgba(127, 127, 127, 0.18);
}
.refdeck-sj-list {
  display: flex;
  flex-direction: column;
  gap: 0.4em;
  min-width: 12em;
}
.refdeck-sj-item {
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  font-size: 0.9em;
  text-align: left;
  padding: 0.4em 0.6em;
  border-radius: 6px;
  border: 1px solid rgba(127, 127, 127, 0.3);
  background: rgba(127, 127, 127, 0.05);
  color: inherit;
  cursor: pointer;
}
.refdeck-sj-item:hover,
.refdeck-sj-item:focus-visible,
.refdeck-sj-item.refdeck-sj-active {
  background: rgba(59, 130, 246, 0.25);
  border-color: rgba(59, 130, 246, 0.6);
  outline: none;
}
.refdeck-sj-visual {
  flex: 1;
  min-width: 220px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5em;
}
.refdeck-sj-visual svg {
  width: 100%;
  max-width: 260px;
  height: auto;
}
.refdeck-sj-outline {
  fill: none;
  stroke: rgba(127, 127, 127, 0.5);
  stroke-width: 1.5;
}
.refdeck-sj-region {
  fill: rgba(127, 127, 127, 0.08);
  stroke: none;
  transition: fill 0.15s ease;
}
.refdeck-sj-region.refdeck-sj-on {
  fill: rgba(59, 130, 246, 0.55);
}
.refdeck-sj-label {
  font-size: 16px;
  font-weight: 700;
  fill: currentColor;
  opacity: 0.8;
}
.refdeck-sj-desc {
  font-size: 0.9em;
  text-align: center;
  min-height: 2.6em;
  opacity: 0.9;
  line-height: 1.35;
}
</style>

<script>
(function () {
  var items = document.querySelectorAll('#sqlJoins .refdeck-sj-item');
  var regionLeft = document.getElementById('sjRegionLeft');
  var regionRight = document.getElementById('sjRegionRight');
  var regionOverlap = document.getElementById('sjRegionOverlap');
  var desc = document.getElementById('sqlJoinsDesc');
  if (!items.length) return;

  var INFO = {
    inner: { regions: ['overlap'], text: 'Only rows where the join condition matches in both tables — the intersection.' },
    left: { regions: ['left', 'overlap'], text: 'Every row from A, matched rows from B (NULLs where no match exists).' },
    right: { regions: ['right', 'overlap'], text: 'Every row from B, matched rows from A (NULLs where no match exists).' },
    full: { regions: ['left', 'overlap', 'right'], text: 'Every row from A and every row from B — matched where possible, NULLs elsewhere.' },
    leftonly: { regions: ['left'], text: 'A LEFT JOIN filtered to rows with no match in B — "what is in A but not B" (anti-join).' },
    cross: { regions: ['left', 'overlap', 'right'], text: 'Every row of A paired with every row of B — a Cartesian product, not a set relationship at all (no join condition).' }
  };

  function setRegion(el, name, active) {
    el.classList.toggle('refdeck-sj-on', active.indexOf(name) !== -1);
  }

  function apply(join) {
    var info = INFO[join];
    if (!info) return;
    setRegion(regionLeft, 'left', info.regions);
    setRegion(regionOverlap, 'overlap', info.regions);
    setRegion(regionRight, 'right', info.regions);
    desc.textContent = info.text;
    for (var i = 0; i < items.length; i++) {
      items[i].classList.toggle('refdeck-sj-active', items[i].getAttribute('data-join') === join);
    }
  }

  for (var i = 0; i < items.length; i++) {
    items[i].addEventListener('mouseenter', function (e) {
      apply(e.currentTarget.getAttribute('data-join'));
    });
    items[i].addEventListener('focus', function (e) {
      apply(e.currentTarget.getAttribute('data-join'));
    });
    items[i].addEventListener('click', function (e) {
      apply(e.currentTarget.getAttribute('data-join'));
    });
  }

  apply('inner');
})();
</script>

## Join syntax

```sql
SELECT o.id, c.name
FROM orders AS o
INNER JOIN customers AS c ON o.customer_id = c.id;

SELECT o.id, c.name
FROM orders AS o
LEFT JOIN customers AS c ON o.customer_id = c.id;

SELECT o.id, c.name
FROM orders AS o
RIGHT JOIN customers AS c ON o.customer_id = c.id;

SELECT o.id, c.name
FROM orders AS o
FULL OUTER JOIN customers AS c ON o.customer_id = c.id;

-- Rows in customers with no matching order (anti-join)
SELECT c.*
FROM customers AS c
LEFT JOIN orders AS o ON o.customer_id = c.id
WHERE o.id IS NULL;

-- Every combination of size x colour
SELECT s.size, col.colour
FROM sizes AS s
CROSS JOIN colours AS col;
```

{callout type="warning" title="Not every database has RIGHT and FULL OUTER JOIN"}
- **MySQL** has no `FULL OUTER JOIN`. Emulate it by combining a `LEFT JOIN` and a `RIGHT JOIN` with `UNION`.
- **SQLite** added `RIGHT JOIN` and `FULL OUTER JOIN` in version 3.39 (2022). On older SQLite, swap the table order and use `LEFT JOIN` instead of `RIGHT JOIN`, and emulate `FULL OUTER JOIN` with two `LEFT JOIN`s (tables swapped in the second) combined with `UNION`.
{/callout}

## Clause order — written vs. executed

SQL clauses are **written** in this order:

```sql
SELECT   [DISTINCT] columns
FROM     table
JOIN     ...
WHERE    row_condition
GROUP BY grouping_columns
HAVING   group_condition
ORDER BY sort_columns
LIMIT    row_count
```

But the database **evaluates** them in a different order — this is why you can't reference a `SELECT` alias in `WHERE`, but you often can in `ORDER BY`:

1. `FROM` / `JOIN` — build the working row set
2. `WHERE` — filter individual rows
3. `GROUP BY` — collapse rows into groups
4. `HAVING` — filter groups (post-aggregation; this is why `HAVING` can use aggregate functions like `COUNT(*)` and `WHERE` generally can't)
5. `SELECT` — compute the output columns/aliases
6. `DISTINCT` — remove duplicate result rows
7. `ORDER BY` — sort the result
8. `LIMIT` / `OFFSET` — trim to the requested page

```sql
SELECT department, COUNT(*) AS staff_count
FROM employees
WHERE active = true
GROUP BY department
HAVING COUNT(*) > 5
ORDER BY staff_count DESC
LIMIT 10;
```

## Cross-dialect divergence

### Row limiting

| Dialect               | Syntax                                                                |
| :-------------------- | :-------------------------------------------------------------------- |
| MySQL                 | `LIMIT 10` (or `LIMIT 10 OFFSET 20`)                                  |
| PostgreSQL            | `LIMIT 10 OFFSET 20`                                                  |
| SQLite                | `LIMIT 10 OFFSET 20` (same as PostgreSQL/MySQL)                       |
| SQL Server            | `SELECT TOP 10 ...` (no `OFFSET` without `ORDER BY ... OFFSET/FETCH`) |
| SQL Server (standard) | `ORDER BY col OFFSET 20 ROWS FETCH NEXT 10 ROWS ONLY`                 |

```sql
-- SQL Server: top 10, no offset support
SELECT TOP 10 * FROM employees ORDER BY hired_at DESC;

-- SQL Server: paginated, requires ORDER BY
SELECT * FROM employees
ORDER BY hired_at DESC
OFFSET 20 ROWS FETCH NEXT 10 ROWS ONLY;
```

### String concatenation

| Dialect    | Syntax                                                                        |
| :--------- | :---------------------------------------------------------------------------- |
| MySQL      | `CONCAT(a, b)` — `\|\|` means logical OR unless `PIPES_AS_CONCAT` mode is set |
| PostgreSQL | `a \|\| b` (also has `CONCAT(a, b)`)                                          |
| SQLite     | `a \|\| b`                                                                    |
| SQL Server | `a + b` (also has `CONCAT(a, b)`, which is NULL-safe unlike `+`)              |

{callout type="tip" title="NULL-safe concatenation"}
`a + b` (SQL Server) and `||` (PostgreSQL, SQLite) return `NULL` if *any* operand is `NULL`. `CONCAT()` varies: MySQL returns `NULL` if any argument is `NULL`, while PostgreSQL, SQL Server and SQLite treat a `NULL` argument as empty.
{/callout}

### Identifier quoting

| Dialect    | Quote character                                                               |
| :--------- | :---------------------------------------------------------------------------- |
| MySQL      | `` `backticks` `` (or double quotes in ANSI_QUOTES mode)                      |
| PostgreSQL | `"double quotes"`                                                             |
| SQLite     | `"double quotes"` (also accepts backticks and `[brackets]` for compatibility) |
| SQL Server | `[square brackets]` (also accepts double quotes)                              |

### Auto-increment primary keys

| Dialect    | Syntax                                                                         |
| :--------- | :----------------------------------------------------------------------------- |
| MySQL      | `id INT AUTO_INCREMENT PRIMARY KEY`                                            |
| PostgreSQL | `id SERIAL PRIMARY KEY` (or `GENERATED ALWAYS AS IDENTITY` per SQL standard)   |
| SQLite     | `id INTEGER PRIMARY KEY` (autoincrements by default when it's the rowid alias) |
| SQL Server | `id INT IDENTITY(1,1) PRIMARY KEY`                                             |

### Boolean type

| Dialect    | Notes                                                         |
| :--------- | :------------------------------------------------------------ |
| MySQL      | `BOOLEAN` is an alias for `TINYINT(1)` — no true boolean type |
| PostgreSQL | Real `BOOLEAN` type, literals `TRUE`/`FALSE`                  |
| SQLite     | No boolean type — stores `0`/`1` as integers                  |
| SQL Server | No boolean type — uses `BIT` (`0`/`1`)                        |
