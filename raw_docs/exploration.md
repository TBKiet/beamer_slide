# Web Agent Exploration — Slide Outline

## 1. General (1 slide)

### Slide — Goal, pipeline, and roles

- **Overall Goal:** Automate large-scale web-agent training data collection by formulating web exploration as a systematic graph search problem.
- **End-to-End Pipeline:**
  1. **Explore:** Sketch the website graph.
  2. **Collect:** Sample local task trajectories via “reset-then-explore.”
  3. **Validate:** Let a VLM judge task success.
  4. **Stitch:** Compute graph paths to connect local actions with global navigation.
  5. **Format:** Reshape outputs into SFT (Supervised Fine-Tuning) datasets.
- **Key Design Decision:** Decouple global navigation from local task execution. By directly manipulating the environment to teleport the agent, weaker models are forced to solve short-horizon tasks, which prevents compounding errors and improves data quality.
- **Explorer:** Proposes DOM-derived tasks and navigation links.
- **Feasibility Checker:** Filters out hallucinated or impossible task proposals.
- **Solver:** Executes feasible tasks.
- **Reward Model ($R$):** Assigns a binary label (1/0) based on final-state verification.

---

## 2. Exploration

### **Phase 1: Environment reset (optional)**

**Idea:** Some websites require resetting state before exploring the next node (clear cart, logout, clear session).

**Input:**

- `full_reset_url` (if configured)
- Example: `http://localhost:5000/reset_env`

**Output:**

- Environment returned to a clean state
- Or skipped if no reset URL is provided

**Implementation:** POST to the reset URL with retry logic (up to 3 attempts).

### **Phase 2: Task proposals from explorers**

The system uses two agent types to propose tasks:

**2a. Page Explorer — tasks on the current page**

**Idea:** An LLM agent observes the current page (accessibility tree, screenshot) and proposes actionable tasks: extract information, modify content, verify data.

**Input:**

- Current node URL
- Page accessibility tree
- Visual screenshot (optional)
- Agent config (model, temperature, max_steps=20)

**Output:**

- A list of task proposals (e.g. “Get price of product X”, “Add to cart”, “Leave review”)
- If no tasks are proposed → retry up to 3 times

**Process:**

1. Agent inspects the page → reasons → proposes zero or more tasks
2. Agent performs exploratory actions (click, scroll, fill) to understand the page
3. After each action, callbacks check whether new URLs were discovered
4. After the episode ends, an evaluator judges success or failure
5. All proposed tasks are appended to `node.exploration_tasks`

**2b. Nav Explorer — discover new URLs**

**Idea:** An LLM agent explores other pages by following links and proposes navigation tasks (“Go to account page”, “Go to wishlist”).

**Input:**

- Current node URL
- Accessibility tree including link elements
- Agent config (model, temperature, max_steps=15)

**Output:**

- Navigation task proposals
- Newly discovered URLs (added to the graph)
- Path traces to reach those URLs

**Process:**

1. Agent inspects the page → sees links → proposes navigation tasks
2. Agent clicks links to discover new URLs
3. A callback records the path (trace) from the root node to each new URL
4. A callback returns to the root node automatically (no drift)
5. Repeat until new URLs are found or max_steps is reached
6. All navigation tasks are appended to `node.exploration_tasks`

### **Phase 3: Feasibility checking**

**Idea:** Not every proposed task is realistically solvable. This phase tests each task to see which ones can actually be completed.

**Input:**

- Task candidates from phase 2
- Feasibility-checker agent config (model, max_steps=10)
- Max feasible tasks per node (20 for page explorer, 10 for nav)

**Output:**

- Feasible tasks (`feasible_tasks`)
- Infeasible tasks discarded

**Process:**

1. Shuffle the task list (for diversity)
2. For each task:
    - Try solving up to 3 times
    - If any attempt succeeds → mark feasible and move on
    - If all 3 attempts fail → discard the task
3. **Early stopping:** Once enough feasible tasks are found (20 or 10) → stop immediately (skip remaining candidates to save compute)

**Key insight:** Early stopping plus shuffling yields high efficiency while preserving diversity.

### **Phase 4: Trajectory generation for feasible tasks**

