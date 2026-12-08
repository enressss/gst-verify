# Contributing

Thanks for taking the time. Bug reports, portal-shape fixes and docs
improvements are all welcome. Taking part means following the
[Code of Conduct](CODE_OF_CONDUCT.md).

## Getting set up

```bash
git clone https://github.com/enressss/gst-verify.git
cd gst-verify
uv sync
uv run pytest
```

[uv](https://docs.astral.sh/uv/) manages the environment; you do not need to
create a virtualenv yourself. Python 3.13+ is required.

## Where things live

```
src/gst_validator/
  __init__.py    package initialization, public API exports and version information
  gstin.py       the number itself: the three layouts, checksum, what each encodes
  taxpayer.py    what the portal returns: details, address, jurisdiction, profile
  search.py      the portal's other searches: codes, lists, applications, notices
  captcha.py     the captcha image
  bulk.py        validating and enriching many at once
  client.py      the sync and async HTTP clients
  cache.py       the in-memory and on-disk caches
  limits.py      pacing, request coalescing and the circuit breaker
  cli.py         the command line, a thin shell over the rest
  exceptions.py  the one exception tree
  _parsing.py    shared normalisers for the portal's loose JSON
  models.py      re-exports the types, so older imports keep working
  __main__.py    so `python -m gst_validator` works

scripts/
  check_state_master.py  diffs the state table against the portal's own
                         master; a maintainer tool, run before a release
```

Tests mirror that: `test_gstin.py`, `test_taxpayer.py`, `test_search.py`,
`test_client.py`, `test_cache.py`, `test_bulk.py`, `test_cli.py`, `test_limits.py` and
`test_packaging.py`, with shared payloads and helpers in `tests/support.py`.

## Before opening a pull request

Run what CI runs:

```bash
uv lock --check              # the lockfile matches pyproject.toml
uv run ruff check .          # lint
uv run ruff format .         # format
uv run mypy                  # strict type check
uv run pyright               # strict type check, second opinion
uv run pytest -q             # tests
```

All of these must pass. CI runs the same commands on every push and pull
request, and installs with `uv sync --locked` so a stale lockfile fails there
rather than silently resolving to something else.

The state table in `gstin.py` is hardcoded so that decoding stays offline.
It goes stale when the portal changes - Ladakh was added in 2019, and Dadra
and Nagar Haveli merged with Daman and Diu in 2020 - so run
`uv run scripts/check_state_master.py` before a release. It is not a test,
because tests never touch the network.

If you change dependencies, run `uv lock` and commit the updated
`uv.lock` file. Automated upstream release publishing is disabled
in GSTVerify. Maintain the lockfile and version information manually
when necessary.

## House rules

- **Tests never hit the network.** Every HTTP call goes through
  `httpx.MockTransport`. If you add an endpoint, add a fixture under
  `tests/fixtures/` with the real payload shape. The modules are listed under
  [Where things live](#where-things-live).
- **Never commit a real taxpayer's data.** Fixtures use either a public
  company's registration or a fictional, checksum-valid GSTIN. Do not add
  someone's name, address or GSTIN to this repo. The practitioner directory
  returns private individuals' contact details: the fixture for it is
  invented, and must stay that way.
- **Keep it typed.** Both type checkers run in strict mode. Public functions
  are annotated; `Any` only at the JSON boundary, narrowed immediately.
- **Never make the portal easier to hammer.** It blocks a whole address
  that bursts, and that address belongs to whoever deployed this. Anything
  new that reaches the network goes through the paced helpers, so the
  limiter and the circuit breaker apply; a test counts direct uses of the
  httpx client and fails when a new one appears. Features that would raise
  the request rate need a reason, and defeating the captcha is not on the
  table at all.
- **Machine output stays plain.** The human table is rendered with rich, but
  `--json` and `--raw` are written with `print()` so pipes and `jq` get
  byte-exact output. Progress messages belong on stderr.
- **Model the portal, do not guess it.** New fields come from an observed
  response, never from a blog post. Add the key to the model and to that
  model's key set (`_MAPPED_KEYS`, `_REGISTRATION_KEYS`), and let the
  `unmapped == {}` tests prove nothing was dropped.
- **Keep a raw body only where something round-trips it.**
  `TaxpayerDetails.raw` exists because the disk cache stores it and must
  survive the models growing. `Registration` keeps none: every key it
  receives has a field, and `unmapped` carries anything new. A second copy of
  a payload nothing re-reads is weight without a job.

## When the portal changes

The GST portal is undocumented and can change without notice. If a field
stops parsing:

1. Capture the real body with `gst-validator <GSTIN> --raw`.
2. Strip anything identifying and add it to `tests/fixtures/`.
3. Add the key to the model and to that model's key set.

A failing `unmapped == {}` assertion is the intended signal, not a flake.

## Commit messages

This repository uses Conventional Commits to maintain a clear
development history.

Examples:

```text
feat: add new functionality
fix: resolve validation error
docs: update project documentation
test: add offline test fixtures
chore: update dependencies
```

## Releasing (maintainers)

GSTVerify is maintained independently from the upstream project.
Automatic PyPI publishing is disabled.

Before creating a release:

1. Run the complete test suite.
2. Check code quality and type safety.
3. Ensure the lockfile is current.
4. Update the changelog with verified changes.
5. Build the package using `uv build`.
