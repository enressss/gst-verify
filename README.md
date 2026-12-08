<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
  <img src="assets/logo.svg" alt="GSTVerify" width="128" height="128">
</picture>

## GSTVerify

**Validate Indian GSTINs offline and pull taxpayer details from the public GST portal.**
[![Python](https://img.shields.io/badge/python-3.13%2B-blue)](#install)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Typed](https://img.shields.io/badge/typing-strict-blue)](https://peps.python.org/pep-0561/)
[![CI](https://github.com/enressss/gst-verify/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/enressss/gst-verify/actions/workflows/ci.yml)

[Install](#install) · [CLI](docs/cli.md) · [Library](docs/library.md) · [Data](docs/library.md#what-you-get-back) · [Contributing](#contributing)
</div>

GSTVerify is a customized version of [gst-validator](https://github.com/rahulgurujala/gst-validator), originally authored by Rahul Gurujala and distributed under the MIT license. The GSTVerify repository is maintained by Aditya Pandey.

---

> [!IMPORTANT]
> **Unofficial, and published for educational and experimental use.**
>
> This project is not affiliated with, endorsed by, or supported by the Goods
> and Services Tax Network (GSTN), the Government of India, or any tax
> authority. It talks to undocumented endpoints of the public GST portal,
> which may change, rate-limit, or stop responding at any time, and it makes
> no claim that its results are complete, current, or correct.
>
> Do not treat its output as an authoritative record. Verify anything that
> matters against the official portal before relying on it for compliance,
> invoicing, onboarding, or any other legal or financial decision.
>
> You are responsible for how you use it, including compliance with the
> portal's terms of use, applicable law, and data-protection obligations for
> any taxpayer data you retrieve. The software is provided "as is", without
> warranty of any kind, and the authors accept no liability for any claim,
> damage, or loss arising from its use. See [LICENSE](LICENSE).
>
> **Not a scraper.** The portal is a public service and was built for people
> looking things up one at a time. Checking a supplier before you invoice
> them is what this is for; enumerating GSTINs, rebuilding the register,
> harvesting the practitioner directory, defeating the captcha or rotating
> addresses to dodge a block are not. Do any of that and you will get your
> address blocked along with everyone sharing it, and that is yours to deal
> with - the licence gives you no warranty and us no liability, and we cannot
> get you unblocked.
>
> For unattended or high-volume access, use the official
> [GST API](https://developer.gst.gov.in/) through a licensed GSP. Running
> this behind a web service needs care either way: see
> [the deployment guide](docs/deployment.md).

A typed Python library and CLI for the Indian GST taxpayer search. It checks a
GSTIN's structure and checksum without touching the network, and wraps the
portal's undocumented endpoints in objects you can actually hold.

```python
from gst_validator import GSTIN, GSTClient

GSTIN.is_valid("27AAACR5055K1Z7")  # True, offline, no network

with GSTClient() as client:
    client.fetch_goods_and_services("27AAACR5055K1Z7")  # no captcha needed
```

## Why this exists

The GST portal has no public API for taxpayer search. What it has is a
captcha-gated web form and a handful of undocumented JSON endpoints that
return `"NA"` for null, `dd/mm/yyyy` for dates, two different shapes for the
same field, and HTTP 200 for errors. This package absorbs that so your code
sees `datetime.date`, `None` and exceptions.

## What it does

|                              |                                                                                                                                         |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Validates offline**        | Format _and_ mod-36 checksum, plus state, PAN or TAN, entity and registration type decoded from the number. No network, no rate limit   |
| **Knows every layout**       | Ordinary, TDS deductor, TCS collector, UIN (UN bodies and embassies) and the separate one used by non-resident online-service providers |
| **Finds every registration** | One PAN gives you a company's GSTIN in every state it operates in, with each one's status                                               |
| **Bulk by default**          | A CSV column, a file of GSTINs or stdin; CSV, JSON, JSON Lines or table out                                                             |
| **Typed objects**            | Dates parsed, `"NA"` normalised, nothing silently dropped, `py.typed` shipped                                                           |
| **Captcha, your way**        | Raw bytes, base64 or a `data:` URI, so a browser, a person or a service can solve it                                                    |
| **Eleven portal searches**   | Taxpayer, PAN, HSN/SAC codes, composition scheme, applications, notices, practitioners and more                                         |
| **Five free endpoints**      | HSN/SAC search, the practitioner directory, codes, years and filing preferences need no captcha                                         |
| **Sync and async**           | The same API with `await`, both strict-typed                                                                                            |
| **Caches properly**          | A lookup costs a human-solved captcha, so results persist between CLI runs                                                              |
| **Paces itself**             | Spaces requests, collapses duplicates and backs off when the portal blocks the address                                                  |

## Documentation

| Guide                                  | What is in it                                                                     |
| -------------------------------------- | --------------------------------------------------------------------------------- |
| **[CLI guide](docs/cli.md)**           | Every flag, the five output formats, batching, exit codes                         |
| **[Library guide](docs/library.md)**   | The Python API, layouts, caching, errors, and every field returned                |
| **[Recipes](docs/recipes.md)**         | Whole tasks: checking a supplier spreadsheet, serving a web app, enriching a list |
| **[Portal reference](docs/portal.md)** | What the portal actually returns, its quirks, and how each claim was verified     |
| **[Deployment](docs/deployment.md)**   | Running it behind a web service without getting the address blocked               |

## A taste of it

Validate a whole spreadsheet column without touching the network:

```bash
gst-validator - --offline --column gstin --format csv < suppliers.csv > checked.csv
```

Add the portal data that needs no captcha:

```bash
gst-validator - --offline --enrich --format json < gstins.txt -o enriched.json
```

Look one up properly, solving a captcha once:

```bash
gst-validator 27AAACR5055K1Z7 --json | jq -r .legal_name
```

List every GSTIN a company holds, found by its PAN:

```bash
gst-validator --pan AAACR5055K --json
```

Look up a commodity code, or check a notice is genuine:

```bash
gst-validator --hsn 3926                 # no captcha
gst-validator --rfn RF2701250000001      # was this really issued?
```

From Python:

```python
from gst_validator import GSTIN, validate_many

GSTIN.is_valid("27AAACR5055K1Z7")  # True, offline

for row in validate_many(["27AAACR5055K1Z7", "nope"]):
    print(row.value, row.is_valid, row.error)
```

## Install

Requires Python 3.13 or newer and [uv](https://docs.astral.sh/uv/).

Clone the repository:

```bash
git clone https://github.com/enressss/gst-verify.git
cd gst-verify
uv sync
```

Run the CLI:

```bash
uv run gst-validator --help
uv run gst-validator 27AAACR5055K1Z7 --offline --json
```

The internal Python package (`gst_validator`) and CLI command (`gst-validator`)
retain their original names for compatibility. Run the examples in this README
with `uv run` when using the local virtual environment.

## Development

```bash
uv sync              # install, including dev dependencies
uv run pytest        # fully offline, via httpx.MockTransport
uv run mypy          # strict
uv run pyright       # strict
uv run ruff check .
```

Tests parse payloads with the exact shape the live portal returns
(`tests/fixtures/`: a service provider, a manufacturer, a statutory body, a
cancelled registration, a composition dealer, a UIN holder and a goods list)
and assert `unmapped == {}`, so a portal schema change fails the suite
instead of quietly losing data.

The GSTINs used here and in the tests are of two kinds, both deliberate. Some
are real, published registrations of large organisations - `27AAACR5055K1Z7`
is Reliance Industries, and the suite also covers ones belonging to Amazon,
Indian Railways, GoDaddy and UNICEF - which are printed on the invoices those
bodies issue and are corporate records, not anyone's personal data. The rest
are invented and checksum-valid, used wherever a payload had to be made up.
No individual's registration appears anywhere in the repository, and the
fixtures captured from live lookups have their identifying values replaced.

## Releasing

The upstream project uses automated releases and publishes to PyPI.
GSTVerify is intended to be installed from this repository, not from the
upstream PyPI distribution. Before pushing to GitHub, review the inherited
release workflow and disable package publishing unless it is intentionally
configured for a separately owned package. See [CHANGELOG.md](CHANGELOG.md)
for the existing release history.

## Contributing

Issues and pull requests are welcome. See
[CONTRIBUTING.md](CONTRIBUTING.md) for the setup and the house rules; the
short version:

```bash
uv sync
uv run pytest -q && uv run ruff check . && uv run mypy && uv run pyright
```

Two rules matter more than the rest: **tests never touch the network**
(everything goes through `httpx.MockTransport`), and **no real taxpayer's data
in the repo** - fixtures use a public company's registration or a fictional,
checksum-valid GSTIN.

If the portal changes shape, that is a
[portal change issue](https://github.com/enressss/gst-verify/issues/new?template=portal_change.yml);
include the output of `--raw` with the identifying values replaced.

Everyone taking part is expected to follow the
[Code of Conduct](CODE_OF_CONDUCT.md).

For security issues in GSTVerify, use
[private vulnerability reporting](https://github.com/enressss/gst-verify/security/advisories/new)
if enabled. Do not disclose vulnerabilities or taxpayer data in public issues.
See [SECURITY.md](SECURITY.md) for security and data-handling guidance.

## Links

- [CLI guide](docs/cli.md) · [Library guide](docs/library.md) · [Recipes](docs/recipes.md) · [Portal reference](docs/portal.md)
- [Upstream repository](https://github.com/rahulgurujala/gst-validator) · [Upstream PyPI package](https://pypi.org/project/gst-validator/)
- [Changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md) · [Code of Conduct](CODE_OF_CONDUCT.md) · [Security policy](SECURITY.md)
- [Official GST developer portal](https://developer.gst.gov.in/) - the licensed GSP route for unattended, high-volume use

## License

MIT. Original copyright (c) 2026 Rahul Gurujala. See [LICENSE](LICENSE) for the complete license notice.