**Idea:** For each feasible task, generate trajectories (step-by-step action sequences). Two trajectory types:

- **Prefixed:** Start from this node → teach the agent to solve from a specific page
- **Unprefixed:** Start from root → teach the agent to solve from any starting page

**Input:**

- Feasible tasks from phase 3
- Solver agent config (e.g. model=gpt-4o-mini, max_steps=10)
- `num_trajs_per_task` (typically 2 per type)

**Output:**

- Two prefixed trajectories per task (`needs_prefix=True`)
- Two unprefixed trajectories per task (`needs_prefix=False`)
- Total: ~4 trajectories × number of feasible tasks

**Process:**

1. For each feasible task:
    - **Two prefixed trajectories:** episodes starting from the node URL → solve → record
    - **Two unprefixed trajectories:** episodes starting from the root URL → solve → record
2. Each trajectory is scored by the evaluator (success = 1.0 or 0.0)
3. All trajectories (success and failure) are stored for training

### **Phase 5: Mark node as explored**

**Idea:** After the four phases above, the node is marked explored and the pipeline advances to the next node.

**Input:**

- Completed node data (tasks, trajectories, prefixes)

**Output:**

- Node data saved to disk
- Node moved from `unexplored_nodes` to `explored_nodes`
- Next node chosen from `unexplored_nodes` (FIFO)

**Stop condition:** If `len(explored_nodes) >= max_nodes` → stop exploration

### Exploration on-disk output

Each graph URL is materialized as a directory `node_K/` under the run graph folder (e.g. `runs/.../graph/node_0/`). Typical layout:

| Path | Role |
|------|------|
| `node_info.json` | Node summary: current URL, description (often empty), `children` (URLs discovered from this node), `visited`, optional `misc`. |
| `prefixes/prefix_i/` | One trace (ordered steps) from `start_url` to `end_url` (this node’s URL). Multiple prefixes can reach the same URL via different flows (Nav, Solver, …). |
| `exploration_tasks/task_j/` | Raw proposals from Page/Nav explorers; trajectories here are often negative during exploration. Same structural pattern as `tasks/` but stores exploration artifacts. |
| `tasks/task_j/` | Post-pipeline task: goal with tags normalized in `task_info.json`, plus `positive_trajs/` / `negative_trajs/` from Solver/Evaluator. |

---

### JSON schemas (keys written by `json.dump`)

Values below are illustrative; real `observation` blobs can be large nested text (string / dict / list) after text extraction. `null` is valid when a field is absent.

#### `graph/graph_info.json`

```json
{
  "root_url": "http://example.com/",
  "allowlist_patterns": ["http://example.com/.*"],
  "denylist_patterns": [".*/admin/.*"]
}
```

#### `node_*/node_info.json`

```json
{
  "url": "http://example.com/path/",
  "description": "",
  "children": [
    "http://example.com/path/a",
    "http://example.com/path/b"
  ],
  "visited": true,
  "misc": null
}
```

#### `prefixes/prefix_i/trace_info.json`

```json
{
  "start_url": "http://example.com/start/",
  "end_url": "http://example.com/end/",
  "misc": {
    "agent_info": {
      "name": "SolverAgent",
      "model_id": "gpt-4o-mini",
      "temperature": 0.7,
      "char_limit": 80000,
      "demo_mode": "off"
    },
    "goal": "Optional goal string associated with this trace",
    "task_misc": {}
  }
}
```

`misc` may be `null` or omit keys depending on the run.

#### `prefixes/prefix_i/step_j/step_info.json` (and trajectory steps)

Same shape for `tasks/.../positive_trajs/n/step_k/step_info.json`, `.../negative_trajs/.../step_k/step_info.json`, and `.../final_state/step_info.json`.

```json
{
  "action": "{\"thought\": \"...\", \"action\": \"click('123')\"}",
  "parsed_action": "click('123')",
  "thought": "Natural language reasoning for this step",
  "observation": {
    "goal": "Current task goal text if present",
    "dom": "<optional HTML or extract string>",
    "axtree_txt": "<optional accessibility tree text>",
    "pruned_html": "<optional>",
    "chat_messages": []
  },
  "misc": null
}
```

