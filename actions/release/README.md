# Thoon Release Action & CI/CD Runner

Publish desktop, CLI, and native application releases to Thoon from GitHub Actions, GitLab CI, CircleCI, Bitbucket Pipelines, Buildkite, or any OIDC-capable CI runner without long-lived static secrets.

## Keyless GitHub Actions (Recommended)

```yaml
on:
  push:
    tags: ["v*"]

permissions:
  contents: read
  id-token: write

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0 # the generated changelog needs the full history
      - uses: thoon-dev/thoon/actions/release@main
        with:
          workspace-id: ${{ vars.THOON_WORKSPACE_ID }}
          policy-id: ${{ vars.THOON_OIDC_POLICY_ID }}
          project: my-desktop-app
          files: |
            dist/*.dmg
            dist/*.AppImage
            dist/*.exe
          optional-files: dist/*.sig
          rollout-percentage: 10
```

This offers the release to 10% of installed copies. Raise it in the dashboard or with `thoon rollout` once it looks healthy. Without `rollout-percentage`, everyone gets it.

The version defaults to the tag. On any other trigger, set `version`. It needs three numbers without leading zeros, such as `1.4.0` or `1.4.0-beta.1`. One leading `v` is removed, so `version: ${{ github.ref_name }}` works on a `v1.4.0` tag.

The Action installs Bun 1.5.0, which stays on the `PATH` for the later steps of the job. If those need another version, run `oven-sh/setup-bun` again after it.

The OIDC policy or API key needs these scopes: `uploads:write`, `releases:write`, `releases:read` (to detect an earlier run and to finalize), and `projects:read` if `project` is a slug.

## Matrix Builds

`append` jobs run in parallel and add their files to one draft. They never publish. A final job checks that every target arrived and publishes the draft.

```yaml
jobs:
  build:
    strategy:
      matrix:
        include:
          - { runner: macos-latest, platform: darwin, arch: aarch64, files: "dist/*.dmg" }
          - { runner: windows-latest, platform: windows, arch: x86_64, files: "dist/*.exe" }
    runs-on: ${{ matrix.runner }}
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0
      # ... build into dist/ ...
      - uses: thoon-dev/thoon/actions/release@main
        with:
          workspace-id: ${{ vars.THOON_WORKSPACE_ID }}
          policy-id: ${{ vars.THOON_OIDC_POLICY_ID }}
          project: my-desktop-app
          append: true
          platform: ${{ matrix.platform }}
          arch: ${{ matrix.arch }}
          files: ${{ matrix.files }}
          rollout-percentage: 10

  publish:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: thoon-dev/thoon/actions/release@main
        with:
          workspace-id: ${{ vars.THOON_WORKSPACE_ID }}
          policy-id: ${{ vars.THOON_OIDC_POLICY_ID }}
          project: my-desktop-app
          finalize: true
          expected-targets: darwin:aarch64, windows:x86_64
```

Set `critical`, `rollout-percentage`, `min-version`, `manual-below` and `notes` to the same values on every `append` job, because the first one to finish creates the draft. `finalize` keeps the draft's rollout unless you set `rollout-percentage` on it.

## Files and Targets

- Every pattern in `files` must match something. Put patterns that may match nothing in `optional-files`, or relax the check with `if-no-files-found: warn` or `ignore`.
- If nothing matches at all, `warn` and `ignore` let an `append` step succeed without uploading, so a matrix job that builds nothing can pass. Its `status` output is `skipped` and `release-id` is empty. Without `append`, the step fails, because there is nothing to release.
- Exclude files with a leading `!`, such as `!dist/debug/**`.
- Platform and architecture come from the file name, then its directories (`aarch64/My.app.tar.gz`). If either cannot be detected, the step fails before uploading. Set `platform` or `arch`, which apply to every matched file in that step.
- Two files for the same platform, architecture, kind, variant and component are an error.
- `latest*.yml`, `appcast.xml`, `RELEASES`, checksums and SBOMs are skipped, because Thoon generates the feeds.
- A `.sig`, `.minisig`, `.ed25519` or `.sig.txt` file next to its artifact is attached as its signature. Its contents tell whether it is for Tauri (minisign) or for Sparkle (EdDSA).
- Files of another version than the one being released are left out. If none is of that version, the step fails; set `allow-version-mismatch` if the names mislead.
- `delta-from` marks every matched file as a delta. Upload full builds in a separate `append` step.

## Other Inputs

