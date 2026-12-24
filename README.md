# OilPriceAPI Homebrew Tap

[![CI](https://github.com/OilpriceAPI/homebrew-tap/actions/workflows/ci.yml/badge.svg)](https://github.com/OilpriceAPI/homebrew-tap/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Official Homebrew tap for the [OilPriceAPI](https://www.oilpriceapi.com) CLI (`oilprice` / `oilpriceapi`), packaged from the official PyPI `oilpriceapi` release with verified SHA-256 checksums.

## Install

```bash
brew tap oilpriceapi/tap
brew install oilpriceapi
```

Or in a single command:

```bash
brew install oilpriceapi/tap/oilpriceapi
```

## Quickstart

Get a free API key at <https://www.oilpriceapi.com> and export it:

```bash
export OILPRICEAPI_KEY=your_api_key
```

Query live and historical energy & commodity prices directly from your terminal:

```bash
oilprice --version
oilprice price BRENT_CRUDE_USD
oilprice price BRENT_CRUDE_USD WTI_USD NATURAL_GAS_USD --json
oilprice historical BRENT_CRUDE_USD --days 30
oilprice commodities --search crude
```

Both `oilprice` and `oilpriceapi` commands are linked into your `PATH`.

## Upgrade

```bash
brew update
brew upgrade oilpriceapi
```

## Formula Verification

Every release in [`Formula/oilpriceapi.rb`](Formula/oilpriceapi.rb) pins the exact PyPI source tarball and dependency sdists with verified SHA-256 checksums, validated on every push via `ruby -c`, `brew style`, `brew audit`, `brew install --build-from-source`, and `brew test`.

## License

MIT — see [LICENSE](LICENSE).
