# Kovallent for VS Code

Shows [Kovallent](https://github.com/kovallent/kovallent) findings as editor
diagnostics: missing contract parameters (KV001), hardcoded credentials
(KV002), pinned infrastructure (KV003) and naming rules (KV004), in Python,
notebooks, config files and dbt SQL models.

**It needs Kovallent installed and never downloads it.** The extension runs the
`kov` on your `PATH` (or in `kovallent.path`), so the editor and your
pre-commit hook run the same `kov`. It needs **Kovallent 0.9.0 or later**, and
**0.14.0 or later** to check dbt SQL models.

**No network, no telemetry.** The extension makes no network calls and
collects nothing. Kovallent itself makes no network calls either. The only
links it opens are the ones you click: a rule's documentation on GitHub, or
Kovallent's install guide.

![A captioned walkthrough of Kovallent in VS Code on samples/deploy.py: open the file, read the squiggles and the status bar, hover a finding, see the Problems panel, then apply kov fix after its dry-run preview and review the diff](media/demo.gif)

## Renamed from kv-cli

kv-cli is now Kovallent, and its package is `kovallent` (0.18.0). From 0.2.0 the extension runs `kov`. With `kovallent.path` unset it falls back to `kv-cli` on `PATH`, so an install from before the rename keeps working. The extension ID stays `kovallent.kv-cli-vscode`, so your installed copy keeps updating.

## Install Kovallent first

```bash
pip install kovallent
```

`uv tool install kovallent` and `brew install kovallent/tap/kovallent` work too. See
[Kovallent's install guide](https://github.com/kovallent/kovallent#quickstart). If
the extension can't find Kovallent, it says so once, with a button that copies
`pip install kovallent` and one that opens the install guide, and runs nothing.

## What it shows

- **One diagnostic per finding**, read from `kov audit --format json`, the
  only interface the extension reads. Kovallent reports a line, not a column, so
  each diagnostic covers its line from the first to the last non-whitespace
  character. `error` is an Error and `warning` a Warning, as Kovallent emits
  them: the extension never applies `--strict`. The message is the finding's
  `message`, with its `detail` on a second line. The code (KV001 to KV004)
  links to the rule's page at your Kovallent version. KV002 details arrive
  redacted from Kovallent and are shown as they are.
- **Files Kovallent could not fully check.** A file in the payload's
  `run.skipped` gets an Information diagnostic at line 1 giving the reason
  (`syntax_error`, `sql_not_parsed` or `unreadable`). It is never shown as
  clean.
- **A status bar item for the active file**, from that file's `run.files`
  entry. Click it to open the Problems panel.

  | Wording | When |
  | --- | --- |
  | `kov: 2 errors, 1 warning` | The file has findings |
  | `kov: clean (2 enforced)` | No findings; 2 functions were under the contract |
  | `kov: nothing enforced` | No findings, but no function in it is under the contract |
  | `kov: credentials only` | No findings in a YAML, `.env*`, TOML, INI/cfg, JSON file or notebook, which Kovallent checks for credentials only |
  | `kov: clean (SQL model)` | No findings in a dbt SQL model |
  | `kov: skipped (syntax_error)` | Kovallent did not fully check it |
  | `kov: could not audit` | Kovallent failed (exit 2 or 3) |

  It never says "compliant" about a single file: that word belongs to Kovallent's
  run-level `PASS`.

## When it runs

- **On open and on save, never on a keystroke**, for the files Kovallent scans:
  Python, YAML, `.env*`, TOML, INI/cfg, JSON, notebooks and `.sql`. Saves are
  debounced to 300 ms per file, and a run that a newer one supersedes is
  cancelled.
- Each run is `kov audit --format json -- <file>`, with the workspace folder
  as the working directory, so Kovallent finds the nearest `.kovallent.yaml`
  itself. `--config` is passed only if you set `kovallent.config`.
- A `.sql` file is checked only when it is a dbt model, under the model or
  snapshot paths of the nearest `dbt_project.yml`. Any other `.sql` file shows
  `kov: not a dbt model`.
- **Kovallent: Audit workspace** (Command Palette) runs Kovallent once over each
  workspace folder and fills the Problems panel. It never runs on its own.

Kovallent's exit codes are handled one by one:

| Exit | Meaning | What the extension does |
| --- | --- | --- |
| 0 | Compliant | Shows the payload |
| 1 | Findings | Shows the payload. This is not an error |
| 2 | Tool error | Shows Kovallent's message in one error notification, clears the file's diagnostics and adds one at line 1: *kov could not audit this file* |
| 3 | Contract drift | Only possible with `--expect-contract`, which the extension never passes. Treated as a tool error |

## Applying fixes

On a KV001 or KV002 diagnostic, the quick fix **Apply kov fix to this file**:

1. saves the file if it has unsaved changes;
2. runs `kov fix --dry-run -- <file>` and opens its output beside the editor;
3. asks you to confirm, listing each `manual:` line that `fix` leaves for a
   person, exactly as Kovallent printed it;
4. only then runs `kov fix -- <file>`. Kovallent writes the file (and its
   `.kvbak` backup), and VS Code reloads it from disk. The extension never
   edits the buffer itself.

Cancelling at step 3 writes nothing. After a fix, **Show diff** compares the
file before and after. KV003 and KV004 never get a fix action, because
`kov fix` never rewrites them.

## Settings

| Setting | Default | Description |
| --- | --- | --- |
| `kovallent.path` | empty | Path to the `kov` executable. Empty means `kov` on `PATH`. A relative path resolves against the first workspace folder; `~` and `${workspaceFolder}` are expanded. |
| `kovallent.config` | empty | Contract file passed as `--config`. Empty passes nothing, so Kovallent finds the nearest `.kovallent.yaml`. |

The Kovallent output channel logs every `kov` command line the extension
runs, with its exit code.

## Workspace trust

In an untrusted workspace (Restricted Mode), the extension has limited
support: a workspace-level `kovallent.path` is ignored, because a cloned
repository could point it at any program. The user-level `kovallent.path`, or
`kov` on `PATH`, still runs, since Kovallent only reads files.

## Development

```bash
npm ci
npm test            # on Linux without a display: xvfb-run -a npm test
```

`npm test` builds the extension with esbuild and runs it in VS Code with
`@vscode/test-electron`, three times: with a fake `kov` on `PATH`, with no
Kovallent at all, and in an untrusted workspace. The fake
(`test/fake-kov/kov`) replays payloads recorded from real Kovallent 0.14.0
runs on [`samples/`](samples/README.md), committed under
`test/fixtures/recorded/`. To record them again:

```bash
KV_CLI=/path/to/kov-0.14.0 npm run record-fixtures
```

## License

[MIT](LICENSE)
