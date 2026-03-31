# WebAgent Project Tracking (Implemented Phases)

## Purpose of this document

This document is for teammates who need to quickly understand the current, runnable state of the project and keep track of how data moves through implemented phases.

It covers:

- Architecture overview (current state)
- Main purpose of each implemented phase
- How each implemented phase works (runtime flow)
- Input and output contracts per implemented phase
- Data schema for each phase output, with field explanations

## Scope (important)

The repository architecture describes Phase 0 to Phase 5, but only the following are implemented enough for practical execution in this workspace:

- Phase 1: Exploration and Task Generation
- Phase 2: Collection and Trajectory Recording

Phase 0 appears as an architectural layer in docs (browser abstraction rules), but the practical implementation used today is through browser-use integrations in Phase 1 and Phase 2.

Phase 3 to Phase 5 are roadmap/target architecture and are not documented here as implemented runtime flows.

---

## Architecture Overview (Implemented Flow)

### End-to-end flow

```text
Target URL
  -> Phase 1 Explorer (browser-use agent)
  -> Phase 1 SiteMap (JSON)
  -> Phase 1 Generator (LLM, no browser)
  -> Phase 1 Task JSONL (one task per line)
  -> Phase 2 Loader (read Phase 1 JSONL + sibling sitemap)
  -> Phase 2 Agent execution (browser-use)
  -> Pre-step DOM capture + candidate extraction
  -> Phase 2 Trajectory JSONL (one record per task)
```

### High-level goals by implemented phase

- Phase 1 goal: turn one website into a set of high-quality, deduplicated executable tasks.
- Phase 2 goal: execute each task and collect structured step-level action traces, including DOM snapshots and positive/negative element candidates.

---

## Phase 1: Exploration and Task Generation

### Main purpose

Phase 1 discovers what users can do on a target website, then generates actionable tasks for downstream collection.

It outputs:

- A tasks JSONL file for Phase 2
- A sitemap JSON file for traceability/debugging

### How Phase 1 works

### Runtime flow

1. Input URL is passed to the orchestrator.
2. Explorer runs once and returns a SiteMap:
   - Identifies site type and primary interactions.
   - Visits diverse pages.
   - Captures page-level cleaned HTML snapshots.
3. Generator creates tasks from that SiteMap.
4. Optional refinement pass rewrites tasks for better quality.
5. Duplicate task descriptions are removed.
6. Output files are written with shared timestamp stem:
   - {host}_{timestamp}.jsonl (tasks)
   - {host}_{timestamp}_sitemap.json (site map)

### Key operational behavior

- Existing tasks in output directory are loaded and used as dedup context.
- Task output schema is strict (extra fields forbidden).
- SiteMap schema is tolerant (extra fields ignored).

### Phase 1 input

### Logical input

```json
{
  "url": "http://...",
  "max_explore_steps": 120,
  "num_tasks": 20
}
```

### Input source

- CLI arguments (single pass or batch-until-target mode)

### Phase 1 outputs

### Output A: Task JSONL (Phase 2 input contract)

File pattern:

- data/raw/{host}_{timestamp}.jsonl

One JSON object per line, schema equivalent:

```json
{
  "id": "uuid7",
  "description": "string",
  "url_hint": "string",
  "task_type": "string",
  "estimated_steps": 1
}
```

Field explanation:

- id: unique task ID (uuid7), reused by Phase 2 as annotation_id when available.
- description: user-goal task statement.
- url_hint: starting URL hint for execution.
- task_type: free-form interaction label (derived from discovered site interactions).
- estimated_steps: estimated action count.

Example (real Phase 1 output):

```json
{
  "id": "069c9dc6-062a-7b17-8000-36c200ee29d2",
  "description": "I need to put together a complete oral care travel kit...",
  "url_hint": "http://192.168.1.31:7770/",
  "task_type": "navigational_purchase",
  "estimated_steps": 10
}
```

### Output B: SiteMap JSON (exploration artifact)

File pattern:

- data/raw/{host}_{timestamp}_sitemap.json

Schema (simplified):