**Notes:** `observation` stores **text only** (no raw pixels in JSON). Prefix traces call `step.save(..., save_image=false)` — `step_j/` usually has **no** `screenshot.png`. Solver trajectories may still place `screenshot.png` beside `step_info.json` when the observation originally included a screenshot.

#### `tasks/task_j/task_info.json` and `exploration_tasks/task_j/task_info.json`

```json
{
  "goal": "Clean task goal without bracket tags",
  "misc": {
    "agent_info": {
      "name": "PageExplorerAgent",
      "model_id": "gpt-4o",
      "temperature": 0.7,
      "char_limit": -1,
      "demo_mode": "off"
    },
    "tags": ["INFO"]
  }
}
```

Bracket tags like `[TAG]` in the raw goal are stripped; tags may appear in `misc.tags`.

#### `tasks/.../positive_trajs/n/traj_info.json` or `.../negative_trajs/n/traj_info.json`

```json
{
  "goal": "Same goal string as task",
  "reward": 1.0,
  "success": true,
  "response": "Final assistant answer or N/A",
  "agent_info": {
    "name": "SolverAgent",
    "model_id": "deepseek-v4-pro",
    "temperature": 0.7,
    "char_limit": 80000,
    "demo_mode": "off"
  },
  "misc": {
    "evaluation_info": {
      "output": {
        "thoughts": "Evaluator reasoning",
        "status": "success"
      },
      "reward": 1.0,
      "model_usage": {
        "completion_tokens": 0,
        "prompt_tokens": 0,
        "total_tokens": 0
      }
    }
  }
}
```

`misc` may be `{}` or omit nested `evaluation_info` depending on pipeline stage.

## 3. Processing

End-to-end: **(A) Raw JSONL** — `generate_dataset.py` walks the exploration graph and writes one JSON object per step. **(B) Processed JSONL** — `process_dataset.py` cleans trajectories, filters by reward/skip flags, and builds SFT-style prompt/completion records.

### Slide — Pipeline overview

- Use the pipeline diagram (`images/image.png` in slides): exploration graph → raw JSONL → processed JSONL / SFT.

---

### Part A — Raw data generation (`generate_dataset.py`)

**Raw pipeline (`generate_dataset.py`) — steps**

**Input:** graph directory from a completed exploration run (node URLs, tasks, prefixes, trajectories).

**Output:** raw JSONL; each line aggregates `step_data`, `traj_data`, `node_data`, `graph_data` (see field descriptions in the schema block below).

**Record layout (summary):**

```json
{
  "step_data": { "type": "object", "description": "action, thought, obs, misc (is_prefix_step, ...), step_number" },
  "traj_data": { "type": "object", "description": "goal, reward, success, misc (needs_prefix, ...), traj_num, traj_length, is_traj_prefixed" },
  "node_data": { "type": "object", "description": "node_url" },
  "graph_data": { "type": "object", "description": "domain, root_url" }
}
```

#### Step 1 — Load graph

| Aspect | Detail |
|--------|--------|
| **Input** | Directory path (e.g. `runs/.../graph`); `MAX_NODES_PER_DIR = 20`. |
| **Processing** | Load all nodes under the folder (cap 20); load step data for each trajectory; load prefix traces **without** images to save RAM. |
| **Output** | `Graph g`: `g.root`, `g.nodes: dict[url, Node]`; each `Node` has `url`, `tasks`, `prefixes`. |

#### Step 2 — Build navigation graph

| Aspect | Detail |
|--------|--------|
| **Input** | `Graph g` from step 1. |
| **Processing** | Scan every `node.prefixes`; keep only edges tagged `[NAV]` or sourced from `NavExplorerAgent`; edge weight = prefix length (step count); if multiple A→B paths exist, **keep only shortest** by weight. |
| **Output** | `netG: nx.DiGraph` — nodes are URLs; edges `(start_url, end_url, weight=len(prefix), trace=Trace)`. |

#### Step 3 — Compute shortest prefixes

