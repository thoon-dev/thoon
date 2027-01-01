# Thoon Updater Check

Checks the auto-update setup of a desktop or command-line app in every pull request. It needs no Thoon account, no API key and no secrets, and it works wherever your updates are hosted.

It looks at:

- **Updater settings** of Electron, Tauri, Sparkle, Velopack, Squirrel and others: addresses without `https://`, a missing Tauri public key, macOS targets that electron-updater cannot update from.
- **Signing keys and secrets** that are in the repository.
- **A feed file** from your build, such as `latest.yml`, `latest.json` or `appcast.xml`.
- **A live feed**, the way installed apps get it, including whether each file downloads and has the size that the feed says.

## Pull requests

```yaml
name: Updater check
on: pull_request

permissions:
  contents: read

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: thoon-dev/thoon/actions/check@main
```

If the app is in a subfolder, set `working-directory: apps/desktop`. Only that folder is checked then, also for keys.

To check a feed that your build wrote, run this after the build and add `feed: dist/latest-mac.yml`.

## Code Scanning

```yaml
permissions:
  contents: read
  security-events: write

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: thoon-dev/thoon/actions/check@main
        with:
          sarif-file: updater-check.sarif
      - uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: updater-check.sarif
```

## Live feed

```yaml
on:
  schedule:
    - cron: "0 6 * * *"

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: thoon-dev/thoon/actions/check@main
        with:
          live-url: https://updates.example.com/latest-mac.yml
```

It downloads no files, so it does not check their hashes or signatures.

## Inputs

| Input | Default | Purpose |
| :--- | :--- | :--- |
| `working-directory` | `.` | Folder of the app |
| `feed` | | Feed file to check, relative to `working-directory` |
| `live-url` | | Public feed to check. Must use `https://` |
| `audit-keys` | `true` | Look for private keys and secrets |
| `sarif-file` | | Where to write SARIF 2.1.0, relative to the repository |
| `fail-on-warnings` | `false` | Fail on warnings too |
| `write-summary` | `true` | Write the result to the job summary |

## Outputs

| Output | Value |
| :--- | :--- |
| `ok` | `true` or `false` |
| `errors`, `warnings` | How many there are |
| `format` | Format of the feed, such as `electron`. Empty when no feed was checked or recognized |

The step fails on errors. The outputs, the summary and the SARIF file are written before that, so later steps with `if: always()` can use them.

It installs Bun 1.5.0, which stays on the `PATH` for the later steps of the job.
