---
name: desktop-auto-updates
description: >-
  Add, check or debug auto-updates in desktop apps and command-line tools. Use for Tauri v2
  updater, electron-updater and electron-builder, Sparkle 2, Velopack, Squirrel.Windows, and
  install.sh or install.ps1 scripts; for latest.json, latest.yml, latest-mac.yml, appcast.xml,
  releases.win.json and RELEASES feeds; and for errors such as a failed signature, a sha512
  checksum mismatch, a missing platform, or an app that never offers an update.
---

# Desktop and CLI auto-updates

Work through the steps in order. When debugging, do step 1, then step 3, then step 5.

Rules for the whole task:

- Show the user a diff before you change a feed address. It is compiled into the app, and installed copies keep asking the old one.
- Do not publish, change a rollout or rotate a key unless the user asked for it.
- Never print a private key or write one to a file in the repository.

## 1. Detect the updater

| Found in the repository | Updater | Feed |
| --- | --- | --- |
| `tauri.conf.json`, `tauri.conf.json5` or `Tauri.toml` | Tauri v2 | `latest.json` |
| `electron-builder.yml`, or `build` in `package.json` | `electron-updater` | `latest.yml`, `latest-mac.yml`, `latest-linux.yml` |
| `forge.config.*` | Electron's built-in `autoUpdater` | JSON on macOS, `RELEASES` on Windows |
| `SUFeedURL` in `Info.plist` or the Xcode project | Sparkle 2 | `appcast.xml` |
| The `Velopack` package, or `vpk` in a build script | Velopack | `releases.win.json`, `releases.osx.json`, `releases.linux.json` |
| `Cargo.toml`, `go.mod` or `.goreleaser.yaml`, without any of the above | CLI installer | `install.sh`, `install.ps1` |

Check Tauri before Cargo: a Tauri app has both files. Then find the feed address, the version the app reports, and the CI job that builds releases.

## 2. Check signing

The private key stays on the build machine or in a CI secret. An update host needs the signature, never the key.

| Updater | What proves the update is yours | Check |
| --- | --- | --- |
| Tauri v2 | A minisign signature, checked against `pubkey` | `TAURI_SIGNING_PRIVATE_KEY` is set in CI, `createUpdaterArtifacts` is `true`, and each build has a `.sig` |
| Sparkle 2 | An EdDSA signature, checked against `SUPublicEDKey` | `sign_update` runs after notarizing and stapling |
| `electron-updater`, macOS | The Apple code signature | The build is signed with the same identity as the installed app, and notarized |
| `electron-updater`, Windows | Authenticode, only if the app knows its `publisherName` | `win.signtoolOptions.publisherName` is set |
| `electron-updater`, Linux AppImage | Nothing. The SHA-512 in the feed only finds damaged files. | Few people can change the feed |
| Velopack | Authenticode or Apple code signing, from `vpk`'s signing options | The app inside the package is signed |
| `install.sh`, `install.ps1` | Nothing. The SHA-256 comes from the same server as the script. | Sign archives with minisign if users need proof |

Look for keys in the repository:

```bash
thoon audit --strict
```

If a private key was ever pushed, deleting the file is not enough. Tell the user to replace the key, and that copies with the old public key may need a manual install.

## 3. Check the settings and the feed

None of these needs an account.

```bash
thoon lint                                    # updater settings and source, offline
thoon lint --feed dist/latest-mac.yml         # one feed file
thoon lint --live https://example.com/appcast.xml   # a public feed, and that its files download
thoon lint --tauri-pubkey "$PUBKEY" 'dist/*.AppImage'   # signatures of built files
```

Add `--json` for output you can parse, and `--strict` to fail on warnings. `--live` does not check hashes or signatures.

Install the CLI after asking the user:

```bash
curl -fsSL https://api.thoon.dev/u/thoon/cli/install.sh | sh      # macOS and Linux
irm https://api.thoon.dev/u/thoon/cli/install.ps1 | iex           # Windows
```

Without the CLI, use https://thoon.dev/lint in a browser, or send a public address:

```bash
curl -X POST https://api.thoon.dev/lint \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/latest.json"}'
```

For a feed that is not public, send `{"raw":"<contents>","fileName":"latest-mac.yml"}`. Ask first: this sends the contents to an outside service. `thoon lint --feed` checks the same file locally.

## 4. Choose where to host

Keep the current host if it works and the user did not ask to change it.

**Static files** on GitHub Pages, R2, S3 or any web server. No account at Thoon. Everyone gets a new version at once, and nothing stops a bad one except a higher version.

```bash
thoon export-static --from-dir ./dist --version 1.4.0 --with-files \
  --out ./public --base-url https://updates.example.com
```

Upload `./public` to the server behind `--base-url`, which must use `https://`.

**A Thoon project**, for staged rollouts, halting a release, and publishing from CI without a stored key. The Free plan has limits on checks, downloads and automatic halts: https://thoon-docs.thoon.workers.dev/reference/plans

```bash
thoon init                                   # shows the address change as a diff, and asks
thoon publish --version 1.4.0 --dry-run      # lists files and targets, sends nothing
thoon publish --version 1.4.0                # the first release goes to everyone
thoon publish --version 1.5.0 --rollout 5    # later ones can start small
```

- `thoon init` needs `--yes` when there is no terminal. Show the user the diff before you pass it.
- In GitHub Actions, use `thoon-dev/thoon/actions/release@v1` with `id-token: write`.
- Automatic halts need start and crash reports from the app. Without them, watch the release yourself.
- To work with releases as tools, use `thoon mcp` or the remote server at `https://api.thoon.dev/mcp`.

**Either way**, build a domain the user owns into the app, such as `https://updates.example.com`. The host can then change without a new build. On Thoon's Free plan this takes a small reverse proxy: https://thoon-docs.thoon.workers.dev/hosting/custom-domain#day-0-custom-domain-on-free-reverse-proxy

## 5. Fix common failures

| Symptom | Cause | Fix |
| --- | --- | --- |
| Tauri: `The signature verification failed` | The file changed after it was signed | Publish the exact file next to its `.sig`. Do not sign, zip or rename its contents again. |
| Tauri: `The signature was created with a different key than the one provided` | `pubkey` does not belong to the signing key | Sign with the key whose public half is in the **installed** app |
| Tauri: ``the platform `…` was not found in the response `platforms` object`` | A wrong or missing key in `latest.json` | Use `{os}-{arch}`: `darwin-aarch64`, `darwin-x86_64`, `windows-x86_64`, `linux-x86_64`. Not `macos` or `arm64`. |
| Electron: `sha512 checksum mismatch` | The build and `latest*.yml` come from different builds, or the file was signed later | Upload both from one build, after signing |
| Electron on macOS never updates | Only a `.dmg` was built | Add `zip` to `mac.target` |
| Electron downloads the whole file | A `.blockmap` is missing for the old or new version | Publish the `.blockmap` of every release |
| Sparkle: `The update is improperly signed` | `sparkle:edSignature` is missing, or belongs to another file or key | Run `sign_update` on the final archive |
| Sparkle: "You're up to date" on an old version | `sparkle:version` is not higher than the app's `CFBundleVersion` | Put the build number in `sparkle:version`, and raise it every release |
| Velopack offers nothing | Only `Setup.exe` was published | Publish the `-full.nupkg` |
| The updater refuses the address | `http://` in the feed or a download address | Use `https://` for both |

More messages and their fixes: https://thoon-docs.thoon.workers.dev/reference/updater-errors.md

## 6. Prove that it works

A valid feed is not proof. Install the previous version, let it update, and check the version it reports afterwards. If you cannot run the app, say so and give the user these steps.