| Aspect | Detail |
|--------|--------|
| **Input** | `Graph g`, `netG` from step 2. |
| **Processing** | Shortest paths from **root** to all reachable nodes (multiple equal-length paths possible); concatenate step lists along each path segment; mark every prefix step `step.misc['is_prefix_step'] = True`. |
| **Output** | `prefixes: dict[url, list[list[steps]]]` — keys are node URLs; values are alternative shortest step sequences to that node. |

#### Step 4 — Iterate trajectories

| Aspect | Detail |
|--------|--------|
| **Input** | `Graph g` with tasks/trajs; `prefixes` from step 3. |
| **Processing** | Nested loop: every **Node → Task → Trajectory**, including `positive_trajs` (reward > 0) and `negative_trajs` (reward ≤ 0). |
| **Output** | Stream of `(node, task, traj)` tuples consumed by the next steps. |

#### Step 5 — Prefix prepending

| Aspect | Detail |
|--------|--------|
| **Input** | `node`, `task`, `traj`, `prefixes[node.url]`. |
| **Conditions (all true to prepend)** | (1) `needs_prefix` absent or `traj.misc["needs_prefix"] == True`; (2) `traj.reward > 0`; (3) a sampled prefix list exists for `node.url`. |
| **Processing** | If all hold: randomly pick one shortest prefix sequence, **prepend** to `traj.steps`, set `is_traj_prefixed = True`. Else: keep original steps, `is_traj_prefixed = False`. |
| **Output** | `traj_steps: list[TrajectoryStep]` (possibly with leading prefix steps flagged `is_prefix_step`). |

#### Step 6 — Process each step (write JSONL)

| Aspect | Detail |
|--------|--------|
| **Input** | `traj_steps` from step 5; `node`, `task`, `traj`; `domain`, `root_url`. |
| **Processing** | For each step `i`: drop `extra_element_properties` from observations; build `step_data` (action, parsed_action, thought, obs, misc incl. `is_prefix_step`, `step_number=i`); build `traj_data` (goal, reward, success, response, misc, `traj_num`, `traj_length`, `is_traj_prefixed`); `node_data.node_url`; `graph_data.{domain,root_url}`; **one JSON line per step**. |
| **Output** | Append-only raw JSONL file. |

Example line (illustrative):

```json
{
  "step_data": {
    "action": "click('229')",
    "parsed_action": "click('229')",
    "thought": "...",
    "obs": { "axtree_txt": "...", "last_action_error": null },
    "misc": { "is_prefix_step": false },
    "step_number": 0
  },
  "traj_data": {
    "goal": "Add item X to cart",
    "reward": 1.0,
    "success": true,
    "response": "Task completed",
    "misc": {},
    "traj_num": 42,
    "traj_length": 5,
    "is_traj_prefixed": true
  },
  "node_data": { "node_url": "http://192.168.1.31:7770/" },
  "graph_data": { "domain": "shopping", "root_url": "http://192.168.1.31:7770/" }
}
```

### Slide — Raw output (`generate_dataset.py`)

- **Artifact:** append-only `.jsonl` — **one JSON object per step** (not one line per full trajectory).
- **Top-level keys:** `step_data`, `traj_data`, `node_data`, `graph_data`.
- **Semantics:** each line joins the current step (action, thought, observation, `misc` such as `is_prefix_step`, `step_number`) with trajectory metadata (goal, reward, success, `traj_num`, `traj_length`, `is_traj_prefixed`), the node URL, and graph-level `domain` / `root_url`.

---

### Part B — Processed data (`process_dataset.py`)

**Processed pipeline (`process_dataset.py`) — steps**

**Input:** raw JSONL from part A.

**Output:** processed JSONL; each line includes global `step_idx`, `step_data` (prompt/completion messages), `traj_reward`, `next_step_idx`, `traj_length`, `step_number` (see schema summary below).

```json
{
  "step_idx": { "type": "integer" },
  "step_data": { "type": "object", "description": "SFT example: prompt + completion message arrays" },
  "traj_reward": { "type": "number" },
  "next_step_idx": { "type": "integer" },
  "traj_length": { "type": "integer" },
  "step_number": { "type": "integer" }
}
```

#### Step 1 — Load raw JSONL

