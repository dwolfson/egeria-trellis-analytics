# Contributing to egeria-trellis-analytics

You can add an analysis of your own in two ways:

- **Keep it in your own package.** Install it beside this library, and Resource Explorer and the Egeria Portal find it. You
  don't need a pull request or our agreement.
- **Contribute it here**, so that everybody who installs the library gets it.

Start with the first. A finished package is also the easiest thing for us to review.

## Routine or step?

| | A routine | A step |
|---|---|---|
| What it does | counts or summarises what is already stored | measures one thing in a survey, for example once per table |
| Who runs it | the Portal, a notebook, or Python code that calls it | Resource Explorer, beside its own steps |
| Where to contribute it | this repository | [odpi/egeria-trellis](https://github.com/odpi/egeria-trellis), under `packages/trellis-analytics/examples/steps/` |
| How to write one | below | the [step tutorial](https://github.com/odpi/egeria-trellis/blob/main/packages/trellis-analytics/docs/TUTORIAL-ADD-AN-ANALYTIC-STEP-2026-10-30.md); copy `database_staleness` |

## Add your own routine

A small package with two files is enough:

```
my-analytics/
  pyproject.toml
  my_analytics.py
```

`my_analytics.py` holds the function and its manifest, which describes it:

```python
from trellis_analytics import Envelope, ResultState
from trellis_analytics.manifest import RoutineManifest


def empty_tables(row_counts: dict[str, int] | None = None) -> dict:
    """How many tables have no rows. `row_counts` is None when nobody has counted them."""
    if row_counts is None:
        envelope = Envelope(result_state=ResultState.NOT_ESTABLISHED, result_state_reason="the rows were never counted")
        return {"envelope": envelope.model_dump(mode="json"), "empty": None}
    empty = sorted(name for name, rows in row_counts.items() if rows == 0)
    state = ResultState.MEASURED if empty else ResultState.NOTHING_FOUND
    return {"envelope": Envelope(result_state=state).model_dump(mode="json"), "empty": empty}


EMPTY_TABLES = RoutineManifest(
    name="empty_tables",
    function="my_analytics.empty_tables",
    description="Which tables have no rows, from row counts that are already stored.",
    returns="dict (envelope, and the names of the empty tables)",
    source="ods",
    version="0.1.0",
    resource_types=["database"],
)
```

`pyproject.toml` lists the manifest as an entry point. That is what registers it:

```toml
[project]
name = "my-analytics"
version = "0.1.0"
dependencies = ["egeria-trellis-analytics"]

[project.entry-points."pyegeria.analytics"]
empty_tables = "my_analytics:EMPTY_TABLES"

[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
include = ["my_analytics.py"]
```

Install it in the environment where the Portal, Resource Explorer or your notebook runs, then check that it is found:

```bash
pip install -e my-analytics
python -c "from trellis_analytics.discovery import discover; print(sorted(discover()))"
```

`empty_tables` is in the list, so a report spec can now use it by that name. The report reads the state from the
`envelope`, which is why the function returns it as plain data (`model_dump`).

If your routine needs data that Resource Explorer holds, ask for it through a reader instead of opening the database
yourself. See "Writing a routine" in the [README](README.md#writing-a-routine).

## What every analysis must do

- **Say how to read its result**, with one of the four states: `measured`, `nothing_found`, `not_established` or
  `not_applicable`. "We found none" and "we couldn't look" are different answers. The last two need a reason.
- **Only read.** An analysis doesn't change the resource, Resource Explorer's data or Egeria.
- **Leave out private data**: no passwords, and no rows of somebody's data in a result or a test.

## Contribute it here

1. **Open an [issue](https://github.com/odpi/egeria-trellis-analytics/issues) first.** Say which question your analysis answers,
   for whom, and what it reads. We can tell you early if something like it exists.
2. **Fork the repository and make a branch.** Put the function in `src/trellis_analytics/routines/`, its manifest in
   `src/trellis_analytics/manifests.py`, and the entry point in `pyproject.toml`. `curation_coverage` is the example to follow.
   It also has a declaration, which says what its results are.
3. **Don't import `resource_explorer`.** The library also runs where Resource Explorer isn't installed.
4. **Add tests** for each state your analysis can return. They must run without Egeria, Postgres or Resource Explorer.
5. **Add it to the README's "What ships" table and to `CHANGELOG.md`.**
6. **Run the tests:**

   ```bash
   uv venv -p 3.13
   uv pip install -e ".[dev]"
   uv run --no-sync pytest -q
   ```

7. **Sign off your commits** with `git commit -s`. This certifies the
   [Developer Certificate of Origin](https://developercertificate.org/), and a check on the pull request looks for it.
8. **Open the pull request.** The checks run on Python 3.12 and 3.13, with the oldest pyegeria we support and the newest.

The code is under the [Apache License 2.0](LICENSE), and so is what you contribute.
