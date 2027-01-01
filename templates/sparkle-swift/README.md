# Sparkle 2 updates for a Swift app

Builds a universal macOS app, notarizes it, signs it for Sparkle and publishes it from GitHub Actions when you push a tag. You need [Sparkle 2](https://sparkle-project.org/documentation/) in your Xcode project, and an Apple Developer ID.

| File | What to do with it |
| --- | --- |
| `Info.plist.snippet.xml` | Add the keys to your app's `Info.plist` |
| `thoon.json` | Copy it to the root of the repository |
| `.github/workflows/release.yml` | Copy it to the same path, and set `SCHEME` |

Do people already have your app? Read [how to move](https://thoon-docs.thoon.workers.dev/updaters/sparkle#move-from-your-old-appcast) before you change `SUFeedURL`, and keep your current Sparkle key.

## 1. Create a Sparkle key

Run `generate_keys` from [Sparkle's release archive](https://github.com/sparkle-project/Sparkle/releases):

```bash
./bin/generate_keys                     # prints the public key
./bin/generate_keys -x sparkle.key      # exports the private key
```

Put the public key in `SUPublicEDKey`. Save the contents of `sparkle.key` as the GitHub secret `SPARKLE_PRIVATE_KEY`, store a backup outside the repository, and delete the file.

## 2. Point the app at your feed

[Install the CLI](https://thoon-docs.thoon.workers.dev/quickstart#1-install-the-cli), then run:

```bash
thoon init --config
```

It signs you in, creates or picks the project, and shows the change to `SUFeedURL` before it writes anything. If your project is not called `desktop`, change it in `thoon.json` and the workflow.

Do you own a domain? Use it from the first version, also [on the Free plan](https://thoon-docs.thoon.workers.dev/hosting/custom-domain#day-0-custom-domain-on-free-reverse-proxy).

## 3. Add the secrets and variables

| Secret | Value |
| --- | --- |
| `DEVELOPER_ID_P12`, `DEVELOPER_ID_P12_PASSWORD` | Developer ID Application certificate, as a base64 `.p12`, and its password |
| `APPLE_ID`, `APPLE_APP_SPECIFIC_PASSWORD` | For notarization |
| `SPARKLE_PRIVATE_KEY` | From step 1 |

| Variable | Value |
| --- | --- |
| `APPLE_TEAM_ID` | Your Apple team ID |
| `THOON_WORKSPACE_ID` | `ten_...`, from `thoon whoami` |
| `THOON_OIDC_POLICY_ID` | `pol_...`, from step 4 |
| `THOON_ROLLOUT` | `100`, for the first release only |

The first release has to go to everyone, because there is no earlier one to offer the rest.

## 4. Trust the repository

```bash
thoon oidc create --name github-release --provider github \
  --subject 'repo:acme/desktop-app:ref:refs/tags/*'
```

This also matches the subject with numeric IDs, `repo:acme@123456/desktop-app@456789:ref:refs/tags/...`, which GitHub sends for repositories created, renamed or transferred after July 15, 2026. We recommend that you also pin the repository's ID, which stays the same when a name changes hands: add `--claim repository_id=<id>`, with the ID from `gh api repos/acme/desktop-app --jq .id`.

## 5. Release

Set `MARKETING_VERSION` to the new version and raise `CURRENT_PROJECT_VERSION`. Sparkle compares the second one, so it must go up with every release. Then push the tag:

```bash
git tag v1.0.0
git push origin v1.0.0
curl https://api.thoon.dev/u/acme/desktop/appcast.xml
```

Look for an `<enclosure>` with `sparkle:edSignature`.

Delete `THOON_ROLLOUT` afterwards. Each later release then starts with 5% of devices. Widen it with `thoon rollout 1.1.0 100`, or stop it with `thoon halt 1.1.0`. Sparkle sends no device ID by itself, so [add one](https://thoon-docs.thoon.workers.dev/updaters/sparkle#send-a-device-id) before you rely on small percentages.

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

This writes the appcast and builds for your own server. [How to move installed copies](https://thoon-docs.thoon.workers.dev/hosting/leave-thoon).

If something fails, look up the message in [updater errors](https://thoon-docs.thoon.workers.dev/reference/updater-errors#sparkle-2).
