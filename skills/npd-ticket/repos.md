# Repos the NPD agents work in

GitHub org: `fieldin`. The code check reads every repo at **`origin/<base>`**, the branch the agents
branch from, never the local clone's current branch.

| Repo | Base branch | Agents may |
|---|---|---|
| `Project_N` | `fxn_integration` | change (branch, commit, PR) |
| `Project_N_bootloader` | `fxn_integration` | change (always asks for plan approval first) |
| `FX-bringup` | `master` | change |
| `n-project-monitor` | `master` | change (device dashboard: FastAPI backend + React frontend; a merge deploys nothing) |
| `logger_client` | `main` | change (telemetry/log schema + generator; submodule of `Project_N` and `logs_receiver`) |
| `Fieldin_config_tool` | `master` | not yet (later phase): file the ticket, agents won't pick it up |
| `logs_receiver` | `main` | change (server that decodes device logs; a merge deploys nothing) |
| `fld-gateway` | `main` | not yet (later phase) |

A schema change touches three repos: one ticket covering `logger_client` first, then the submodule
bump in both `Project_N` and `logs_receiver` once the `logger_client` PR is merged.

Any other repo (e.g. `Project_N_zephyr`, which is out of scope): warn the person that the agents
won't work there before writing the ticket.

## Reading code at the base branch

With a local clone: `git -C <clone> fetch origin <base>` then `git -C <clone> show origin/<base>:<path>`
and `git -C <clone> grep -n <pattern> origin/<base> -- <path>`.
Without one (never `gh search code`: it only searches the default branch, which for `Project_N` is
`master` and for `Project_N_bootloader` is `main`, not the base):
- list paths: `gh api "repos/fieldin/<repo>/git/trees/<base>?recursive=1" --jq '.tree[].path'`
- read a file: `gh api "repos/fieldin/<repo>/contents/<path>?ref=<base>" --jq .content | base64 -d`
- or, to search many files: `git clone --depth 1 --branch <base> https://github.com/fieldin/<repo>.git <tmpdir>`
  and `git -C <tmpdir> grep -n <pattern>`; delete the temp dir afterwards.
Quote URLs with `?` (zsh treats it as a glob).
