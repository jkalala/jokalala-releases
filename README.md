# Jokalala CLI — public downloads

Public download mirror for the [Jokalala](https://jokalala.com) static code security analyzer CLI.
Every [release](https://github.com/jkalala/jokalala-releases/releases) here is an exact copy of the
official build, published by the release pipeline.

## Install

| Channel  | Command                                                                                                   |
| -------- | --------------------------------------------------------------------------------------------------------- |
| Homebrew | `brew install jkalala/tap/jokalala-cli`                                                                    |
| Scoop    | `scoop bucket add jokalala https://github.com/jkalala/scoop-bucket` then `scoop install jokalala-cli`      |
| Winget   | `winget install Jokalala.JokalalaCLI` (once accepted into `microsoft/winget-pkgs`)                         |
| npm      | `npm install -g jokalala-cli`                                                                              |

Or download an archive, `.msi`, `.deb` or `.rpm` for your platform from the latest release.

| Platform              | Files                                                         |
| --------------------- | ------------------------------------------------------------- |
| Windows x64 / ARM64   | `jokalala-<ver>-win32-{x64,arm64}.zip`, `.msi`                 |
| macOS                 | `jokalala-<ver>-darwin-{arm64,x64,universal}.tar.gz`           |
| Linux x64 / ARM64     | `jokalala-<ver>-linux-{x64,arm64}.tar.gz`, `.deb`, `.rpm`      |
| Linux static (musl)   | `jokalala-<ver>-linux-{x64,arm64}-musl.tar.gz`                 |

## Verify a download

`SHA256SUMS.txt` lists every file and is signed keylessly with Sigstore from the release workflow.

```bash
cosign verify-blob SHA256SUMS.txt --signature SHA256SUMS.txt.sig --certificate SHA256SUMS.txt.pem \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity-regexp 'https://github.com/jkalala/jokalala/.*'
sha256sum --check --ignore-missing SHA256SUMS.txt
```

Binaries are not yet code-signed for macOS (notarization) or Windows (Authenticode), so Gatekeeper or
SmartScreen may prompt on first run.

`jkalala` is the project's GitHub namespace.

## After installation

Record the CLI version alongside your scan results. Check the [CLI reference](https://www.jokalala.com/docs/sast/cli) for the options supported by the current build. The [CI integration guides](https://www.jokalala.com/guides) cover checkout history, failure thresholds and retaining SARIF when a job fails.

For a research rerun, use the binary and inputs specified by the [versioned study](https://www.jokalala.com/research). Installing the newest release can change which files and rules are evaluated.

## Support

support@jokalala.com · https://jokalala.com
