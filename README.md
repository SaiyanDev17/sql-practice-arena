# SQL Practice Arena

Interactive SQL practice site built around the Gate Smashers video
[Complete SQL Interview Questions in One Shot | Placement Revision](https://youtu.be/YdoR3bGAEx4),
plus extra practice questions.

- 32 questions: SELECT, WHERE, ORDER BY/LIMIT, aggregates & GROUP BY/HAVING,
  JOINs (inner / left / self), subqueries & UNION, and an extra Students set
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
