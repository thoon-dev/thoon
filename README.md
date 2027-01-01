# Thoon

Publish updates for desktop and command-line apps: Tauri, Electron, Sparkle, Velopack, and install scripts. This repository has the CLI binaries, the GitHub Actions, the agent skill and the starter templates.

[Docs](https://thoon-docs.thoon.workers.dev) · [SDKs](#sdks) · [Examples](https://github.com/thoon-dev/examples)

## CLI

Download the binary for your system from the [latest release](https://github.com/thoon-dev/thoon/releases/latest). On a Mac with Apple silicon:

```bash
curl -fLO https://github.com/thoon-dev/thoon/releases/latest/download/thoon-darwin-arm64
curl -fLO https://github.com/thoon-dev/thoon/releases/latest/download/SHA256SUMS.txt
shasum -a 256 -c --ignore-missing SHA256SUMS.txt
mkdir -p ~/.local/bin
install -m 755 thoon-darwin-arm64 ~/.local/bin/thoon
thoon --version
```

| System | File |
| --- | --- |
| macOS | `thoon-darwin-arm64`, `thoon-darwin-x64` |
| Linux | `thoon-linux-x64`, `thoon-linux-arm64` |
| Linux with musl, such as Alpine | `thoon-linux-x64-musl`, `thoon-linux-arm64-musl` |
| Windows | `thoon-windows-x64.exe`, `thoon-windows-arm64.exe` |

The binaries are not notarized by Apple or signed with Authenticode. `thoon lint` and `thoon audit` need no account.

> [!IMPORTANT]
> `api.thoon.dev`, the default address, is not live yet. Until it is, set `THOON_API_URL=https://thoon-api.thoon.workers.dev` for the CLI and `api-url: https://thoon-api.thoon.workers.dev` for the release action.

## GitHub Actions

Check updater settings, feeds and exposed signing keys. No account or secrets needed:

```yaml
- uses: actions/checkout@v4
- uses: thoon-dev/thoon/actions/check@v1
```

Publish a release when you push a tag, without a stored key:

```yaml
permissions:
  contents: read
  id-token: write

steps:
  - uses: actions/checkout@v4
    with:
      fetch-depth: 0
  - uses: thoon-dev/thoon/actions/release@v1
    with:
      workspace-id: ${{ vars.THOON_WORKSPACE_ID }}
      policy-id: ${{ vars.THOON_OIDC_POLICY_ID }}
      project: my-app
      files: dist/*
```

All inputs: [`actions/check`](actions/check), [`actions/release`](actions/release).

## Agent skill

[`desktop-auto-updates`](skills/desktop-auto-updates/SKILL.md) tells a coding agent how to add, check and debug auto-updates.

```bash
npx skills add thoon-dev/thoon
```

## Templates

| Template | For |
| --- | --- |
| [`tauri-v2`](templates/tauri-v2) | Tauri v2 with the updater plugin |
| [`electron-builder`](templates/electron-builder) | Electron with `electron-updater` |
| [`sparkle-swift`](templates/sparkle-swift) | macOS apps with Sparkle 2 |
| [`rust-cli`](templates/rust-cli) | Command-line tools in Rust |

## SDKs

Experimental, and optional: the updater you already have works without one.

| Language | Repository |
| --- | --- |
| TypeScript | [`thoon-ts`](https://github.com/thoon-dev/thoon-ts) |
| Go | [`thoon-go`](https://github.com/thoon-dev/thoon-go) |
| Rust | [`thoon-rs`](https://github.com/thoon-dev/thoon-rs) |
| Swift | [`thoon-swift`](https://github.com/thoon-dev/thoon-swift) |
| Python | [`thoon-python`](https://github.com/thoon-dev/thoon-python) |
| .NET | [`thoon-dotnet`](https://github.com/thoon-dev/thoon-dotnet) |
| Dart and Flutter | [`thoon-dart`](https://github.com/thoon-dev/thoon-dart) |
| Java and Kotlin | [`thoon-java`](https://github.com/thoon-dev/thoon-java) |
| C++ | [`thoon-cpp`](https://github.com/thoon-dev/thoon-cpp) |

## License

[MIT](LICENSE)
