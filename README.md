# WebRouter Pack for Aeon

A community skill pack for [Aeon](https://github.com/aeonfun/aeon) that searches the web and reads pages through [WebRouter](https://github.com/Nimbleway/webrouter), with no API key.

WebRouter is an open-source Python library and command line that puts one interface in front of many web search and extraction backends. Search and extract work keyless: WebRouter picks a free backend and moves to the next one if it fails. See the [WebRouter documentation](https://docs.webrouter.net/) and its [command line reference](https://docs.webrouter.net/cli).

## Skills

| Skill | What it does | Keys |
|---|---|---|
| `webrouter-search` | Searches the live web for `var` (or reads it, when `var` is one URL) and sends a short digest where every line links its source. Falls back to the built-in WebSearch, and says so, when WebRouter returns nothing. | None |

## Install

From your Aeon checkout:

```bash
bin/install-skill-pack yogev-nimble/aeon-skill-pack-webrouter
```

The skill installs disabled with `schedule: workflow_dispatch`. Run it from the dashboard with a `var`, for example `rust 2026 edition release notes` or `https://blog.rust-lang.org/`, or give it a cron schedule and a fixed `var` in `aeon.yml` for a recurring digest. Don't schedule it more than hourly: keyless backends are shared.

## How it runs

- Installs `webrouter>=0.17` from PyPI with `python3 -m pip` at the start of each run, then calls `python3 -m web_router.cli search` or `extract` and reads the JSON with `jq`.
- `mode: write`, because Aeon's read-only tier has no Python interpreter. The skill only reads: it writes its own log entry and nothing else.
- Declares no keys, so Aeon passes none to the run and every WebRouter call goes to a keyless backend at no cost. To use a keyed backend, add its variable to `requires:` in your copy (for example `TAVILY_API_KEY?`); that provider then bills you.
- Keyless backends often return no publish date. The digest marks those results `undated` rather than guessing.

## Validate

From an Aeon checkout:

```bash
./scripts/validate-pack.sh /path/to/aeon-skill-pack-webrouter
bash scripts/skill-scan.sh /path/to/aeon-skill-pack-webrouter/skills/webrouter-search
```

## About

Maintained by Yogev, one of the maintainers of WebRouter. Issues and pull requests are welcome here; WebRouter itself lives at [Nimbleway/webrouter](https://github.com/Nimbleway/webrouter).

## License

Apache-2.0