| Aspect | Detail |
|--------|--------|
| **Input** | Path to raw file (e.g. `.../go_browse_shopping_raw.jsonl`). |
| **Processing** | Read line by line: parse `traj_data` and `step_data`; buffer steps until `traj_num` advances, then package one trajectory. |
| **Output** | `BrowserGymAgentTrajectoryData` instances with `steps` and trajectory-level metadata. |

#### Step 2 — Cleaning & filtering

| Aspect | Detail |
|--------|--------|
| **Input** | `steps` list; `INCLUDE_PREFIX = False` (typical). |
| **Processing** | `process_for_dataset()`: remove steps with `misc['is_prefix_step'] == True` when prefixes excluded; drop steps with `skip == True` (missing action/thought/axtree); if no steps remain mark trajectory `misc['skip']=True`; invalidate `report_infeasible` with positive reward; strip trailing `noop` actions. |
| **Output** | Cleaned trajectory; `traj.misc['skip']` signals discard downstream. |

#### Step 3 — Prefix stitching (optional)

| Aspect | Detail |
|--------|--------|
| **Input** | Cleaned trajectory; `PREFIX_PROB` config. |
| **Current status** | **Not implemented / inactive** in the reference pipeline (`PREFIX_PROB = 0`). |
| **Intended behavior** | Shortest path from root → current page; prepend navigation steps with probability `< PREFIX_PROB`. |

#### Step 4 — Reward / skip filtering

| Aspect | Detail |
|--------|--------|
| **Input** | Trajectory after cleaning (and optional prefix stage). |
| **Processing** | If `traj.misc.get('skip')` is true → **discard**; else keep for formatting. Typical skip reasons: empty trajectory, invalid infeasible report with reward 1, missing fields. |
| **Output** | List of trajectories eligible for SFT export. |

#### Step 5 — SFT formatting

| Aspect | Detail |
|--------|--------|
| **Input** | Valid trajectory; `SolverPromptBuilder`. |
| **Processing** | For each step: build **prompt** (system, goal, AXTree, action space, action history); build **completion** (thought + parsed action); wrap as chat JSON (`role` / `content` arrays). |
| **Output** | One JSONL line per step with `step_idx`, `step_data`, `traj_reward`, `next_step_idx`, `traj_length`, `step_number`. |

Example line (illustrative):

```json
{
  "step_idx": 1000,
  "step_data": {
    "prompt": [
      { "role": "system", "content": "# Instructions\nYou are a UI Assistant..." },
      { "role": "user", "content": "# Goal\n...\n# Current page Accessibility Tree\n..." }
    ],
    "completion": [
      { "role": "assistant", "content": "{\"thought\": \"...\", \"action\": \"click('12')\"}" }
    ]
  },
  "traj_reward": 1.0,
  "next_step_idx": 1001,
  "traj_length": 5,
  "step_number": 0
}
```

### Slide — Processed output (`process_dataset.py`)

- **Artifact:** processed `.jsonl` — one training row per step for SFT.
- **Indices:** global `step_idx`, `next_step_idx`, per-step `step_number`, and `traj_length` for sequence context.
- **Payload:** `step_data` contains chat-style `prompt` and `completion` message arrays (system / user / assistant roles); `traj_reward` carries the trajectory-level reward on every row of that trajectory.

---
## 4. Results (1 slide)

- **Dataset Statistics:** Successfully collected about 10K completed task-solving trajectories and preserved about 17K failed trajectories (useful for future reinforcement learning), totaling more than 40K valid interaction steps.
- **Data Coverage:** Achieved deep coverage across 100 URLs, including complex web architectures (e-commerce, forums, content management systems).
- **Quality Observations:** By decomposing problems and isolating navigation from task execution, data generated by smaller models shows strong internal logical consistency and rarely falls into the infinite failure loops seen in older agent systems.
- **Key Findings:** Graph-based **Prefix Stitching** is highly effective for bootstrapping weak models. It synthesizes long-horizon training data that such models could not generate from scratch on their own.
- **Known Limitations:** The feasibility-checking phase is heavily bottlenecked by expensive VLM costs. In addition, the reset-state strategy faces major technical hurdles on websites with complex authentication and session security.