```json
{
  "base_url": "string",
  "site_type": "string",
  "primary_interactions": ["string"],
  "explored_pages": [
    {
      "url": "string",
      "title": "string|null",
      "page_type": "string",
      "notable_content": "string",
      "interactive_elements": [
        {
          "element_type": "string",
          "text": "string|null",
          "action_hint": "string"
        }
      ],
      "cleaned_html": "string"
    }
  ],
  "site_summary": "string"
}
```

Field explanation:

- base_url: normalized explored website root.
- site_type: coarse website category.
- primary_interactions: discovered action verbs users can do on the site.
- explored_pages: page-level findings used by the task generator.
- cleaned_html: serialized DOM snapshot for page context.
- site_summary: natural-language summary of site behavior/content.

---

## Phase 2: Collection and Trajectory Recording

### Main purpose

Phase 2 executes tasks from Phase 1 and records detailed trajectory data for each task, including per-step operation metadata and DOM/candidate context.

### How Phase 2 works

### Runtime flow

1. Resolve tasks:
   - If --task is provided, run single direct task.
   - Else load Phase 1 JSONL (or auto-discover latest in src/phase1/data/raw).
2. Load sibling sitemap and map site_type into dataset labels:
   - website, domain, subdomain
3. Build executable instruction per task:
   - Go to {url_hint} and {description}
4. Run browser-use agent with max step budget.
5. On each new step callback:
   - Serialize DOM into raw_html and cleaned_html.
   - Extract selector_map candidates.
   - Mark positive candidate by action index.
   - Sample up to 40 negatives.
6. Build final trajectory record:
   - action_reprs list for compact step text
   - actions list with detailed payload per step
7. Append one JSON object per task to output JSONL.

### Retry behavior

- Up to 3 attempts per task for transient browser-use handler errors.
- Browser is reopened each retry.

### Phase 2 input

### Primary input

Phase 1 task JSONL line schema:

```json
{
  "id": "uuid7",
  "description": "string",
  "url_hint": "string",
  "task_type": "string",
  "estimated_steps": 1
}
```

### Auxiliary input

Sibling sitemap JSON (for site_type -> website/domain/subdomain mapping):

```json
{
  "site_type": "e-commerce"
}
```

### Runtime parameters

```json
{
  "phase1_raw": "path-or-empty",
  "output": "src/phase2/data/trajectories/browser_use_steps.jsonl",
  "max_steps": 30
}
```

### Phase 2 output

### Raw trajectory from browser-use (before Phase 2 formatting)

After `await agent.run(...)`, browser-use returns an **`AgentHistoryList`**: a list of per-step **`AgentHistory`** items. That object is the **authoritative raw trajectory** for execution (not Phase 1 output; Phase 1 only emits `Task` JSONL + `SiteMap`).

Serialization shape (as produced by `AgentHistoryList.model_dump()` / `AgentHistory.model_dump()` in vendored `src/phase1/browser-use/browser_use/agent/views.py` and `BrowserStateHistory.to_dict()` in `browser/views.py`):

```json
{
  "history": [
    {
      "model_output": {
        "evaluation_previous_goal": "string|null",
        "memory": "string|null",
        "next_goal": "string|null",
        "action": [
          { "click|input|navigate|select_dropdown|...": { "...": "..." } }
        ],
        "thinking": "string|null",
        "current_plan_item": 0,
        "plan_update": ["string"]
      },
      "result": [
        {
          "is_done": false,
          "success": null,
          "error": "string|null",
          "extracted_content": "string|null",
          "long_term_memory": "string|null",
          "...": "other ActionResult fields as present"
        }
      ],
      "state": {
        "url": "string",
        "title": "string",
        "tabs": [{ "url": "string", "title": "string", "tab_id": "string", "...": "..." }],
        "screenshot_path": "string|null",
        "interacted_element": [{ "...": "DOMInteractedElement|null" }, null]
      },
      "metadata": {
        "step_start_time": 0.0,
        "step_end_time": 0.0,
        "step_number": 1,
        "step_interval": 0.0
      },
      "state_message": "string|null"
    }
  ]
}
```

