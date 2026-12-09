# Installation

<!-- markdownlint-disable MD046 -->

Install CRA CLI from a standalone download, from npm, or by linking a local source checkout onto your `PATH`.

## Requirements

The standalone download includes its runtime. Installing from npm or source requires the following.

| Requirement | Version | Notes |
| --- | --- | --- |
| Node.js | 22.22.2+ on 22.x or 24.15.0+ on 24.x | CI tests both release lines |
| npm | Bundled with Node.js | Used to install and build the package |

## Install

=== "Standalone"

    Download the file for your system from [GitHub Releases](https://github.com/willtheorangeguy/cra-cli/releases).

    | System | x64 (Intel or AMD) | ARM64 |
    | --- | --- | --- |
    | Windows | `cra-cli-windows-x64.exe` | `cra-cli-windows-arm64.exe` |
    | Linux (glibc) | `cra-cli-linux-x64` | `cra-cli-linux-arm64` |
    | macOS | `cra-cli-macos-x64` | `cra-cli-macos-arm64` (Apple silicon) |

    === "Windows"

        Rename the file to `cra-cli.exe` and put it in a directory on your `PATH`.

    === "Linux and macOS"

        Rename the file to `cra-cli`, run `chmod +x cra-cli` in its directory, then move it to a directory on your `PATH`.

        The macOS builds ship without Apple notarization. If Gatekeeper blocks the download on first launch, see [Apple’s instructions for opening downloaded software](https://support.apple.com/en-us/102445).

=== "npm"

    ```bash
    npm install -g @willtheorangeguy/cra-cli
    cra-cli
    ```

=== "From source"

    ```bash
    git clone https://github.com/willtheorangeguy/cra-cli.git
    cd cra-cli
    npm install
    npm link
    ```

    `npm link` compiles TypeScript and makes the local `cra-cli` command available on your `PATH`.

## Verify the installation

Run the command and check that it opens the interactive setup or main menu:

```bash
cra-cli
```

## Upgrading

For a standalone installation, replace the executable on your `PATH` with the download for your system from the newer release.

For an npm installation, run:

```bash
npm install -g @willtheorangeguy/cra-cli@latest
```

## Uninstalling

For a standalone installation, delete the executable from its directory on your `PATH`.

For an npm installation, run:

```bash
npm uninstall -g @willtheorangeguy/cra-cli
```

For a source checkout linked with `npm link`, run `npm unlink -g` in the checkout. This does not remove your data file at `~/.cra-cli/data.json` (or the equivalent home directory path on Windows).

{{ support() }}
