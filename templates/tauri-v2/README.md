# Tauri v2 updates

Signed updates for macOS, Windows and Linux, published from GitHub Actions when you push a tag. You need a Tauri v2 app with the [updater plugin](https://v2.tauri.app/plugin/updater/).

| File | What to do with it |
| --- | --- |
| `tauri.conf.snippet.json` | Merge it into `src-tauri/tauri.conf.json` |
| `thoon.json` | Copy it to the root of the repository |
| `.github/workflows/release.yml` | Copy it to the same path |

## 1. Create a signing key

```bash
npx tauri signer generate -w ~/.tauri/myapp.key
```

Put the public key in `pubkey`. Save the private key and its password as the GitHub secrets `TAURI_SIGNING_PRIVATE_KEY` and `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`, and keep a backup of both. Without that key, installed copies can never update again.

## 2. Point the app at your feed

[Install the CLI](https://thoon-docs.thoon.workers.dev/quickstart#1-install-the-cli), then run:

```bash
thoon init --config
```

It signs you in, creates or picks the project, and shows the change before it writes anything. If your project is not called `desktop`, change `project` in the workflow too.

Do you own a domain? Use it from the first version, also [on the Free plan](https://thoon-docs.thoon.workers.dev/hosting/custom-domain#day-0-custom-domain-on-free-reverse-proxy).

## 3. Check the settings

```bash
thoon lint --strict
thoon audit --strict
```

Both work offline and without an account. The workflow runs them before each build.

## 4. Trust the repository

```bash
thoon oidc create --name github-release --provider github \
  --subject 'repo:acme/desktop-app:ref:refs/tags/*'
```

This also matches the subject with numeric IDs, `repo:acme@123456/desktop-app@456789:ref:refs/tags/...`, which GitHub sends for repositories created, renamed or transferred after July 15, 2026. We recommend that you also pin the repository's ID, which stays the same when a name changes hands: add `--claim repository_id=<id>`, with the ID from `gh api repos/acme/desktop-app --jq .id`.

In GitHub, open **Settings**, then **Secrets and variables**, then **Actions**, and add these variables:

| Variable | Value |
| --- | --- |
| `THOON_WORKSPACE_ID` | `ten_...`, from `thoon whoami` |
| `THOON_OIDC_POLICY_ID` | `pol_...`, from the command above |
| `THOON_ROLLOUT` | `100`, for the first release only |

The first release has to go to everyone, because there is no earlier one to offer the rest.

## 5. Release

Set the same version in `tauri.conf.json`, then push the tag:

```bash
git tag v1.0.0
git push origin v1.0.0
```

Delete `THOON_ROLLOUT` afterwards. Each later release then starts with 5% of devices, and you widen it yourself:

```bash
thoon rollout 1.1.0 25
thoon rollout 1.1.0 100
thoon halt 1.1.0 --reason "Crashes at launch"   # stops offering it
```

Install 1.0.0 and let it update to 1.1.0 before you widen the rollout.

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
thoon export-static --with-files --base-url https://dl.example.com/app --out ./static
```

This writes the feeds and builds for your own server. [How to move installed copies](https://thoon-docs.thoon.workers.dev/hosting/leave-thoon).

If something fails, look up the message in [updater errors](https://thoon-docs.thoon.workers.dev/reference/updater-errors#tauri-v2).