Notes:

- **`model_output`** may be `null` on some history rows (parse/execution edge cases).
- **`final_result()`** (string) is the last step’s `ActionResult.extracted_content`; for exploration it is often the raw `SiteMap` JSON text the model passed to `done()`, not this structure.
- **Live** pre-action callbacks receive **`BrowserStateSummary`** (includes `dom_state: SerializedDOMState`); that full DOM snapshot is **not** stored inside `history.state`—history rows use **`BrowserStateSummary`** fields as summarized in `state` above.
- Phase 2 additionally buffers **`captured_pre_actions`** (HTML + candidates per `register_new_step_callback`); that buffer is **project-specific assembly**, not part of browser-use’s `AgentHistoryList` type.

### Phase 2 assembled raw trajectory (before JSONL formatting)

The collector may hold a **single in-memory object per task** that stitches together:

- **Identity / task text:** `annotation_id` (Phase 1 task `id` when present), `task` (instruction string used for the run).
- **`history`:** the browser-use **`AgentHistoryList`** payload (same conceptual shape as the JSON block above: list of `AgentHistory` steps with `model_output`, `result`, `state`, `metadata`).
- **`captured_pre_actions`:** one entry per `register_new_step_callback` firing—DOM snapshots and candidate lists **before** each step is applied, used to build the final `actions[]` records.
- **Label overrides:** optional `website_override`, `domain_override`, `subdomain_override` from Phase 1 sitemap mapping before the formatted `website` / `domain` / `subdomain` fields are written.

Conceptual JSON shape (raw, **pre-**`action_reprs` / **pre-**normalized `actions`):

```json
{
  "annotation_id": "uuid7-or-phase1-id",
  "task": "string",
  "history": [
    {
      "model_output": {
        "evaluation_previous_goal": "string|null",
        "memory": "string|null",
        "next_goal": "string|null",
        "action": [
          { "click|input|navigate|select_dropdown|...": { "...": "..." } }
        ],
        "thinking": "string|null",
        "current_plan_item": 0,
        "plan_update": ["string"]
      },
      "result": [
        {
          "is_done": false,
          "success": null,
          "error": "string|null",
          "extracted_content": "string|null",
          "long_term_memory": "string|null"
        }
      ],
      "state": {
        "url": "string",
        "title": "string",
        "tabs": [{"url": "string", "title": "string", "tab_id": "string"}],
        "screenshot_path": "string|null",
        "interacted_element": [{}]
      },
      "metadata": {
        "step_start_time": 0.0,
        "step_end_time": 0.0,
        "step_number": 1,
        "step_interval": 0.0
      },
      "state_message": "string|null"
    }
  ],
  "captured_pre_actions": [
    {
      "step_number": 1,
      "raw_html": "string",
      "cleaned_html": "string",
      "actions": ["agent action dicts for this step"],
      "pos_candidates": [
        {
          "tag": "string",
          "attributes": "json-string",
          "backend_node_id": "string",
          "is_original_target": true,
          "is_top_level_target": true
        }
      ],
      "neg_candidates": [
        {
          "tag": "string",
          "attributes": "json-string",
          "backend_node_id": "string"
        }
      ]
    }
  ],
  "website_override": "string",
  "domain_override": "string",
  "subdomain_override": "string"
}
```

Field intent (assembled raw):

- **history:** identical role to browser-use `AgentHistoryList`; source of raw model actions and step results.
- **captured_pre_actions:** callback buffer aligned to steps; supplies `raw_html` / `cleaned_html` and `pos_candidates` / `neg_candidates` for each pre-step capture (max 40 negatives per step where applicable).
- **\*\*_override:** optional; if set, they inform the final dataset labels `website`, `domain`, `subdomain` on the formatted JSONL record.

### Output JSONL

File example:

- src/phase2/data/trajectories/browser_use_steps.jsonl

One record per executed task:

