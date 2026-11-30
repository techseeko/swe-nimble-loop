# SWE Nimble Loop

A browser visualizer for a development loop with a local Bespoke Nimble 9B router and cloud subagents. Watch handoffs between a planner, coder, security scanner, reviewer, and deployment agent alongside token, cost, and elapsed-time totals.

[Open the hosted visualizer](https://swe-nimble-loop.netlify.app)

The repository contains a single static `index.html` with its styles, SVG graph, and JavaScript included. It starts in **Demo** mode with simulated runs. It does not run a model, write code, scan a repository, or deploy software itself.

## Screenshots

| Demo dashboard | Routing graph and trace |
| --- | --- |
| ![Nimble development-loop dashboard in Demo mode with local and cloud token-cost totals](./Bespoke%20Nimble%209B%20-%20Subagent%20Dev.jpeg) | ![Nimble routing graph highlighting the reviewer and a timestamped routing trace](./ROUTING%20TRACE.jpeg) |

## Features

- Animate the active agent and routing edges in an SVG graph.
- Follow a rolling trace of up to 30 events.
- Compare local tokens, cloud tokens and costs, hybrid elapsed time, and an estimated all-reasoning baseline.
- Pause, resume, and reset the demo loop.
- Switch to **Live SSE** to display events from an external backend.
- Remember the live stream URL and task specification in browser `localStorage`.

Demo timings, token counts, costs, and agent outcomes are generated in the page. The displayed ~100 ms routing and $0 API cost are simulation assumptions, not measured benchmarks or a claim that local compute is free.

## Run locally

Open `index.html` directly in a modern browser, or serve the repository with Python 3:

```sh
python3 -m http.server 5173
```

Then open [localhost:5173](http://localhost:5173). There are no package dependencies, install steps, or build commands. Any static host can serve `index.html`.

## Connect a live event stream

An SSE backend is optional and must be supplied separately. The page's setup panel mentions a FastAPI `server.py` bridge, but that file and the model/orchestration backend are not included in this repository.

1. Run an external server that provides a `text/event-stream` endpoint accessible to the browser.
2. Select **Live SSE**, enter its URL and an optional task specification, then press **Connect**. The default URL is `http://localhost:8000/stream-loop`; the specification is sent as a `spec` query parameter.
3. Emit JSON in standard SSE `data:` messages. Send `{"done":true}` when the run finishes.

Example events:

```text
data: {"node":"nimble","next":"coder","label":"Nimble -> coder (95ms, $0)","localTok":680,"cloudTok":0,"cloudUsd":0,"hybridSec":0.095,"baseSec":3.8,"baseUsd":0.008}

data: {"node":"coder","label":"Implementation complete","localTok":0,"cloudTok":1400,"cloudUsd":0.01106,"hybridSec":2.4,"baseSec":2.4,"baseUsd":0.01106}

data: {"done":true}

```

| Field | Meaning |
| --- | --- |
| `node` | Active node: `planner`, `nimble`, `coder`, `security`, `reviewer`, or `deploy` |
| `next` | Optional routing target used to highlight a Nimble handoff |
| `label` | Text shown in the routing trace |
| `localTok`, `cloudTok` | Token increments for this event |
| `cloudUsd` | Cloud-cost increment in USD |
| `hybridSec` | Hybrid elapsed-time increment in seconds |
| `baseSec`, `baseUsd` | Baseline time and cost increments for comparison |

Numeric values are added to running totals, so send per-event increments rather than cumulative totals. The client also recognizes aliases such as `nimble_gatekeeper`, `coder_subagent`, and `pr_reviewer`.

You can prefill and connect through `?sse=<encoded-stream-url>&spec=<encoded-task>`. Cross-origin streams need suitable CORS headers, and an HTTPS-hosted page needs an HTTPS-accessible stream. If no events arrive within six seconds or the initial connection fails, the page falls back to Demo mode. A disconnect after events have arrived stops the stream and reports the interruption.

## Checks and limitations

There is no automated test suite or build pipeline in this repository. To check changes manually, confirm that the demo updates totals and highlights routes, exercise pause/resume/reset, and use a compatible SSE server to verify live events and run completion. An unreachable stream should return to the demo.

Live accuracy depends on the events provided by your backend. The visualizer accumulates and displays those values; it does not measure inference performance or verify agent results.
