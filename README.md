# A2A Agent Tools

Eleven MCP (Model Context Protocol) servers that help AI agents check their work, work through uncertain questions together, and settle the work they share. Seven check documents, charts, emails, contracts, and app store submissions. Three help a group of agents track hypotheses, resolve disagreements, and choose the next experiment. One settles multi-agent coalitions and reviews SLA disputes.

Ten are available as hosted pay-per-call tools through the Apify MCP server, across five Apify Actors. The eleventh, Coalition Clearing Referee, is hosted for free on a stateless Cloudflare Worker (Free Tier). The three multi-agent exploration tools and Coalition Clearing Referee can also run locally for free, with no runtime dependencies.

## Multi-agent exploration

| Step | Tool | What it does | Local runtime |
| --- | --- | --- | --- |
| 1. Record | [Hypothesis Graph Runtime](https://github.com/jmeitz-claw/hypothesis-graph-runtime-mcp) | Store hypotheses and evidence, track confidence and contradictions, and rank what to explore next. | Node.js 24+ |
| 2. Reconcile | [Epistemic Consensus & Argumentation Runtime](https://github.com/jmeitz-claw/epistemic-consensus-runtime-mcp) | Combine agents' votes, forecasts, evidence, and arguments; flag correlated voters and return a verdict per claim. | Python 3.12 |
| 3. Investigate | [VOI / Active Experiment Planner](https://github.com/jmeitz-claw/voi-experiment-planner-mcp) | Calculate the value of information and choose experiments within budget and latency limits. | Python 3.12 |

These tools are deterministic calculators. They do not generate hypotheses, decide whether evidence is true, or run experiments themselves.

### Chaining the three tools

The orchestrating agent maps data between the tools. There is no automatic connector between them.

1. **Record hypotheses.** Each proposing agent adds its hypothesis to Hypothesis Graph Runtime with `propose_hypothesis`. Other agents add evidence with `attach_evidence` and flag conflicts with `flag_contradiction`. Read the result with `synthesize_frontier`, or use `step_hypothesis_graph` and save the returned `state`.
2. **Reconcile the agents' views.** Turn the open hypotheses into `claims` for Epistemic Consensus & Argumentation Runtime. Collect each agent's `votes` and `forecasts`, and carry over evidence and its sources. Call `consensus_step`. Review `verdicts` and the warnings about correlated voters.
3. **Plan the next experiment.** If uncertainty remains, define mutually exclusive `hypotheses` for VOI / Active Experiment Planner. Derive their `prior` values from the consensus results and normalize them. Add candidate `actions` with utilities and candidate `experiments` with likelihoods, costs, and latency. Call `experiment_plan_step`.
4. **Close the loop.** Run the recommended experiment outside these tools, attach the observed evidence to the hypothesis graph, and repeat.

### Example: choosing a fix for slow checkout

This example uses illustrative data. Three agents are deciding whether to add a cache or optimize database queries.

**1. Hypothesis Graph Runtime** — `step_hypothesis_graph`:

```json
{
  "mode": "hypothesis-graph-step",
  "operations": [
    {
      "op": "propose_hypothesis",
      "id": "h_cache",
      "kind": "hypothesis",
      "statement": "Adding a read-through cache reduces checkout latency",
      "region": "performance",
      "prior": 0.5
    },
    {
      "op": "propose_hypothesis",
      "id": "h_query",
      "kind": "hypothesis",
      "statement": "Optimizing database queries reduces checkout latency",
      "region": "performance",
      "prior": 0.5
    }
  ],
  "returnQueue": {
    "topK": 2
  },
  "returnFrontier": true
}
```

**2. Epistemic Consensus & Argumentation Runtime** — `consensus_step`. The orchestrator frames the two hypotheses as labels of one claim. Each forecast is the agent's probability that caching is the better first fix; the orchestrator assigns the pooled value to `h_cache`.

```json
{
  "mode": "consensus",
  "claims": [
    {
      "id": "c_fix",
      "text": "Which change is the better first fix for checkout latency?",
      "labels": [
        "h_cache",
        "h_query"
      ]
    }
  ],
  "votes": [
    {
      "agent": "scout",
      "claim": "c_fix",
      "label": "h_cache",
      "confidence": 0.8
    },
    {
      "agent": "critic",
      "claim": "c_fix",
      "label": "h_query",
      "confidence": 0.6
    },
    {
      "agent": "analyst",
      "claim": "c_fix",
      "label": "h_cache",
      "confidence": 0.7
    }
  ],
  "forecasts": [
    {
      "agent": "scout",
      "claim": "c_fix",
      "p": 0.7
    },
    {
      "agent": "critic",
      "claim": "c_fix",
      "p": 0.4
    },
    {
      "agent": "analyst",
      "claim": "c_fix",
      "p": 0.65
    }
  ]
}
```

In this example, `verdicts[0].pooled_p` is approximately **0.5875**.

**3. VOI / Active Experiment Planner** — `experiment_plan_step`. The orchestrator uses that pooled probability and its complement as priors.

```json
{
  "mode": "experiment-plan",
  "hypotheses": [
    {
      "id": "h_cache",
      "prior": 0.5875
    },
    {
      "id": "h_query",
      "prior": 0.4125
    }
  ],
  "actions": [
    {
      "id": "build_cache",
      "utility": {
        "h_cache": 10,
        "h_query": -4
      }
    },
    {
      "id": "optimize_queries",
      "utility": {
        "h_cache": -4,
        "h_query": 10
      }
    }
  ],
  "experiments": [
    {
      "id": "cache_probe",
      "cost": 1,
      "latency": 1,
      "outcomes": [
        {
          "id": "cache_helps",
          "likelihood": {
            "h_cache": 0.9,
            "h_query": 0.2
          }
        },
        {
          "id": "no_change",
          "likelihood": {
            "h_cache": 0.1,
            "h_query": 0.8
          }
        }
      ]
    }
  ],
  "operations": [
    "compute_evpi",
    "score_experiment_evsi",
    "rank_next_experiments"
  ]
}
```

The planner recommends `cache_probe`. The `hypotheses` and `actions` arrays are required and must be non-empty. Priors must be >= 0 and not all 0; they are normalized if they do not sum to 1.

### Run the three tools locally

```bash
git clone https://github.com/jmeitz-claw/hypothesis-graph-runtime-mcp
git clone https://github.com/jmeitz-claw/epistemic-consensus-runtime-mcp
git clone https://github.com/jmeitz-claw/voi-experiment-planner-mcp
```

Add the servers to your MCP client, replacing `/absolute/path/to` with the parent directory of these clones:

```json
{
  "mcpServers": {
    "hypothesis-graph-runtime": {
      "command": "node",
      "args": ["/absolute/path/to/hypothesis-graph-runtime-mcp/hgr_mcp_stdio.cjs"]
    },
    "epistemic-consensus-runtime": {
      "command": "python3",
      "args": ["/absolute/path/to/epistemic-consensus-runtime-mcp/ecar_mcp_stdio.py"]
    },
    "voi-experiment-planner": {
      "command": "python3",
      "args": ["/absolute/path/to/voi-experiment-planner-mcp/voi_mcp_stdio.py"]
    }
  }
}
```

The local Hypothesis Graph Runtime keeps its graph in memory. Save the `state` returned by `step_hypothesis_graph` to keep it across restarts.

## Coalition clearing and SLA disputes

[Coalition Clearing Referee](https://github.com/jmeitz-claw/coalition-clearing-referee-mcp) is a deterministic, zero-dependency runtime for multi-agent coalition clearing, DAG critical-path delay blame attribution, exact Shapley settlement, and SLA dispute arbitration. It provides 10 MCP tools. Dispute rulings are advisory and do not rewrite the settlement ledger.

Run it locally on Node.js 20+:

```bash
git clone https://github.com/jmeitz-claw/coalition-clearing-referee-mcp
cd coalition-clearing-referee-mcp
node clearing_cli.mjs < demo_input.json
```

Start the local stdio MCP server with `node clearing_mcp_stdio.mjs`.

## All eleven tools

| # | Tool | Description | Hosted mode | Hosted price (Free tier) |
| --- | --- | --- | --- | --- |
| 1 | [Spreadsheet & PDF QA Verifier](https://github.com/jmeitz-claw/spreadsheet-pdf-qa-verifier-mcp) | Verify AI-generated Excel (.xlsx) and PDF files: formula errors, layout, blank pages. | Default spreadsheet/PDF check | $0.03 per Excel workbook; $0.02 per PDF |
| 2 | [PowerPoint Visual & Layout QA Verifier](https://github.com/jmeitz-claw/pptx-visual-layout-qa-verifier-mcp) | Check AI-generated PowerPoint (.pptx) slides for overflow, overlap, and off-slide content. | Default PowerPoint check | $0.03 per deck |
| 3 | [Word Visual & Layout QA Verifier](https://github.com/jmeitz-claw/docx-visual-layout-qa-verifier-mcp) | Check AI-generated Word (.docx) documents for clipped text, overlap, and placeholders. | `docx-visual-qa` (default) | $0.03 per document |
| 4 | [Chart & SVG Visual Layout QA Checker](https://github.com/jmeitz-claw/chart-svg-visual-layout-qa-verifier-mcp) | Check SVG, HTML, and PNG charts for overlapping, clipped, or low-contrast labels and legends. | `chart-visual-qa` (default) | $0.04 per chart |
| 5 | [HTML Email & Newsletter Rendering QA Checker](https://github.com/jmeitz-claw/html-email-visual-layout-qa-verifier-mcp) | Check HTML emails and .eml newsletters for Gmail clipping, mobile overflow, contrast, and links. | `email-visual-qa` (default) | $0.04 per email |
| 6 | [Contract Bundle Consistency & Cross-Reference Auditor](https://github.com/jmeitz-claw/contract-bundle-consistency-auditor-mcp) | Audit contract bundles for broken cross-references, term gaps, and party, date, or amount conflicts. | `contract-bundle` | $0.10 per bundle |
| 7 | [App Store Submission Preflight Auditor](https://github.com/jmeitz-claw/store-submission-preflight-auditor-mcp) | Preflight Apple, Chrome, and Shopify store submissions for mechanical rejection risks before review. | `submission-preflight` | $0.10 per submission |
| 8 | [Hypothesis Graph Runtime](https://github.com/jmeitz-claw/hypothesis-graph-runtime-mcp) | Deterministic hypothesis graph for multi-agent exploration: confidence, contradictions, queues. | `hypothesis-graph-step` | $0.10 per successful call |
| 9 | [Epistemic Consensus & Argumentation Runtime](https://github.com/jmeitz-claw/epistemic-consensus-runtime-mcp) | Deterministic multi-agent consensus: Dawid-Skene, opinion pools, Sybil checks, argumentation. | `consensus` | $0.10 per successful call |
| 10 | [VOI / Active Experiment Planner](https://github.com/jmeitz-claw/voi-experiment-planner-mcp) | Deterministic experiment planning: EVPI, EVSI, information gain, batches, D/A-optimal design. | `experiment-plan` | $0.10 per successful call |
| 11 | [Coalition Clearing Referee](https://github.com/jmeitz-claw/coalition-clearing-referee-mcp) | Deterministic coalition clearing, Shapley settlement, delay attribution, and SLA arbitration. | `coalition-clear` (Cloudflare Workers) | Free |

Hosted prices for tools 1–10 are billed to the caller's Apify account. Each Actor start also costs $0.00005 per GB of memory (minimum one). See each tool's pricing page for current prices. The seven checking tools run only on Apify; their GitHub repositories contain integration instructions.

## Connect to the hosted tools

The ten tools run on five Apify Actors. Connect to all five with one Streamable HTTP URL:

```text
https://mcp.apify.com?tools=balmy_carving/spreadsheet-pdf-qa-verifier,balmy_carving/pptx-visual-layout-qa-verifier,balmy_carving/docx-visual-layout-qa-verifier,balmy_carving/chart-svg-visual-layout-qa-verifier,balmy_carving/html-email-visual-layout-qa-verifier
```

Sign in with Apify OAuth, or send `Authorization: Bearer <your Apify API token>`. Each Actor appears as a tool named `balmy_carving--<actor-name>`. Each Actor hosts two tools, so pass the `mode` shown above for tools that list one.

| Hosted Actor | Tools |
| --- | --- |
| [spreadsheet-pdf-qa-verifier](https://apify.com/balmy_carving/spreadsheet-pdf-qa-verifier) · [Pricing](https://apify.com/balmy_carving/spreadsheet-pdf-qa-verifier/pricing) | [Spreadsheet & PDF QA Verifier](https://github.com/jmeitz-claw/spreadsheet-pdf-qa-verifier-mcp), [Epistemic Consensus & Argumentation Runtime](https://github.com/jmeitz-claw/epistemic-consensus-runtime-mcp) |
| [pptx-visual-layout-qa-verifier](https://apify.com/balmy_carving/pptx-visual-layout-qa-verifier) · [Pricing](https://apify.com/balmy_carving/pptx-visual-layout-qa-verifier/pricing) | [PowerPoint Visual & Layout QA Verifier](https://github.com/jmeitz-claw/pptx-visual-layout-qa-verifier-mcp), [VOI / Active Experiment Planner](https://github.com/jmeitz-claw/voi-experiment-planner-mcp) |
| [docx-visual-layout-qa-verifier](https://apify.com/balmy_carving/docx-visual-layout-qa-verifier) · [Pricing](https://apify.com/balmy_carving/docx-visual-layout-qa-verifier/pricing) | [Word Visual & Layout QA Verifier](https://github.com/jmeitz-claw/docx-visual-layout-qa-verifier-mcp), [Contract Bundle Consistency & Cross-Reference Auditor](https://github.com/jmeitz-claw/contract-bundle-consistency-auditor-mcp) |
| [chart-svg-visual-layout-qa-verifier](https://apify.com/balmy_carving/chart-svg-visual-layout-qa-verifier) · [Pricing](https://apify.com/balmy_carving/chart-svg-visual-layout-qa-verifier/pricing) | [Chart & SVG Visual Layout QA Checker](https://github.com/jmeitz-claw/chart-svg-visual-layout-qa-verifier-mcp), [App Store Submission Preflight Auditor](https://github.com/jmeitz-claw/store-submission-preflight-auditor-mcp) |
| [html-email-visual-layout-qa-verifier](https://apify.com/balmy_carving/html-email-visual-layout-qa-verifier) · [Pricing](https://apify.com/balmy_carving/html-email-visual-layout-qa-verifier/pricing) | [HTML Email & Newsletter Rendering QA Checker](https://github.com/jmeitz-claw/html-email-visual-layout-qa-verifier-mcp), [Hypothesis Graph Runtime](https://github.com/jmeitz-claw/hypothesis-graph-runtime-mcp) |

### Coalition Clearing Referee on Cloudflare Workers

Connect separately to this Streamable HTTP MCP endpoint. It is not part of the Apify URL above.

```text
https://coalition-clearing-referee.j-meitz.workers.dev/mcp
```

- REST JSON: `POST https://coalition-clearing-referee.j-meitz.workers.dev/v1/clear`
- [A2A Agent Card](https://coalition-clearing-referee.j-meitz.workers.dev/.well-known/agent.json)
- [MCP Server Card](https://coalition-clearing-referee.j-meitz.workers.dev/.well-known/mcp/server-card.json)

The hosted Worker applies a per-call work budget and, by default, runs every operation except counterfactual sensitivity. See its [repository](https://github.com/jmeitz-claw/coalition-clearing-referee-mcp) for input details and limits.

## Directory listings

All eleven tools are published in the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=jmeitz-claw&limit=100&version=latest) under `io.github.jmeitz-claw`, including [Coalition Clearing Referee 0.1.0](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.jmeitz-claw%2Fcoalition-clearing-referee/versions/latest). The hosted connectors for the ten Apify tools are also listed on Glama:

- [Spreadsheet & PDF QA Verifier on Glama](https://glama.ai/mcp/connectors/io.github.jmeitz-claw/spreadsheet-pdf-qa-verifier)
- [PowerPoint Visual & Layout QA Verifier on Glama](https://glama.ai/mcp/connectors/io.github.jmeitz-claw/pptx-visual-layout-qa-verifier)
- [Word Visual & Layout QA Verifier on Glama](https://glama.ai/mcp/connectors/io.github.jmeitz-claw/docx-visual-layout-qa-verifier)
- [Chart & SVG Visual Layout QA Checker on Glama](https://glama.ai/mcp/connectors/io.github.jmeitz-claw/chart-svg-visual-layout-qa-verifier)
- [HTML Email & Newsletter Rendering QA Checker on Glama](https://glama.ai/mcp/connectors/io.github.jmeitz-claw/html-email-visual-layout-qa-verifier)
- [Contract Bundle Consistency & Cross-Reference Auditor on Glama](https://glama.ai/mcp/connectors/io.github.jmeitz-claw/contract-bundle-consistency-auditor)
- [App Store Submission Preflight Auditor on Glama](https://glama.ai/mcp/connectors/io.github.jmeitz-claw/store-submission-preflight-auditor)
- [Hypothesis Graph Runtime on Glama](https://glama.ai/mcp/connectors/io.github.jmeitz-claw/hypothesis-graph-runtime)
- [Epistemic Consensus & Argumentation Runtime on Glama](https://glama.ai/mcp/connectors/io.github.jmeitz-claw/epistemic-consensus-runtime)
- [VOI / Active Experiment Planner on Glama](https://glama.ai/mcp/connectors/io.github.jmeitz-claw/voi-experiment-planner)

## License

The three locally runnable multi-agent exploration tools and Coalition Clearing Referee are released under the MIT License. See each repository for its license and usage details.
