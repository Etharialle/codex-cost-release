# Codex Cost

> A local terminal dashboard for understanding where your Codex tokens went.

![Codex Cost summary screen](assets/tui-summary.svg)

[![Release](https://img.shields.io/github/v/release/Etharialle/codex-cost-release?label=download)](https://github.com/Etharialle/codex-cost-release/releases/latest)
![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-2ea043)
![Local only](https://img.shields.io/badge/data-local%20only-blue)
![Rust](https://img.shields.io/badge/built%20with-Rust%20%2B%20ratatui-orange)

Codex Cost reads your local Codex session logs and turns them into a fast terminal UI:

- Token usage by day, week, month, and year
- Usage by project, session, and model
- Estimated cost from embedded, local, or live pricing
- Focus metrics for tokens, cost, and sessions
- CSV and Markdown exports
- No account login, no upload, no server

## Download

Grab the latest binary from the [Releases page](https://github.com/Etharialle/codex-cost-release/releases/latest).

| Platform | File |
| --- | --- |
| Windows x86_64 | `codex-cost-windows-x86_64.exe` |
| Linux x86_64 | `codex-cost-linux-x86_64` |
| macOS Intel | `codex-cost-macos-x86_64` |
| macOS Apple Silicon | `codex-cost-macos-arm64` |

On macOS and Linux, make the file executable after download:

```bash
chmod +x ./codex-cost-linux-x86_64
```

## Run

Launch the TUI:

```bash
./codex-cost-linux-x86_64
```

Windows PowerShell:

```powershell
.\codex-cost-windows-x86_64.exe
```

Print a plain summary:

```bash
./codex-cost-linux-x86_64 summary
```

Export a report:

```bash
./codex-cost-linux-x86_64 export --format markdown --output codex-cost-report.md
./codex-cost-linux-x86_64 export --format csv --output codex-cost-report.csv
```

## Screens

![Time rollups screen](assets/tui-time.svg)

![Projects and metrics screen](assets/tui-projects.svg)

## Controls

| Key | Action |
| --- | --- |
| `tab` or `right` | Next screen |
| `left` | Previous screen |
| `up` / `down` | Move selected row |
| `d` / `w` / `m` / `y` | Switch period to day, week, month, or year |
| `[` / `]` | Previous or next period |
| `z` / `x` | Previous or next focused metric |
| `c` or `t` | Cycle color theme |
| `/` | Filter preview |
| `1` through `5` | Jump to Summary, Time, Projects, Sessions, or Models |
| `q` or `esc` | Quit |

## Pricing

Codex Cost ships as a single executable with an embedded pricing table. You can also provide a local pricing file or fetch pricing at runtime:

```bash
./codex-cost-linux-x86_64 --pricing-source live summary
```

Live pricing requires network access and `curl`.

## Where It Looks

By default, Codex Cost reads local Codex logs from:

| OS | Default sessions folder |
| --- | --- |
| Windows | `%USERPROFILE%\.codex\sessions` |
| macOS/Linux | `~/.codex/sessions` |

Use a custom folder:

```bash
./codex-cost-linux-x86_64 --source /path/to/.codex/sessions
```

## Privacy

Codex Cost reads local files and calculates totals on your machine. It does not upload your Codex logs. Runtime pricing fetches only the public pricing page; use the embedded or file pricing source if you want fully offline runs.
