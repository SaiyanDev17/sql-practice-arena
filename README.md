# SQL Practice Arena

Interactive SQL practice site built around the Gate Smashers video
[Complete SQL Interview Questions in One Shot | Placement Revision](https://youtu.be/YdoR3bGAEx4),
plus extra practice questions.

- 43 questions: SELECT, WHERE, ORDER BY/LIMIT, aggregates & GROUP BY/HAVING,
  JOINs (inner / left / self), subqueries & UNION, an extra Students set,
  window functions (RANK / DENSE_RANK / ROW_NUMBER / running totals), and
  DELETE / DROP / TRUNCATE / UPDATE questions graded on the resulting table state
- Every question runs on its own fresh disposable database, so DROP/DELETE in
  one question never affects others; reloading restores all tables. The
  Playground has a Reset Database button for the same reason
- Each question shows its tables with live data
- Your query runs on a real SQLite database in the browser (SQL.js) and is
  graded instantly against the expected result
- Wrong answers show the difference, expected vs your output, and the
  corrected query with an explanation
- Progress is saved in localStorage; a free-form Playground tab is included

## Run locally

```powershell
python -m http.server 8000
```

Then open http://localhost:8000

Deployed with GitHub Pages from the `main` branch.