| Input | Default | Purpose |
| :--- | :--- | :--- |
| `channel` | `stable` | Release channel |
| `build-number` | | Optional build number for Sparkle `<sparkle:version>` (such as `CFBundleVersion`) |
| `stage-only` | | `true` creates a draft instead of publishing. Leave it unset with `append`, which always writes to a draft and rejects `false` |
| `component` | `main` | Component the files belong to, such as `cli` or `daemon` |
| `min-os` | | Minimum OS version for the uploaded files |
| `min-version` | | Minimum version to update from. Older copies are offered an earlier release first |
| `manual-below` | | Tell copies older than this version to download the installer |
| `allow-version-mismatch` | `false` | Publish files even if their names show another version |
| `generate-changelog` | `true` | Write notes from git commits when `notes` is empty |
| `changelog-mode` | `public` | `public` redacts emails and home paths from commit subjects; `deep` keeps them |
| `oidc-token` | | OIDC token to use instead of the CI provider's |
| `api-url` | `https://api.thoon.dev` | API base URL. Must use `https://`, except on localhost |

## Outputs

| Output | Value |
| :--- | :--- |
| `release-id` | Release ID, or empty when `status` is `skipped` |
| `version` | Release version |
| `channel` | Release channel |
| `status` | `published`, `draft` or `skipped` |
| `changelog` | Release notes |

## Retries and Reruns

Requests retry up to 5 times on network errors, 408, 429 and 5xx (except 501), honoring `Retry-After`. Release creation sends an `Idempotency-Key`, so a lost response cannot create a second release.

Rerunning a job is safe. If the version is already published with the same artifacts, the step succeeds without uploading. If the artifacts differ, or the release was halted or yanked, it fails.

On a protected channel the release becomes a draft instead of failing. Its `status` output is `draft`; once someone else has approved it, publish it with a `finalize` job or `thoon publish-draft`.

## GitLab CI (Keyless OIDC)

The runner is one file and needs no `bun install`.

```yaml
release:
  image: oven/bun:1.5.0
  rules:
    - if: $CI_COMMIT_TAG
  id_tokens:
    THOON_OIDC_ID_TOKEN:
      aud: "thoon://t/${THOON_WORKSPACE_ID}"
  variables:
    GIT_DEPTH: "0"
    INPUT_WORKSPACE_ID: "${THOON_WORKSPACE_ID}"
    INPUT_POLICY_ID: "${THOON_OIDC_POLICY_ID}"
    INPUT_PROJECT: "my-desktop-app"
    INPUT_FILES: "dist/*"
    INPUT_ROLLOUT_PERCENTAGE: "10"
  before_script:
    - apt-get update && apt-get install -y --no-install-recommends git ca-certificates
    - git clone --depth 1 --branch main https://github.com/thoon-dev/thoon.git /tmp/thoon
  script:
    - bun run /tmp/thoon/actions/release/dist/index.mjs
```

## Other CI Providers (CircleCI, Bitbucket, Buildkite, Custom)

Only GitHub Actions lets this script request its own token. Elsewhere, your pipeline must put a token in an environment variable, and its audience must be `thoon://t/<workspace-id>`. The token a provider creates by default has a different audience, and Thoon rejects it.

| Provider | Variable | How to get a token with the right audience |
| :--- | :--- | :--- |
| GitLab | `THOON_OIDC_ID_TOKEN` | `id_tokens` with `aud`, as in the example above |
| CircleCI | `THOON_OIDC_TOKEN` | `export THOON_OIDC_TOKEN="$(circleci run oidc get --claims "{\"aud\": \"thoon://t/$THOON_WORKSPACE_ID\"}")"`. The token CircleCI provides by itself is not read, because its audience is your organization ID. |
| Bitbucket | `BITBUCKET_STEP_OIDC_TOKEN` | List `thoon://t/<workspace-id>` under `oidc: audiences:` in the step |
| Buildkite | `BUILDKITE_OIDC_TOKEN` | `export BUILDKITE_OIDC_TOKEN="$(buildkite-agent oidc request-token --audience "thoon://t/$THOON_WORKSPACE_ID")"` |
| Other | `THOON_OIDC_TOKEN` | Any OIDC token with that audience |

Run the `export` in the same step as `dist/index.mjs`. `THOON_OIDC_TOKEN` takes precedence over the provider variables.

Create the trust policy with `thoon oidc create`. CircleCI, Bitbucket, Buildkite and custom policies also need `--issuer`, because the issuer URL contains your organization or workspace, or varies by installation.

Set `INPUT_WORKSPACE_ID` and `INPUT_POLICY_ID`, clone the Thoon repository and run `dist/index.mjs` as in the GitLab example. Every input in `action.yml` is read from `INPUT_<NAME>`, in upper case with `_` for `-`: `if-no-files-found` is `INPUT_IF_NO_FILES_FOUND`.

## API Key

If your CI runner does not support OIDC, pass `api-key: ${{ secrets.THOON_API_KEY }}` or set `THOON_API_KEY`, and leave `workspace-id` and `policy-id` unset.

The key is used only when `workspace-id` and `policy-id` are not both set. If they are and OIDC sign-in fails, the step fails and the key is ignored, so a broken keyless setup cannot quietly fall back to a long-lived secret.
