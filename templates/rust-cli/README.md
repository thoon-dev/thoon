# Rust command-line tool

Builds your tool for macOS, Linux and Windows when you push a tag, and gives people one command to install and update it.

```bash
# macOS and Linux
curl -fsSL https://api.thoon.dev/u/acme/mytool/install.sh | sh
```

```powershell
# Windows
irm https://api.thoon.dev/u/acme/mytool/install.ps1 | iex
```

The script picks the build for the system, checks its SHA-256, and installs it to `~/.local/bin` or `%LOCALAPPDATA%\Programs\mytool`. Set `THOON_INSTALL_DIR` to use another folder. The checksum finds a damaged download. It does not prove who made the file: [sign your archives](https://thoon-docs.thoon.workers.dev/updaters/cli-installers#sign-your-files) for that.

| File | What to do with it |
| --- | --- |
| `thoon.json` | Copy it to the root of the repository |
| `.github/workflows/release.yml` | Copy it to the same path, and set `BIN` |

## 1. Create the project

[Install the CLI](https://thoon-docs.thoon.workers.dev/quickstart#1-install-the-cli), then run:

```bash
thoon login
thoon projects create mytool
```

If you choose another name, change it in `thoon.json` and the workflow.

## 2. Trust the repository

```bash
thoon oidc create --name github-release --provider github \
  --subject 'repo:acme/mytool:ref:refs/tags/*'
```

This also matches the subject with numeric IDs, `repo:acme@123456/mytool@456789:ref:refs/tags/...`, which GitHub sends for repositories created, renamed or transferred after July 15, 2026. We recommend that you also pin the repository's ID, which stays the same when a name changes hands: add `--claim repository_id=<id>`, with the ID from `gh api repos/acme/mytool --jq .id`.

In GitHub, open **Settings**, then **Secrets and variables**, then **Actions**, and add these variables:

| Variable | Value |
| --- | --- |
| `THOON_WORKSPACE_ID` | `ten_...`, from `thoon whoami` |
| `THOON_OIDC_POLICY_ID` | `pol_...`, from the command above |

## 3. Release

Set the same version in `Cargo.toml`, update `Cargo.lock`, and push the tag:

```bash
git tag v1.0.0
git push origin v1.0.0
```

## 4. Check it

```bash
curl -fsSL https://api.thoon.dev/u/acme/mytool/install.sh | THOON_INSTALL_DIR=/tmp/mytool sh
/tmp/mytool/mytool --version
```

Each release goes to everyone. The install scripts cannot send a device ID, so a small rollout is not reliable here. Use a `beta` channel to test first: publish with `channel: beta`, and install from `/ch/beta/install.sh`.

## 5. Add package managers

`thoon distribute` writes the files for Homebrew, Scoop and WinGet from a published release. You submit them yourself.

```bash
thoon distribute add homebrew mytool --repo acme/homebrew-tap --mode pr
thoon distribute add scoop mytool --repo acme/scoop-bucket --mode pr
thoon distribute add winget Acme.MyTool --mode pr

thoon distribute generate homebrew --kind formula --license MIT --out ../homebrew-tap
thoon distribute generate scoop --license MIT --out ../scoop-bucket
thoon distribute generate winget --license MIT --out ../winget-pkgs

thoon distribute check
```

These files name download addresses that must not expire, so first connect a bucket with a [permanent address](https://thoon-docs.thoon.workers.dev/hosting/storage#permanent-addresses-for-package-managers).

## Check pull requests

Add `.github/workflows/updater-check.yml` to lint updater settings and audit for leaked keys on every PR (no account required):

```yaml
name: Updater check
on: [pull_request]
permissions: { contents: read }
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { persist-credentials: false }
      - uses: thoon-dev/thoon/actions/check@v1
```

## Leave

```bash
thoon export-static --with-files --base-url https://dl.example.com/mytool --out ./static
```

This writes the install scripts and archives for your own server. [How to move](https://thoon-docs.thoon.workers.dev/hosting/leave-thoon).

If something fails, look up the message in [updater errors](https://thoon-docs.thoon.workers.dev/reference/updater-errors#shell-and-powershell-installers).
