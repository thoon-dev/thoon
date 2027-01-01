# Electron updates with electron-builder

Updates through `electron-updater` for macOS, Windows and Linux, published from GitHub Actions when you push a tag.

| File | What to do with it |
| --- | --- |
| `electron-builder.yml` | Copy it, or merge `artifactName`, the targets and `publish` into yours |
| `thoon.json` | Copy it to the root of the repository |
| `.github/workflows/release.yml` | Copy it to the same path |

Do people already have your app from GitHub Releases? Read [how to move](https://thoon-docs.thoon.workers.dev/updaters/electron#move-from-github-releases) before you change its address.

## 1. Check for updates in the app

```bash
npm install electron-updater
```

In the main process:

```js
import { app } from "electron";
import electronUpdater from "electron-updater";

const { autoUpdater } = electronUpdater;

app.whenReady().then(() => {
  autoUpdater.checkForUpdatesAndNotify();
});
```

## 2. Point the app at your feed

[Install the CLI](https://thoon-docs.thoon.workers.dev/quickstart#1-install-the-cli), then run:

```bash
thoon init --config
```

It signs you in, creates or picks the project, and shows the change to `publish.url` before it writes anything. If your project is not called `desktop`, change `project` in the workflow too.

Do you own a domain? Use it from the first version, also [on the Free plan](https://thoon-docs.thoon.workers.dev/hosting/custom-domain#day-0-custom-domain-on-free-reverse-proxy).

## 3. Add the signing secrets

| Secret | Value |
| --- | --- |
| `MAC_CSC_LINK`, `MAC_CSC_KEY_PASSWORD` | Developer ID Application certificate, as a base64 `.p12`, and its password |
| `APPLE_ID`, `APPLE_APP_SPECIFIC_PASSWORD`, `APPLE_TEAM_ID` | For notarization |
| `WIN_CSC_LINK`, `WIN_CSC_KEY_PASSWORD` | Windows certificate, as a base64 `.pfx`, and its password |

If your Windows certificate is on a hardware token or in a cloud service, replace the Windows build step with your provider's.

Set `publisherName` to the name in the Windows certificate. Nothing checks who signed a Linux `.AppImage`, so [limit who can publish](https://thoon-docs.thoon.workers.dev/updaters/electron#what-electron-updater-checks).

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

Set the same version in `package.json`, then push the tag:

```bash
git tag v1.0.0
git push origin v1.0.0
curl https://api.thoon.dev/u/acme/desktop/latest-mac.yml
```

Delete `THOON_ROLLOUT` afterwards. Each later release then starts with 5% of devices. Widen it with `thoon rollout 1.1.0 100`, or stop it with `thoon halt 1.1.0`.

Keep the `.blockmap` files in every release. `electron-updater` compares the old and the new one to download only what changed.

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

If something fails, look up the message in [updater errors](https://thoon-docs.thoon.workers.dev/reference/updater-errors#electron-updater).
