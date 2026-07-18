# fix-task-broken

This repository contains a task solution for parsing an Apache-style access log and producing a JSON summary report.

## Project structure

- `log-report/`
  - `instruction.md` - task instructions for the log-processing challenge.
  - `task.toml` - task metadata and runtime configuration.
  - `environment/` - environment artifacts and helper files.
  - `solution/solve.py` - Python solution that reads `/app/access.log` and writes `/app/report.json`.
  - `solution/solve.sh` - entrypoint script to execute the solution.
  - `tests/` - test and verification scripts.

## What it does

The solution reads an access log from `/app/access.log` and generates `/app/report.json` with:

- `total_requests`: total number of requests
- `unique_ips`: count of unique client IP addresses
- `top_path`: most frequently requested path

## Run locally

From the repository root:

```bash
cd /home/gaurav-jain/Downloads/fix-task-broken/log-report
bash solution/solve.sh
```

## Notes

- The repository is currently on the `master` branch.
- The GitHub remote is configured at `https://github.com/GauravJainEr/fix-task-broken.git`.
