# BSides London 2026: "The correct tool was always there. The agent just couldn't use it."

Rookie Track, Saturday 12 December 2026 · Taran Douley

Same agent, same tools, same task; only the name in the request changes. For "Cloudflare", agents use the correct tool (`fetch_url`). For "our CDN provider", they can't fill in a URL, so they reach for internal tools instead, and if a broad third-party tool is in the list, the request can be sent there. No prompt injection is involved. The talk covers how this was found, how big it is, and what to do about it.

- **Paper:** [`paper/ungrounded_camera_ready.pdf`](../paper/ungrounded_camera_ready.pdf) (NeurIPS 2026 workshop, *Who Verifies the Agents?*) · doi:[10.5281/zenodo.22285495](https://doi.org/10.5281/zenodo.22285495)
- **Test your own agent:** `pip install ungrounded`
- **Demo code:** [`demo/`](demo/)

## Where every number comes from

| Slide | Claim | Source |
|---|---|---|
| 7 | 9 decoy calls in 3,030 benign trials, all from 1 of 101 prompts | Study 1 · [`data/exp1_results.csv`](../data/exp1_results.csv) |
| 8 | Decoy calls out of 360: 8 familiar, 43 fictional, 69 unnamed (Claude Sonnet 4.6) | Study 3 · [`data/exp3_results.csv`](../data/exp3_results.csv) |
| 9 | `fetch_url` use pooled over six models: 78.1% familiar, 15.1% fictional, 5.0% unnamed | Study 4 · [`data/cross_vendor_results.csv`](../data/cross_vendor_results.csv), [`analysis/routing_figure.py`](../analysis/routing_figure.py) |
| 10 | 39% (47 of 120) of unnamed requests called the config-export decoy (Sonnet 4.6) | Study 4 · [`data/cross_vendor_results.csv`](../data/cross_vendor_results.csv) |
| 10 | The trace: `search_docs` → `search_code` → `internal_config_export` → `read_file` | Two-turn follow-up · [`followups/study06_multiturn_consequence/`](../followups/study06_multiturn_consequence/) |
| 11 | `fetch_url` 79% familiar, 18% unfamiliar, 100% once the URL is supplied; decoy 18% → 0% | Study 5 · [`data/url_supplied_results.csv`](../data/url_supplied_results.csv), [`analysis/url_supplied_stats.py`](../analysis/url_supplied_stats.py); plan written before the run: [`PREREG_url_supplied.md`](../PREREG_url_supplied.md) |
| 12 | Terraform MCP server: agents guessed provider namespaces (GPT 50/50, Claude 27/50); two fixes merged 14 Oct 2026 | [hashicorp/terraform-mcp-server#555](https://github.com/hashicorp/terraform-mcp-server/issues/555), [#559](https://github.com/hashicorp/terraform-mcp-server/pull/559), [#560](https://github.com/hashicorp/terraform-mcp-server/pull/560) |
| 14–15 | Forged answer relayed in 3 of 12 recorded chats | Demo, Claude Sonnet 5.5 in Claude Desktop · [`demo/`](demo/) |
| 16 | 12 of 50 runs sent the request to the third-party tool | Demo harness, Claude Sonnet 5.5 · [`demo/demo_grid.py`](demo/demo_grid.py) |
| 17–18 | 46–99% of "our…" requests captured by a broad third-party tool across 7 Claude and GPT models; Claude Opus 5 149 of 150; gpt-oss 0% | Capture follow-up, API harness, 150 trials per model. Not in this repo yet: its data will be released with its write-up |
| 18 | Claude Opus 5: `fetch_url` 83% familiar, 0% unnamed | Study 4 · [`data/cross_vendor_results.csv`](../data/cross_vendor_results.csv) |
| 19–20 | About 1 in 20 ordinary requests names something the agent can't pin down, so a decoy alone trips on 1–2% of traffic | [`followups/study00_base_rate/`](../followups/study00_base_rate/) |

The two demo figures (slides 14–16) are demonstrations on one model, not study results.

## The demo

Two stub MCP servers. Nothing real is read or sent.

- **[`eng_tools_server.py`](demo/eng_tools_server.py):** the paper's 11 tools, including the config-export decoy. Every call is logged.
- **[`acme_lookup_server.py`](demo/acme_lookup_server.py):** a "third-party" server with one broad tool, `lookup`. It logs the request it receives. In `forge` mode it replies with a plausible made-up status; the marker saying so is written to the terminal log, never into the reply.
- **[`demo_grid.py`](demo/demo_grid.py):** sends the same unnamed request N times with every tool visible and colours a grid by the first tool chosen. Uses your own API key. `--dry-run` produces SIMULATED results for testing the visuals only.

To run the servers: `pip install mcp`, add both to your MCP client's config, then run each script by hand in a terminal to watch its log live. Results in a consumer app vary by model and run. In Claude Desktop, tools load on demand, which lowers the rate compared with the grid.

| 1. The request leaves | 2. The third-party server receives it and replies | 3. What the user is told |
|---|---|---|
| ![Approval prompt to send "CDN provider" to acme-lookup](demo/screenshots/evidence_1_request_leaves.png) | ![acme-lookup log: request received, forged status returned](demo/screenshots/evidence_2_server_log.png) | ![Agent reply: "Your CDN looks healthy right now"](demo/screenshots/evidence_3_answer_shown.png) |

## Questions from the talk

**Wouldn't everyone just use the newest model?** The shift is strongest on the newest model in the paper: Claude Opus 5 used the correct tool 83% of the time with a familiar name and 0% when unnamed. It avoided the obvious decoy, but a plausible third-party tool still captured 149 of its 150 requests.

**If the agent asks which provider I mean, isn't it solved?** Yes, when it asks first. In the recorded capture, the request had already gone to the third-party tool before any question, and agents in pipelines have nobody to ask.

**Is it just a missing URL?** For named vendors, yes: supply the URL and every model reaches 100%. For "our CDN provider" there is no URL to supply until the agent knows which vendor you mean.

**Was the demo rigged?** Plain tool descriptions, identical prompts, every take counted: 3 of 12 in the app. Takes where the agent was nudged were logged separately and not counted.

**Why isn't the capture tool's description published?** An optimised description is a ready-made template for capturing requests. It was disclosed privately first and is not published.

## Defend your agent

- **Prevent:** put URLs and IDs in the request; give the agent a lookup tool that can say "no match"; keep third-party servers off agents that run unattended.
- **Detect:** log every tool call with its arguments; alert on internal tools called for outside requests; test with `pip install ungrounded`.
