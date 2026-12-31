# Financial Planning

Educational retirement savings, tax-lot harvesting, and housing cost planning models.

These tools are educational planning models, not tax or financial advice.

## Tools

- `savings.py` — compare priority orders for emergency fund, Roth IRA, solo
  401(k), Roth 401(k), taxable brokerage, and HSA contributions, including
  Monte Carlo projections and retirement success estimates.

  ```sh
  ./savings.py savings.example.toml
  ```

- `harvest.py` — read brokerage tax-lot CSV exports from Schwab, Fidelity, or
  Vanguard and recommend tax-gain and tax-loss harvesting candidates using a
  `savings.py` TOML configuration.

  ```sh
  ./harvest.py savings.example.toml lots.csv
  ```

- `condos.py` — compare renting, buying a condo, or buying a house across
  scenarios with Monte Carlo trials.

  ```sh
  ./condos.py condos.toml
  ```

Copy `savings.example.toml` to `savings.toml` and edit it for your own inputs.
`savings.toml` is ignored by Git. `condos.toml` is an example scenario file.

## Requirements

- Python 3.11+ (or `tomli` on older Python versions)
- `tabulate`
- `pytest` for the test suite

## Tests

```sh
python3 -m pytest -q
```

## Fish completions

The source checkout includes Fish completions under `completions/fish/`. Add
that directory to `fish_complete_path` to autoload them:

```fish
set -a fish_complete_path /path/to/financial-planning/completions/fish
```

## License

BSD 3-Clause
