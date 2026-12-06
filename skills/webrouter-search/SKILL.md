---
name: webrouter-search
description: Search the live web, or read one page, through WebRouter's keyless backends and deliver a short sourced digest; falls back to WebSearch when WebRouter returns nothing
metadata:
  title: WebRouter Search
  mode: write
  category: basics
  var: ""
  tags:
    - web
    - search
    - research
  requires: []
---

> **${var}**: a search query, or one `https://` URL to read. When empty, searches for current notable developments in AI and developer tools.

Today is ${today}. Search the web for **${var}** with [WebRouter](https://github.com/Nimbleway/webrouter) and send a short digest of what it found, with the source of every line.

## Overview

WebRouter is an open-source Python library and command line that puts one interface in front of many web search and extraction backends. Search and extract work with **no API key**: WebRouter picks a keyless backend, and if that one fails it tries the next. This skill runs the `webrouter` command line through `python3 -m web_router.cli`, so it needs no account, no key and no MCP server.

- **Search**: ranked results with title, URL and page text.
- **Read**: when `${var}` is a single URL, the page comes back as markdown.
- **No key needed**: this skill declares no keys, so the run passes none to WebRouter and every call goes to a keyless backend, free.
- **Fallback**: if WebRouter fails or returns nothing, the run continues with the built-in WebSearch (or WebFetch for a URL) and says so.

Why `mode: write`: the read-only tier has no Python interpreter, and WebRouter is a Python package. This skill only reads. It writes nothing to the repo except its own log entry, and touches no GitHub state.

## Phase 1: Install WebRouter

One call. `--user` keeps the install in the runner's home; `--break-system-packages` lets pip install on the runner's system Python (Ubuntu 24.04 marks it externally managed), which is harmless on a throwaway runner:

```bash
python3 -m pip install --quiet --disable-pip-version-check --user --break-system-packages "webrouter>=0.17"
```

Then confirm it runs:

```bash
python3 -m web_router.cli --version
```

It prints `webrouter 0.17.0` or later. If either call fails (no network, no pip), set `SOURCE_PATH=websearch` with `REASON=INSTALL` and go to [Fallback](#fallback).

## Phase 2: Search or read

`QUERY` = `${var}`, or `current notable developments in AI and developer tools` when it is empty. Pick the mode in prose, no shell test: `${var}` that is a single `https://` or `http://` URL is `MODE=read`, anything else is `MODE=search`.

Each call below is one command with QUERY or the URL written in literally, inside double quotes. Escape any `"` in the query as `\"`. WebRouter prints one JSON object on stdout; on failure stdout is empty, stderr holds `{"error": {"type": ..., "message": ...}}` and the exit status is not 0.

### `MODE=search`

```bash
python3 -m web_router.cli search "<QUERY>" -n 10 --no-data-apis --timeout 60 | jq -r '"webrouter provider=\(.provider) cost_usd=\(.cost_usd) results=\(.results | length)", (.results[] | [(.title // ""), (.url // ""), ((.description // .content // "") | gsub("\\s+"; " ") | .[0:300]), (.published_date // "undated")] | @tsv)'
```

The first line names the keyless backend that answered (for example `nimble`, `tavily`, `you-mcp` or `exa-mcp`) and its cost, which is `0` on the keyless tier. Each row after it is one result: title, URL, an excerpt, date.

For a time-bound query (news, releases, "this week"), add `--recency week` (or `day`, `month`). Keyless backends often leave `published_date` empty, so a row shows `undated`; never invent a date for it.

To go deeper on the two or three most relevant results, read them in one call, URLs written in literally:

```bash
python3 -m web_router.cli extract "<URL_1>" "<URL_2>" "<URL_3>" --format markdown --timeout 90 | jq -r '.documents[] | "### \(.url)", (.content // "" | .[0:3000])'
```

### `MODE=read`

```bash
python3 -m web_router.cli extract "<URL>" --format markdown --timeout 60 | jq -r '"webrouter provider=\(.provider) cost_usd=\(.cost_usd) documents=\(.documents | length)", (.documents[] | "### \(.title // .url)", (.content // "" | .[0:12000]))'
```

### Decide

In prose, no `if` block:
- At least one result (search) or a document with non-empty content (read): `SOURCE_PATH=webrouter`.
- Otherwise `SOURCE_PATH=websearch`, with `REASON` = `EMPTY` (exit 0, nothing usable), `ERROR_<type>` (the `type` from the stderr JSON, e.g. `ERROR_ProviderError`), or `INSTALL` (Phase 1 failed).

### Fallback

When `SOURCE_PATH=websearch`, don't end the run empty. Record why with one call, values written in literally:

```bash
echo "webrouter fallback=websearch reason=<REASON>"
```

Then run the same QUERY through the built-in **WebSearch** tool (or the URL through **WebFetch** for `MODE=read`) and continue with those results. Fall back once per run. If that is empty too, report that neither source returned results.

## Phase 3: Write the digest

Pick the 5 to 7 results that best answer QUERY. Drop duplicates, results without a URL, and pages that are only navigation or ads. For `MODE=read`, summarize the page in 5 to 10 bullets with the facts that matter.

```
*WebRouter search: ${today}*

Query: "<QUERY>"
Source: <SOURCE>

1. **[Title](URL)**: one or two sentences on what this page says about the query. (date or undated)
2. ...

Takeaway: two sentences on what the results add up to.
```

`<SOURCE>` is exactly one of `WebRouter (<provider>, keyless)` or `WebSearch (fallback: <REASON>)`, matching `SOURCE_PATH`. Never present fallback results as WebRouter results.

## Phase 4: Deliver and log

Send the digest with `./notify`, body on stdin in one call with a quoted heredoc:

```bash
./notify <<'EOF'
<the digest>
EOF
```

This skill is `mode: write`, so the workflow does not log for it. Append its entry to `memory/logs/${today}.md` with the Write or Edit tool, under a `### webrouter-search` heading:

```
### webrouter-search
- Query: "<QUERY>" (MODE=<search|read>)
- Source: <SOURCE>
- Results: N found, M delivered
```

Write nothing else to the repo and make no commits of your own beyond what the workflow does with the log.

## Network

WebRouter makes its own HTTPS calls to public keyless search and extraction endpoints from inside `python3 -m web_router.cli`; no key, header or placeholder is involved, so nothing goes through `./secretcurl`. The install goes to PyPI through pip. The fallback uses the built-in WebSearch and WebFetch tools.

**Shell shape.** Each Bash call is one allowed command (pipes are fine). Don't set variables (`X=$(...)`), use `if` / `case` / `[ ... ]` tests, `$(...)`, or join commands with `;`, `&&` or `||`: write every value into the command literally and make decisions in prose. Don't redirect output into a file; pipe it into `jq`.

## Keys

None. WebRouter reads backend keys from the process environment, and Aeon passes a run only the keys its skill declares in `requires:`. This skill declares none, so every call stays on the keyless tier and costs nothing. To use a keyed backend instead (Tavily, Exa, Brave, Nimble and others), add its variable to `requires:` in your copy (for example `TAVILY_API_KEY?`); WebRouter then routes to it and that provider bills you. `python3 -m web_router.cli providers` lists what a run can reach.

## Constraints

- Never print, log or notify a credential.
- Attribute every line of the digest to its URL.
- Say which path served the results: WebRouter and its backend, or the WebSearch fallback.
- Don't schedule this more than hourly; keyless backends are shared and rate-limited.
- Only `search` and `extract`. Don't call `answer`, `research`, `browse` or `live-data`: those bill and need keys.