```json
{
  "annotation_id": "uuid7-or-phase1-id",
  "website": "string",
  "domain": "string",
  "subdomain": "string",
  "confirmed_task": "string",
  "action_reprs": ["string"],
  "actions": [
    {
      "action_uid": "uuid7",
      "raw_html": "string",
      "cleaned_html": "string",
      "operation": {
        "original_op": "string",
        "value": "string",
        "op": "CLICK|TYPE|SELECT"
      },
      "pos_candidates": [
        {
          "tag": "string",
          "attributes": "json-string",
          "backend_node_id": "string",
          "is_original_target": true,
          "is_top_level_target": true
        }
      ],
      "neg_candidates": [
        {
          "tag": "string",
          "attributes": "json-string",
          "backend_node_id": "string"
        }
      ]
    }
  ]
}
```

Field explanation:

- annotation_id: trajectory ID; uses Phase 1 task id when present.
- website/domain/subdomain: dataset grouping labels inferred from sitemap site_type and/or URL.
- confirmed_task: final task instruction actually executed.
- action_reprs: human-readable compact step representations.
- actions: detailed step payloads used for downstream processing.

Per-action field explanation:

- action_uid: unique ID per action step.
- raw_html: rich HTML serialization with attributes such as backend_node_id and bounding box.
- cleaned_html: reduced semantic HTML serialization.
- operation.original_op: raw operator from agent action.
- operation.op: normalized operator used by dataset (CLICK/TYPE/SELECT).
- operation.value: typed/selected text when relevant.
- pos_candidates: likely target elements for the action.
- neg_candidates: sampled non-target candidates (max 40).

Real record prefix (from current dataset):

```json
{
  "annotation_id": "069c9dc6-062a-7b17-8000-36c200ee29d2",
  "website": "E-commerce",
  "domain": "Commerce",
  "subdomain": "Online shopping",
  "confirmed_task": "Go to http://192.168.1.31:7770/ and I need to put together...",
  "action_reprs": ["[page] http://192.168.1.31:7770/ -> CLICK", "..."],
  "actions": [
    {
      "action_uid": "069ca098-dc65-7987-8000-79b18334201b",
      "raw_html": "<!DOCTYPE html PUBLIC ...>",
      "cleaned_html": "...",
      "operation": {"original_op": "CLICK", "value": "", "op": "CLICK"},
      "pos_candidates": [],
      "neg_candidates": []
    }
  ]
}
```

---

## Cross-Phase Input/Output Mapping

| From | Artifact | Consumed by | Notes |
|---|---|---|---|
| Phase 1 | data/raw/{host}_{timestamp}.jsonl | Phase 2 | Main executable task source |
| Phase 1 | data/raw/{host}_{timestamp}_sitemap.json | Phase 2 | site_type -> website/domain/subdomain mapping |
| Phase 2 | data/trajectories/*.jsonl | Next phases (planned) | Training/evaluation pipeline input in target architecture |

---

## What is implemented vs planned

Implemented now:

- Phase 1 orchestrator/explorer/generator flow
- Phase 1 task + sitemap writing
- Phase 2 task loading from Phase 1
- Phase 2 browser-use execution + pre-step DOM capture
- Phase 2 trajectory JSONL writing

Planned/target architecture (not fully implemented here):

- Full modular validation stack and dual-agent architecture from phase docs
- Full Phase 3, Phase 4, Phase 5 production flows

---

## Practical run commands (implemented phases)

From project root:

```bash
# Phase 1
cd src/phase1
uv run python main.py --url http://example.com --target 100 --batch-size 20 --steps 60

# Phase 2
cd src/phase2
uv run python main.py --phase1-raw src/phase1/data/raw/<file>.jsonl --output src/phase2/data/trajectories/out.jsonl
```

---

## Ownership checklist for new team members

When tracking project progress, validate these first:

1. Is Phase 1 producing both task JSONL and sitemap JSON with matching stem?
2. Do task rows validate the strict Task schema?
3. Is Phase 2 resolving tasks from the intended Phase 1 file?
4. Are action records populated with operation and candidate context?
5. Is output JSONL append-only and one record per task?

This checklist catches most execution and integration issues between implemented phases.
