# Contributing

Each member owns one part. Work in your own branch and open a pull request.

## Branch names

One branch per person, named `part-N-firstname`:

- `part-1-mohamed-hussein`
- `part-2-mohamed-essam`
- `part-3-abdullah-hamada`
- `part-4-abdelaziz-ahmed`
- `part-5-basant-saleh`
- `part-6-mariam-mohamed`

## What you may change

- Your own file under `docs/`, the one named after your part.
- Your own row in the README team table.

Nothing else: no one else's docs file, no notebooks, no README prose, no other rows.

## Pull request title

`Part N — <title>`, for example `Part 1 — Data and cleaning`.

## Rules

- Never put passwords or connection strings in a notebook or a file.
- Do not commit the dataset or its outputs: `online_retail.csv`, `*.xlsx`, `*.joblib`, `*.pkl` are ignored on purpose. The notebooks load the data themselves.
- Clear a notebook's outputs before committing if they make the diff hard to read.
