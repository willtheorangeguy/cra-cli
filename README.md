<!-- Logo -->
<h1 align="center">CRA CLI</h1>

<!-- Copy -->
<h4 align="center">Track your TFSA and FHSA contributions and work out how much room you actually have left, from the terminal.</h4>

<!-- Badges -->
<div align="center">
  <img alt="GitHub Issues" src="https://img.shields.io/github/issues/willtheorangeguy/cra-cli">
  <img alt="GitHub Pull Requests" src="https://img.shields.io/github/issues-pr/willtheorangeguy/cra-cli">
  <img alt="License" src="https://img.shields.io/github/license/willtheorangeguy/cra-cli">
  <img alt="CI" src="https://img.shields.io/github/actions/workflow/status/willtheorangeguy/cra-cli/ci.yml">
  <img alt="npm" src="https://img.shields.io/npm/v/%40willtheorangeguy%2Fcra-cli">
</div>

<!-- Navigation -->
<p align="center">
  <a href="#key-features">Key Features</a> •
  <a href="#installation">Installation</a> •
  <a href="#usage">Usage</a> •
  <a href="#documentation">Documentation</a> •
  <a href="#support">Support</a> •
  <a href="#contributing">Contributing</a> •
  <a href="#license">License</a>
</p>

## Key Features

- Contribution room for both TFSA and FHSA, calculated from CRA rules rather than entered by hand.
- Contributions and withdrawals recorded with dates, so room restores on the right January 1st.
- Full transaction history, with an undo for the last entry.
- Five-year room projections for each account.
- CSV export of every transaction.
- Entirely local — your data never leaves the machine.

## Installation

Download the standalone executable for your operating system and CPU from [GitHub Releases](https://github.com/willtheorangeguy/cra-cli/releases). Rename it to `cra-cli.exe` on Windows or `cra-cli` on Linux and macOS, and put it in a directory on your `PATH`. On Linux and macOS, run `chmod +x cra-cli` to make the download executable. The standalone download includes its runtime.

You can also install with npm:

```bash
npm install -g @willtheorangeguy/cra-cli
cra-cli
```

For npm or source installs, use Node.js 22.22.2+ on the 22.x line or 24.15.0+ on the 24.x line. See the [installation guide](https://williamvdg.me/cra-cli/installation/) for all install methods.

## Usage

Run `cra-cli` and answer the prompts. The first run asks for your birth year, which sets when TFSA eligibility began, and whether you have an FHSA. After that it is a menu.

## Documentation

Full documentation is available on the [CRA CLI documentation site](https://williamvdg.me/cra-cli/), including the [getting started guide](https://williamvdg.me/cra-cli/getting-started/), [installation](https://williamvdg.me/cra-cli/installation/), [architecture](https://williamvdg.me/cra-cli/architecture/), [contribution rules](https://williamvdg.me/cra-cli/rules/), [FAQ](https://williamvdg.me/cra-cli/faq/), [troubleshooting](https://williamvdg.me/cra-cli/troubleshooting/), and [roadmap](https://williamvdg.me/cra-cli/roadmap/).

## Support

Open a [GitHub Discussion](https://github.com/willtheorangeguy/cra-cli/discussions/new) or file an [issue](https://github.com/willtheorangeguy/cra-cli/issues/new/choose).

## Contributing

Contributions welcome. See the org-wide [Contributing Guide](https://github.com/willtheorangeguy/.github/blob/main/CONTRIBUTING.md) and [Code of Conduct](https://github.com/willtheorangeguy/.github/blob/main/CODE_OF_CONDUCT.md).

## License

MIT License — see [LICENSE.md](LICENSE.md).

## Contributing

> **Not affiliated with the Canada Revenue Agency, and not tax advice.** This is a personal tracking tool. Confirm your real contribution room in CRA My Account before contributing — over-contributing to a TFSA costs 1% per month. Known limits of the calculation are in the [contribution rules](https://williamvdg.me/cra-cli/contribution-rules/).
