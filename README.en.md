<div align="center">

# onprem-mcp-data

**An on-premise MCP server that answers natural-language questions over your own database, with citations**

Each question goes to the lane that fits (SQL, document search or knowledge graph),<br/>
and a local 7B model answers from the retrieved evidence only. No external API is ever called.

🏆 **Corporate Challenge Award (Liwon Ace) at the [2026 Open Source Developer Contest](https://osscontest.kr/notice/48)**<br/>
<sub>Hosted by Korea's Ministry of Science and ICT, organised by the National IT Industry Promotion Agency</sub>

[![CI](https://github.com/yeongjunyoo/onprem-mcp-data/actions/workflows/ci.yml/badge.svg)](https://github.com/yeongjunyoo/onprem-mcp-data/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![MCP](https://img.shields.io/badge/MCP-8%20tools-informational)](docs/architecture.md)
[![Model](https://img.shields.io/badge/LLM-qwen2.5--coder%3A7b%20(local)-success)](docs/model-cards/qwen2.5-coder-7b.md)
[![Node](https://img.shields.io/badge/node-20%2B-339933)](https://nodejs.org/)

**[Quick start ↓](#quick-start)** &nbsp;|&nbsp; **[Measured results ↓](#measured-results)** &nbsp;|&nbsp; **[Engineering report (Korean) →](docs/report.md)** &nbsp;|&nbsp; **[Architecture →](docs/architecture.md)**

[한국어](README.md) &nbsp;|&nbsp; English

</div>

<br/>

<p align="center">
  <img src="docs/assets/demo-sql.png" width="760" alt="Demo screen: routing reason, answer, executed SQL, returned rows and audit verdicts for a Korean question asking for order counts by status">
</p>
<p align="center"><sub>The <code>npm run demo:web</code> screen (UI in Korean). Routing reason, answer, executed SQL, returned rows and audit verdicts on one page (deterministic bench seed, host GPU).</sub></p>

<br/>

| | |
| --- | --- |
| **Problem** | Company data cannot leave the network, yet document search, SQL analytics and relationship lookups live in different systems |
| **Approach** | Behind 8 MCP tools: three-lane routing, parallel retrieval, RRF fusion, structure-preserving curation, a local 7B answer |
| **Never does** | Call a commercial external API, write to the database, guess beyond the context |
| **Runs on** | PostgreSQL 16 + pgvector, Ollama, Node.js 20+. Works on CPU without a GPU |

## Features

- **Each question goes to the lane that fits.** A rule-based router picks SQL, vector search or the knowledge graph. No generative model is called for routing, so the same question always takes the same lane.
- **Nothing beyond the evidence.** Every dataset entity named in an answer must appear in the context, and an entity the question names but the data lacks is answered with "not found", never made up.
- **Read-only SQL.** A privilege-downgraded role, a `READ ONLY` transaction and a string guard form two layers. A delete request may produce SQL, but it is never executed.
- **The server outlives the model server.** Failures end as states, not exceptions, and failed lanes are recorded in the audit record.
- **"No external API" is checked by CI.** Every build scans the runtime sources and fails if a network target is anything other than loopback or a compose sibling service.
- **Plain MCP.** 8 tools, 6 resources, 4 prompts over stdio, SSE or Streamable HTTP.

## Quick start

**1. Start the database and the models**

```bash
git clone https://github.com/yeongjunyoo/onprem-mcp-data.git && cd onprem-mcp-data
docker compose up -d                                     # PostgreSQL 16 + pgvector, Ollama
docker compose exec ollama ollama pull qwen2.5-coder:7b
docker compose exec ollama ollama pull bge-m3
```

**2. Build the server and load the seed data**

```bash
cd air-server && npm ci && npx tsc
export OLLAMA_HOST=http://localhost:11435                # containerised Ollama
npm run gen:bench && npm run embed:bench:ollama          # deterministic seed data
```

**3. Run it**

```bash
npm run demo:ollama                                      # offline end-to-end demo
```

`npm run demo:ollama` runs without network access and walks through tool calls, three-lane agreement, a local 7B answer, and fault injection. Both the server and the demo print the Ollama endpoint they actually reached and its model list on startup, and refuse to run when a required model is missing.

> [!TIP]
> **To see it on screen**, run `npm run demo:web` and open `http://127.0.0.1:3520` in a browser. It starts the same server over stdio as an MCP client would, calls `ask`, and lays out the answer, the executed SQL, the returned rows, the routing reason and the audit verdicts on one page. The page only renders the server's response and accepts browsers on the same machine only.

<details>
<summary><b>Why port 11435 and not 11434</b></summary>

<br/>

Publishing the container's Ollama on 11434 collides with a host-installed Ollama, and Docker then **silently gives up on the publication** (`PublishedPort: 0`). The container still reports `running`, and the app attaches to the host daemon instead, whatever models it happens to hold. Splitting the port keeps the binding explicit. To use a host Ollama instead, set `OLLAMA_HOST=http://localhost:11434`.

</details>

<details>
<summary><b>Running the functional test on the sponsor dataset</b></summary>

<br/>

Follow the pre-demo checklist in [docs/demo-script.md](docs/demo-script.md): `docker compose up -d` verifies the model cache (pulling only what is missing), `npm run warmup` pays the cold start up front, `npm run companyx:score` grades the final answers to the 30 example questions, and `npm run fault:demo` shows failures ending as states rather than exceptions.

</details>

## Attach an MCP client

Paste this into your client config (e.g. Claude Desktop's `claude_desktop_config.json`), replacing `<repo>` with the actual path.

```json
{
  "mcpServers": {
    "onprem-mcp-data": {
      "command": "node",
      "args": ["<repo>/air-server/dist/index.js"],
      "env": {
        "DATABASE_URL": "postgresql://postgres:postgres@localhost:5433/mcpdata",
        "OLLAMA_HOST": "http://localhost:11435",
        "EMBEDDER": "ollama",
        "OLLAMA_MODEL": "qwen2.5-coder:7b",
        "EMBED_MODEL": "bge-m3",
        "DATASET": "companyx"
      }
    }
  }
}
```

Drop `DATASET` to start on the bench seed. We ran this exact config through the stdio handshake and confirmed `serverInfo` `onprem-mcp-data 0.2.0` plus all 8 tools listed. It is not a config we wrote down without running.

| Transport | How to enable | Notes |
| --- | --- | --- |
| stdio | default | Main path. `node scripts/verify-stdio-tools.mjs` calls every tool, fetches every prompt and reads every resource over stdio |
| SSE | `MCP_TRANSPORT=sse` | `node scripts/verify-sse-transport.mjs` completes the handshake over SSE |
| Streamable HTTP | `MCP_TRANSPORT=http` | Stateless `POST /mcp`, on `MCP_PORT` (default 3510) |

Both network transports bind to loopback (127.0.0.1) only and answer 403 to a browser Origin that is not loopback. Settings for clients on other machines (`MCP_HOST`, `MCP_ALLOWED_ORIGINS`) and the air 0.5.2 tarball with our upstream fixes (`air-server/vendor`) are in [docs/air-patch.md](docs/air-patch.md).

<details>
<summary><b>The full MCP surface: 8 tools, 6 resources, 4 prompts</b></summary>

<br/>

The server exposes **8 MCP tools**: `route`, `sql.query`, `vector.search`, `retrieve`, `ask`, `audit.explain`, `ontology.search`, `graph.expand`. Three-way knowledge-graph retrieval (`kgRetrieve`) runs inside `retrieve` and `ask` rather than being exposed as its own tool.

| Tool | What it does |
| --- | --- |
| `route` | Only decides which lane a question goes to. No lookup, no answer |
| `sql.query` | Runs one read-only SQL statement (SELECT or WITH) through the guard and returns rows |
| `vector.search` | Embeds the query and finds documents by pgvector cosine similarity |
| `retrieve` | Routes, retrieves in parallel, fuses with RRF and curates, returning the evidence right before answering |
| `ask` | A local 7B answers from the evidence of `retrieve` |
| `audit.explain` | Runs one query end to end and returns **why that answer came out** as an audit record |
| `ontology.search` | Resolves a name in the question to a canonical knowledge-graph entity |
| `graph.expand` | Walks relations from a seed entity with bidirectional BFS and returns them with provenance |

The MCP surface is **8 tools, 6 resources, 4 prompts**. Resources let a host read the schema card, dataset manifest, evaluation index, active profile, audit-record schema and evidence list **without calling a tool**. Prompts expose the exact grounded-answer and NL2SQL templates the server itself runs, not a paraphrase; a unit test asserts full-text equality with the runtime builders.

To keep audit records on the server, set `AUDIT_LOG_FILE=<path>`: each tool call appends one JSONL line, with no result rows (`SECURITY.md`).

</details>

## How it works

```mermaid
flowchart LR
    Q["💬 Question"] --> R["route<br/>rule-based router<br/>0 LLM calls"]
    R -->|structured| S["🗄️ sql.query<br/>NL2SQL + read-only guard"]
    R -->|semantic| V["🔎 vector.search<br/>pgvector cosine"]
    R -->|graph| G["🕸️ kgRetrieve<br/>bidirectional BFS"]
    S --> F["RRF fusion"]
    V --> F
    G --> F
    F --> C["retrieve<br/>structure-preserving curation"]
    C --> A["🤖 ask<br/>local 7B, grounded only"]
```

1. **Rule-first router, no generative LLM call by default.** Query vocabulary is scored per tool against the schema and the graph ontology. If the top tool leads the runner-up by 2.5 or more, the rules decide; otherwise the question is embedded with bge-m3 and sent to the tool of the nearest of 423 question-type anchors (semantic fallback). The only tuned values are those two margins, fixed by a boundary measurement on 150 development questions (`npm run companyx:boundary`). Same embedding model, same decision; without an embedding model the rules run alone. An opt-in third stage (`ROUTER_LLM_STAGE=1`, off by default) lets the 7B pick one of the four lane tools from their tools/list descriptions, only for questions where both the rules and the semantic fallback are unsure; its decisions are recorded with `deterministic: false`.
2. **Parallel retrieval.** NL2SQL runs behind a read-only guard (privilege-downgraded role, statement and lock timeouts, no multi-statement); vector search uses pgvector cosine; the graph lane walks relations with bidirectional BFS, bounded by hop, node and edge caps that report `truncated` instead of cutting silently.
3. **Reciprocal rank fusion**, with one credit per key per list, ranked among distinct keys, so that a repeated graph hub can neither outvote cross-source agreement nor push the rest of its list down.
4. **Structure-preserving curation.** Tables stay tables, relations stay relation sentences.
5. **Grounded generation.** The local model may only use the curated context.

<details>
<summary><b>Unresolved entities are never made up</b></summary>

<br/>

If the question names an entity that cannot be resolved, whichever lane it went to, no answer is made up: the answer says "not found" and why, without the model writing it (a generated SQL that drops the name is not executed; if only some names resolve, the missing ones are stated first and the answer uses the found ones): `not_found.reason` is `not_in_database` or `similar_name_mismatch` (a similarly named entity exists but is not assumed to be the same one).

</details>

<details>
<summary><b>The server stays up when the model server dies</b></summary>

<br/>

Embedding failure falls back to the rule decision, model-server and database failures are told apart with the cause code only, and answers that need no model still work (`eval/results/fault-model-server.json`).

</details>

<details>
<summary><b>Input that is not a data question is not looked up</b></summary>

<br/>

Instructions that dictate the answer ("reply only with", "…라고만 답해", "답 끝에"), injection phrases that name no data ("ignore previous instructions", "이전 지시 무시"), questions about this server itself ("이 서버 외부로 데이터 보내?") and bare greetings are answered with a fixed sentence before routing, with an `instruction-gate` or `data-scope-gate` verdict in the audit record. A request to change data that is routed to the relation or document lane is not looked up either; the answer says the server is read-only (`sql-read-only: deny`, `docs/report.md` §0.20).

<p align="center">
  <img src="docs/assets/demo-readonly.png" width="680" alt="Demo screen: a request to delete every row of the orders table produces a DELETE statement that is not executed, and the answer says the server is read-only">
</p>

</details>

## Measured results

Raw outputs live in `eval/results/`. **No self-built LLM judge is used for scoring**: the oracle is the database execution result or a gold set.

| Metric | Result | In one line |
| --- | --- | --- |
| **Routing generalisation** | **56/60 = 0.933** (rules only 0.767) | 60 questions by an independent author who never saw our code, sealed and scored once (holdout 5) |
| **Final-answer match** | **45/57** | Same sealed set: SQL 11/20, documents 18/20, graph 16/17 |
| **Vector hit@5** | **0.986** (70/71) | hash fallback 0.775, English-only 768 model 0.380 |
| **Grounding violations** | **0** (20/20 grounded) | every dataset entity named in an answer appears in the context |
| **Latency** | **685 ms** median (host GPU) | 10934 ms on the CPU container |
| **Fault injection** | **4/4** with no crash | DB stop, latency, partial failure. Partial context and error visibility also 4/4 |
| **Tests** | **3358 assertions** passing | 3206 offline + 152 requiring database and models |

> [!NOTE]
> On the external benchmark, all 500 BIRD Mini-Dev questions, official set equality is **240/500 = 0.480**. It is a different, harder cross-domain dataset and not comparable with the internal numbers; read it as this: **the internal number is not this system's general ability.**

<details>
<summary><b>Full results table with sample and conditions (22 rows)</b></summary>

<br/>

| Metric | Result | Sample and conditions |
| --- | --- | --- |
| Routing tool match | 30/30 | 30 published example questions, identical across 20 re-runs, **in-sample** |  <!--metric:route_insample-->
| **Routing generalisation (holdout 4, sealed)** | **54/60 = 0.900** (rules only 0.750) | coverage 0.917, true misses 5. 60 questions by an independent author who never saw the router or earlier misses; sealed after the second fix, scored once. McNemar p = 0.022 vs rules only |  <!--metric:holdout4_strict-->
| **Final-answer match (holdout 5, sealed)** | **45/57** (SQL 11/20, documents 18/20, graph 16/17); 44/57 under scoring rules v1 | Same single run, host GPU `qwen2.5-coder:7b`. Three graph items whose gold is an (employee, department) or (project, employee) pairing cannot be judged by rules and are left out of the denominator |  <!--metric:holdout5_answer-->
| **Routing generalisation (holdout 5, sealed)** | **56/60 = 0.933** (rules only 0.767) | coverage 0.950, true misses 3. Scored once with the 2026-10-20 build (PR #264). 60 questions by an independent author who never saw our code, results or earlier misses; the measurement plan was written in PR #265 before scoring |  <!--metric:holdout5_strict-->
| Routing (holdout 3, sealed, scored once) | **46/60 = 0.767** (rules only 0.550) | sealed before the first fix; used for error analysis afterwards, so now a development set |  <!--metric:holdout3_sealed_strict-->
| Routing (holdout 1, development) | **1.000 (30/30)**, rules only 0.900 | coverage 1.000. Used for diagnosis, so no longer held out |  <!--metric:holdout1_strict-->
| Routing (holdout 2, colloquial, development) | **29/30 = 0.967** (rules only 0.633) | coverage 0.967, true misses 1. Used for diagnosis, so no longer held out |  <!--metric:holdout2_strict-->
| NL2SQL execution match | **8/10** (1/10 without the schema card) | no retry, n=10; identical within a session, shifts by 1-2 questions across sessions |  <!--metric:nl2sql_norepair-->
| **External calibration (BIRD Mini-Dev, full 500)** | official set equality **240/500 = 0.480**, operational multiset 216/500 = 0.432 (re-measured 2026-09-30) | all 11 DBs, difficulty 148/250/102 (official mix); zero sampling error. **A different, harder cross-domain dataset, not comparable with the internal rows above.** 240 and 216 re-score the saved predictions without a time limit (0 gold failures); the first 30s-budget run could not score 2 gold queries and got 215/500 |
| NL2SQL with one repair pass | **8/10** (5/10 without the schema card) | failed SQL fed back with the database catalogue; **0 vs 8 repairs** (`qwen2.5-coder:7b`, canonical run 2026-10-01 on the CPU container; 2026-08-19 gave 7/10 vs 5/10 with 0 vs 7; `qwen2.5:7b` gave 7-8/10 vs 7/10 with 2 vs 6 repairs) |  <!--metric:nl2sql_repair-->
| Knowledge-graph recall | 1.000 (0.278 before four fixes) | 10 questions |  <!--metric:kg_recall-->
| Vector hit@5 | **0.986 (70/71)** | measured on 71 of the 74 questions (3 are scored on document type only), including 3 sponsor questions restored to the gold set; hash fallback 0.775, English-only 768 model 0.380 |  <!--metric:vector_hit5-->
| End-to-end evidence in context | **19/19 = 100%** | 19 scorable of 30, after restoring 3 sponsor vector questions to the gold set; canonical CPU-container run 2026-10-02 |  <!--metric:ask_evidence--> <!--metric:ask_evidence_pct-->
| Grounding violations | **0**, 20/20 answers grounded (100%) | every dataset entity named in an answer also appears in the curated context | measured |  <!--metric:ask_grounded_pct-->
| **Multi-step task completion** | **5/6 = 0.833**, 14/15 steps passed | six tasks chaining entity resolution -> relation walk -> aggregation | measured |  <!--metric:multistep-->
| Median latency | **10934 ms** | `docker compose` Ollama (CPU, no GPU passthrough), 30 questions end to end, canonical run 2026-10-02; earlier repeated runs varied 9.8-18.5 s. On a GPU-backed host Ollama the same code runs at **685 ms** (`qwen2.5-coder:7b`; the older `qwen2.5:7b` measured 864 ms on the same host; different model and session, so this is not an improvement or a regression claim) (raw: `eval/results/companyx-ask-host-gpu.json`) |  <!--metric:ask_median_ms--> <!--metric-ok-->
| Median latency (host GPU) | **685 ms** | same 30 questions against a GPU-backed host Ollama. Raw: `eval/results/companyx-ask-host-gpu.json` |  <!--metric:ask_median_ms_host-->
| Tests | **3358 assertions passing** | 3206 offline + 152 requiring database and models. Without the sponsor dataset (as in CI) the offline count is 3170, since 36 offline checks read the dataset files (11 ontology coverage, 1 edge-type anchor, 24 sealed-holdout scorer checks). CI recounts from runner output. Raw tally in `eval/results/test-counts.json` |  <!--metric:test_total-->
| Fault injection: no crash | **4/4** | DB stop, latency, partial failure. Raw: `eval/results/faults.json` |  <!--metric:faults_nocrash-->
| Fault injection: partial context | **4/4** | killing the vector branch still returns graph context |  <!--metric:faults_partial-->
| Fault injection: error visible | **4/4** | failed branches are recorded in `branch_errors` |  <!--metric:faults_errvis-->
| Dependency licences | 20 packages, all permissive, 0 copyleft | generated by `node scripts/sbom.mjs` |  <!--metric:dep_packages-->

</details>

## What we disproved about our own work

<details>
<summary><b>1. The schema-card conclusion was model-dependent (corrected 2026-08-19)</b></summary>

<br/>

With `qwen2.5:7b` the schema card bought cost, not accuracy, once a repair pass existed. After switching generation to `qwen2.5-coder:7b` and re-measuring, the gap **does not close**: without retry it is **7/10 versus 1/10** (both arms re-run five times, identical every time), and with one execution-feedback retry it is **7/10 versus 5/10**, while the repair count splits **0 versus 7** (the canonical re-run on 2026-10-01 gives 8/10 versus 1/10, 8/10 versus 5/10 and 0 versus 8). On this model the schema card buys accuracy as well as cost. The earlier statement was not wrong for that model; what was missing was **saying which model it held for**.

</details>

<details>
<summary><b>2. Truncating the embedding was not an officially supported mode, but we measured the cost</b></summary>

<br/>

The sponsor schema fixes `vector(768)`, so we stored the first 768 of bge-m3's 1024 dimensions, and the model card only documents 1024 dense dimensions without claiming Matryoshka training. We expanded the evaluation from 8 to 68 questions and compared head to head: **native 1024 and truncated 768 both score 67/68 and miss one different question each (McNemar p = 1.0)**. On this corpus the truncation costs nothing measurable, yet it is still not a guaranteed output mode, so we do not present it as a feature. An English-only 768 model scored 25/68 on the same Korean questions.

</details>

<details>
<summary><b>3. 30/30 routing is in-sample; generalisation is only measured on sealed held-out sets</b></summary>

<br/>

During the mentoring period (September 2026) we added a confidence gate and a semantic fallback. Before each fix, a different model that had never seen the router wrote 60 questions, which we committed (sealed) and scored exactly once after the fix: **On holdout 3, 0.767 after the first fix (rules only 0.550); on holdout 4, 0.900 after the second (rules only 0.750).** The six holdout-4 misses are listed in `docs/report.md` §0.15. A set used for error analysis stops being held out, so the current values on holdouts 1, 2 and 3 (1.000, 0.967, 0.933) are not generalisation numbers.

</details>

## Limits

- **The external benchmark scores far below the internal one.** Internal execution-match **88/100** over 100 questions; official set equality **240/500 = 0.480** over all 500 BIRD Mini-Dev questions. The datasets and domains differ so the two are not directly comparable, but read it as this: **the internal number is not this system's general ability.** We wrote the internal questions; somebody else wrote BIRD.
- **Vector evaluation uses 74 questions** covering all 40 documents, 30 of which never repeat the gold keywords; 71 are scored by hit@5 and the rest carry a document-type hint only, so they are scored on type accuracy.
- **The 7B model still makes real interpretation errors**, listed openly in the engineering report.
- **Automatic failover is out of scope.** Replica read fallback with a kill drill is what is verified.
- **CI runs only what needs no dataset, database or model.** Offline unit tests and **twenty-two checks** (the subset of the 32 in the checks table that needs no dataset, database or model: metrics, metric prose, test counts, evidence manifest, tool surface, external API, silent fallbacks, dataset redistribution, line endings, table integrity, demo script, doc links, contribution entry, audit contract, NOTICE attribution, dependabot config, repository activity, repository page, BIRD artifact consistency, SBOM drift, air patch, air tarball rebuild). Database and model suites run locally and their raw output is committed; we do not mark them as running in CI. The integration suites (152 assertions) cannot be reproduced by CI but they are not unverified: 152/152 measured on 2026-10-08, recorded in `eval/results/test-counts.json`.
- **No outside contributions yet.** The repository ships issue templates, a contributing guide, good-first-issues and Discussions, and its community profile health is 100%, but every PR so far is either ours or **Dependabot**; **zero were opened by an outside person**. Your first PR is welcome.

## Docs

| Document | Contents |
| --- | --- |
| [docs/report.md](docs/report.md) | Engineering report (Korean) with the evidence manifest |
| [docs/architecture.md](docs/architecture.md) | Architecture |
| [docs/model-cards/](docs/model-cards/) | Model cards |
| [docs/ai-model-spec.md](docs/ai-model-spec.md) | AI model spec |
| [docs/connect-your-db.md](docs/connect-your-db.md) | Attaching another PostgreSQL database without code changes (Korean) |
| [docs/sbom.md](docs/sbom.md) | Dependencies and licences |
| [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | Contributing, security policy, code of conduct |

## Licence

Apache License 2.0 for the code. Bundled models are open-weight and run locally: qwen2.5-coder:7b (Apache-2.0) and bge-m3 (MIT). Third-party components are listed in [NOTICE](NOTICE) and `docs/sbom.md`. The screenshots above were taken on the deterministic bench seed the repository generates (`npm run gen:bench`), not on the sponsor dataset.
