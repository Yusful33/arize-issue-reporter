---
name: arize-synthetic-demo
description: INVOKE THIS SKILL when a Solutions Architect, SE, or teammate wants to create a custom Arize demo by generating synthetic OpenInference traces for a specific company, industry, use case, or framework. Produces a ready-to-run generator.py + generator.ipynb that emits realistic branded spans into an Arize project, with optional full-auto send when credentials are provided.
---

# arize-synthetic-demo

Generate a branded, domain-specific synthetic trace demo for an Arize prospect or workshop. Based on the patterns in `camyoung93/arize-workshops/synthetic-data` (FinData, StreamFlix, TelcoCo, retail bank, AE triage, etc.) — distilled into a repeatable recipe.

## When to invoke

Any time the user says something like:
- "Create a custom demo for <company>"
- "I need synthetic traces for a <industry> <use case>"
- "Make me a demo for a <framework> agent"
- "Spin up a fake <company> workshop"
- "Generate synthetic spans for ..."

Also invoke proactively if the user mentions needing data for an Arize project, trace tree, or prospect walkthrough.

## Inputs you must gather (ask via AskQuestion if missing)

**Required (always confirm via AskQuestion if missing)**
1. `company_name` — e.g. "Acme Bank"
2. `industry_or_use_case` — free-text, e.g. "retail banking fraud triage agent" or "insurance claims adjudication"
3. `framework` — one of: `openai` | `anthropic` | `bedrock` | `vertex` | `adk` | `langchain` | `langgraph` | `crewai` | `generic` (see note below for AutoGen / other agent frameworks)
4. `agent_architecture` — one of: `single_agent` | `multi_agent_coordinator` | `retrieval_pipeline` | `rag_rerank` | `guarded_rag`
5. `num_traces` — default 500; typical demo range 100–2000
6. `output_dir` — where the generated demo lives. Always confirm explicitly so the user knows where files land. Suggested default: `~/arize-repos/<company_slug>_<use_case_slug>/`

**Framework note:** For **Microsoft AutoGen AgentChat**, **Mastra**, or similar where the catalog enum does not list the stack, choose **`generic`** for snippet wiring if templates are provider-agnostic, or **`openai`** when synthetic spans must carry OpenAI-shaped `llm.*` attributes and the demo uses an OpenAI-compatible backend.

**Optional (use sensible defaults if omitted)**
- `tools` — list of 3–8 tool names + 1-line descriptions
- `prompt_template_names` — otherwise auto-derived from architecture
- `scenarios` — subset of `happy_path`, `tool_failure`, `guardrail_denial`, `ambiguity`, `execution_failure`, `retry`, `poisoned_tokens`, `no_llm_needed` (default depends on architecture)
- `with_evals` — default `True`
- `session_size_range` — default `(3, 6)`
- `prompt_versions` — default `{"v1.0": 0.7, "v2.0": 0.3}` (enables A/B comparison in Arize UI)
- `with_dataset_and_experiments` — default `True`. Adds an Arize dataset (3-column eval set built from `QUERY_BANK`) plus a 4-experiment grid (2 models × 2 prompts) on top of traces. Set to `False` if the SA only needs traces.
- `experiment_grid_models` — default derived from `framework` (see `references/datasets-experiments.md`). Override to force a specific 2-model grid (e.g., `["gpt-4o", "gpt-4o-mini"]`).

**Auto-send credentials (optional but trigger full-auto run if present)**
- `ARIZE_SPACE_ID`, `ARIZE_API_KEY`, `ARIZE_PROJECT_NAME`

## Workflow

### Step 1 — Read your references
References are organized for a 1:1 lookup against the chosen `framework` and `agent_architecture`. Read in this order:

**Always read (apply to every demo):**
1. `references/approach.md` — how the upstream repo works (mental model)
2. `references/openinference.md` — span kinds + required attrs
3. `references/scenarios.md` — scenario recipes (which spans flip to error, etc.)
4. `references/evaluations.md` — how to emit span/trace/session eval dataframes
5. `references/datasets-experiments.md` — dataset row schema, model-family grid, quality matrix, ax CLI sequence (skip only if `with_dataset_and_experiments=False`)

**Read the matching section only:**
6. `references/frameworks.md` → jump to the section matching your `framework` value (e.g. "Bedrock", "OpenAI"). Each section is a self-contained block with `llm.model_name`, `llm.provider`, `llm.system`, span name, and any region attrs.
7. `references/architectures.md` → jump to the section matching your `agent_architecture` value (e.g. "multi_agent_coordinator"). Section names match the input enum values exactly.

If the user picked `langgraph`, read the `langchain` section in `frameworks.md` (LangGraph piggybacks on LangChain's identifiers).

### Step 2 — Gather inputs
If any required input is missing, call AskQuestion with a compact form. Do not invent a company name or industry — always confirm.

### Step 3 — Generate a domain content bank
Before scaffolding, compose the content the demo will use. Do this in your head / inline before writing files:
- **10–20 user queries** representative of the use case, with expected agent responses
- **4–8 tools** with realistic JSON-schema parameters AND sample input/output payloads
- **1–3 prompt templates** with `system_message`, user `template` with `{placeholders}`, and `v1.0`/`v2.0` variants
- **Domain jargon** — table names, KPIs, product names, personas — so traces feel real
- **Failure vocabulary** — error types, timeout messages, access-denied phrasing the industry would use
- **Multi-agent ground truth (routing / supervisor demos)** — Establish how “correct” routing is defined:
  - **Synthetic generator (`QUERY_BANK`):** Add explicit columns such as `expected_specialist`, `expected_agent`, or `scenario` **per row**. Values are **human-curated** labels aligned with evaluator rails — they are **not** inferred at emission time unless you intentionally duplicate the same logic from a router module for parity testing.
  - **Live instrumented runs:** Implement one reusable **`expected_*_for_query(user_text)`** (keyword rules, classifier, etc.) so ground-truth routing is reproducible and comparable to trace metadata / evaluators.

This step is critical. Generic queries like "tell me about my account" produce forgettable demos. Use the specific vertical's language.

### Step 4 — Scaffold the demo
Create the output directory. Write these files:

```
<output_dir>/
├── generator.py            # THE MAIN DELIVERABLE (copy from templates/generator_skeleton.py and fill in)
├── generator.ipynb         # Jupyter version (call scripts/make_notebook.py to build from generator.py)
├── requirements.txt        # Copy templates/requirements.txt
├── .env.example            # Copy templates/env.example
├── .gitignore              # ALWAYS copy templates/gitignore — protects .env + venv + caches
├── README.md               # Auto-generate (see README template below)
└── (.env)                  # Only if credentials provided; never commit (covered by .gitignore)
```

Always include the `.gitignore`, even if the user doesn't intend to commit the demo — it's a safety net for `.env` and venv directories.

Use the template at `templates/generator_skeleton.py` as the structural base. Replace every `# <<<FILL: ...>>>` marker with the generated content. Pull architecture-specific span emitters from `templates/snippets/`:

- `single_agent.py.snippet` for `single_agent`
- `multi_agent.py.snippet` for `multi_agent_coordinator`
- `rag.py.snippet` for `retrieval_pipeline`
- `rag_rerank.py.snippet` for `rag_rerank`
- `guarded_rag.py.snippet` for `guarded_rag`

These snippets are ready-to-paste Python — you may adapt variable names but keep the OpenInference attributes exactly as shown.

### Step 4.5 — Add the dataset + experiment grid + prompt hub (default ON)

If `with_dataset_and_experiments` is `True` (the default), paste `templates/snippets/dataset_experiments.py.snippet` into `generator.py` at the marker labeled `# ─── Dataset + experiment grid ───`. Then fill in five things at the top of the pasted block:

- `MODEL_FAMILY_GRID["strong"]` and `["weak"]` — pick the two models per the framework table in `references/datasets-experiments.md` (e.g., for `bedrock` use `anthropic.claude-3-5-sonnet-...` + `anthropic.claude-3-haiku-...`; for `openai` use `gpt-4o` + `gpt-4o-mini`)
- `MODEL_LABELS` — short display labels used in experiment names (e.g., `claude-sonnet`, `claude-haiku`)
- `EXPERIMENT_PROMPT_TEMPLATE_NAME` — the key in `PROMPT_TEMPLATES` for the *primary output* template (synthesizer / answer generation), not the routing/supervisor template. **This same template is what gets uploaded to the Prompt Hub.**
- `PROMPT_PROVIDER` — Arize Prompt Hub provider value (`awsBedrock` / `openAI` / `azureOpenAI` / `vertexAI` / `custom`). Pick to match `LLM_PROVIDER`; see the provider table in `references/datasets-experiments.md`.
- `PROMPT_VARIABLE_RESOLVERS` — **critical**. The dataset is fully flat: one column per variable in the primary prompt. For each non-`user_input` variable in the prompt template, register a `var_name -> callable(row)` entry that builds its value from `QUERY_BANK` row data. Variables that are literal row keys (`ticker`, `sector`) can be left to the default resolver. Variables produced by upstream agents (`research_data`, `analyst_data`) MUST have resolvers that synthesize from `row["tool_calls"]` — otherwise the dataset column will be blank and Prompt Playground will show an empty input. See the JPMC example in `references/datasets-experiments.md` → "Variable resolvers".

Also set at the bottom of `generator.py`:
- `DEFAULT_DATASET_NAME = "<company_slug>_eval_set"`
- `DEFAULT_PROMPT_NAME = "<company_slug>_<template_name>"` (e.g. `jpmc_research_synthesis`)
- `DEFAULT_PROMPT_MODEL = "<strong-model-slug>"` (same as `MODEL_FAMILY_GRID["strong"]`)

The snippet wires up five things automatically:
- `--build-dataset [--upload]` — writes `dataset.csv` from `QUERY_BANK + AMBIGUOUS_QUERIES + NO_LLM_QUERIES`, optionally uploads via `ax`
- `--build-experiments [--upload --dataset-id ID]` — builds 4 runs files (one per `(model, prompt_version)` cell), optionally creates 4 experiments via `ax`
- `--build-prompts [--upload]` — writes `prompts/*.json` and optionally uploads the primary synthesis prompt to the Arize Prompt Hub (v1.0 + v2.0 as two versions of the same prompt). Uses `{user_input}` as the user-message variable so the dataset `user_input` column auto-binds in the Prompt Playground.
- `--full` — traces + evals + dataset + experiments + prompt hub (zero-touch when credentials are present)
- A quality matrix that drives believable per-cell synthetic outputs (paraphrase, shorten, drop-detail, occasional hallucinations) and matching evaluations emitted as flat `eval.<name>.<field>` columns for native UI rendering

If the user opted out (`with_dataset_and_experiments=False`) skip this step and remove the marker comment from `generator.py`.

### Step 5 — Build the notebook
Run the local helper (path depends on install — use whichever exists):

```bash
# Typical Claude plugin / skills checkout
python ~/.claude/skills/arize-synthetic-demo/scripts/make_notebook.py \
    --py <output_dir>/generator.py \
    --out <output_dir>/generator.ipynb \
    --project-name "<project_name>"
```

```bash
# Some workspaces vendor the full skill folder (same script interface when scripts/ exists)
python .agents/skills/arize-synthetic-demo/scripts/make_notebook.py \
    --py <output_dir>/generator.py \
    --out <output_dir>/generator.ipynb \
    --project-name "<project_name>"
```

If `scripts/make_notebook.py` is missing (Skills repo snapshot has only `SKILL.md`), skip notebook generation or copy the script from the upstream synthetic-data workshop bundle.

This produces a notebook that imports from `generator.py`, runs `--test` first, then a full batch, matching the `banking/`, `telecom/`, `streaming/` style in the upstream repo.

### Step 6 — Auto-run (full-auto mode)
**Python environment requirement:** the auto-run flow needs Python 3.10+ available on PATH. Internally this is almost always fine, but verify with `python3 --version` before creating the venv. If only `python` (legacy 2.7) is available, prefer `python3 -m venv`. If no suitable Python is present, stop and ask the user how they'd like to proceed.

If the user supplied `ARIZE_SPACE_ID` + `ARIZE_API_KEY` + a project name AND `num_traces` is set, run end-to-end without further prompting:

```bash
cd <output_dir>
python3 -m venv .venv && source .venv/bin/activate
pip install -q -r requirements.txt
# Write .env from provided credentials

# If with_dataset_and_experiments=True (default), one command does everything —
# traces + evals + dataset upload + 4 experiments uploaded + prompt hub entry:
python generator.py --full --count <num_traces>

# Otherwise just the trace flow:
python generator.py --count <num_traces> [--with-evals]
```

Use `~/.claude/skills/arize-synthetic-demo/scripts/run_demo.py` as a reference if the user wants a one-shot runner. Otherwise the generated `generator.py` has a full argparse CLI.

If credentials are NOT provided, skip auto-run and print the exact commands the SA should run. Do not try to guess credentials or read them from unrelated files.

**`ax` CLI requirement** — `--full`, `--build-dataset --upload`, and `--build-experiments --upload` need the `ax` CLI installed. The generated `requirements.txt` includes `arize-ax-cli` so a fresh `pip install -r requirements.txt` covers it. If for some reason `ax` is missing the snippet falls back to writing local CSV/JSON files and printing the exact commands.

### Step 7 — Report back
Tell the user:
- Where the files were written
- The generated project name
- The Arize UI things to look at across **five** surfaces:
  - **Project** — filter by `llm.prompt_template.version`, look at the trace tree, drill into session view, check guardrail denials, etc. (mirror the "What to explore in Arize" sections from the upstream README)
  - **Datasets** — open `<dataset_name>` and browse the 3-column eval set
  - **Experiments** — on that dataset, sort the 4-experiment grid by `eval.correctness.score` (the "sonnet wins, haiku-mini struggles on v2" story)
  - **Experiment compare** — pick two experiments and walk through per-example output diffs and reviewer-style explanations
  - **Prompt Hub + Playground** — open `<prompt_name>`, toggle between v1.0 and v2.0, attach `<dataset_name>`; the `user_input` column auto-binds to the `{user_input}` variable and the SA can iterate on prompt changes with real eval data
- How to regenerate with different counts, scenarios, or models (`--build-experiments --upload --dataset-id <existing_id>` re-uses the same dataset; `--build-prompts --upload` re-registers prompts)
- Point them at **Arize trace UX conventions** (below) so the **Traces** table Output column and LLM drill-down stay reviewer-friendly.

## Arize trace UX conventions (required)

Follow these when emitting synthetic spans or reviewing generated demos — they mirror real AX product expectations (multi-agent demos included):

1. **Root / session CHAIN `output.value`** — Set this to the **final substantive outcome**: user-visible answer text, runbook conclusion, or closing assistant narrative that resolves the session. **Do not** use routing/session meta strings here (e.g. “Resolved with specialist alignment”, “Recovered after mis-route”). Encode routing quality, mismatch labels, and scores as **`eval.<name>.<field>`** on the relevant spans (and/or ERROR status where appropriate), or attach **evaluators** / offline eval jobs — not as the sole CHAIN output.

2. **LLM spans — `input.value` / `output.value`** — For **every** LLM span, set plain-text **`input.value`** and **`output.value`**. Set **`input.mime_type`** and **`output.mime_type`** to `text/plain` (OpenInference: `OpenInferenceMimeTypeValues.TEXT`). Keep **`llm.input_messages`** / **`llm.output_messages`** consistent with the same strings so structured and flat columns agree in the UI.

3. **Multi-turn LLM inputs** — When the model sees prior assistant content, format **`input.value`** as readable prose (e.g. `User:` / `Prior assistant:` sections) matching the structured message array — avoid dumping opaque JSON as the only “Input” display.

## Guardrails and conventions

- Follow **Arize trace UX conventions** above for CHAIN outputs and LLM span IO — reviewers read the trace list before drilling into eval attributes.
- **Always** use `arize>=7,<8` + `arize-otel` (v7 is required for `arize.pandas.logger` eval logging; v8 is a parallel track).
- **Always** include `session.id`, `latency_ms`, and `llm.prompt_template.{template,version,variables}` on LLM spans so the Arize UI filters "just work".
- **Always** include at least one failure scenario (span with `Status(StatusCode.ERROR)` + exception event) so red spans appear in the trace tree — demos always look more convincing with some failures.
- **Always** implement `--test` mode (single trace, flush, print span IDs) so the SA can validate in ~10 seconds after scaffolding.
- **Never** commit `.env`. Generate `.env.example` only. If given credentials, write `.env` locally but add it to `.gitignore` inside the output dir.
- **Never** guess credentials. If `ARIZE_SPACE_ID` or `ARIZE_API_KEY` are not provided, skip auto-run.
- **Never** fabricate real customer data or real PII. Always use obviously-synthetic names (Acme, StreamFlix, FinData-style placeholders).
- Default to `project_name = f"{company_slug}_{use_case_slug}_synthetic"` so Arize projects are named consistently.
- If the user asked for a framework you support (openai/anthropic/bedrock/vertex/adk/langchain/langgraph/crewai), use the exact `llm.model_name`, `llm.provider`, and `llm.system` values from `references/frameworks.md`. For `generic`, omit provider-specific attrs.

## README.md template (for the generated demo)

```markdown
# <Company> <Use Case> — Synthetic Arize Demo

Generates OpenInference traces for <Company>'s <use case> and sends them to Arize AX.

## Quick start

\`\`\`bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env  # fill in ARIZE_SPACE_ID, ARIZE_API_KEY
export $(grep -v '^#' .env | xargs)

# Validate with a single trace
python generator.py --test

# Generate the full demo batch (default 500)
python generator.py --count 500 --with-evals

# OR — one shot: traces + evals + dataset + 4 experiments + prompt hub entry
python generator.py --full --count 500
\`\`\`

## What you'll see in Arize

**Project (`<project_name>`)** — traces + evals
- Span tree: `<root_span_name> -> <agent/retriever/...> -> LLM/TOOL`
- Filter by `llm.prompt_template.version` to compare v1.0 vs v2.0
- Filter by `session.id` to see multi-turn conversations
- Red spans: `<list the failure scenarios included>`
- **Trace list Output:** Root span shows the **final domain answer** (substantive text). Routing/scenario diagnostics appear under **`eval.*`** — see skill “Arize trace UX conventions”.

**Datasets (`<dataset_name>`)** — the 3-column eval set built from the same query bank
- `user_input` / `prompt_variables` / `expected_output`
- ~10–20 rows covering the same scenarios the traces emit

**Experiments** — 4 synthetic experiments running the dataset against the (model × prompt) grid
- `<strong-model>_v1.0`, `<strong-model>_v2.0`, `<weak-model>_v1.0`, `<weak-model>_v2.0`
- Sort by `eval.correctness.score` to see the winning cell
- Open *Experiment Compare* for any two cells and walk through per-example output diffs

**Prompts (`<prompt_name>`)** — same synthesis prompt that drives the LLM spans, now editable
- v1.0 and v2.0 as two versions under one prompt
- In **Prompt Playground**: click *Attach Dataset* → pick `<dataset_name>` → the `user_input` column auto-binds to the `{user_input}` variable → one-click run against real eval data

## Dataset, experiment, and prompt commands

\`\`\`bash
# Build dataset.csv locally + upload to Arize
python generator.py --build-dataset --upload

# Build all 4 experiment runs files + upload (needs the dataset_id from above)
python generator.py --build-experiments --upload --dataset-id <DATASET_ID>

# Write prompts/*.json + upload v1.0 and v2.0 to the Prompt Hub
python generator.py --build-prompts --upload

# Re-run experiments against the same dataset (e.g. after editing the quality matrix)
python generator.py --build-experiments --upload --dataset-id <DATASET_ID>
\`\`\`

## Regenerating

\`\`\`bash
python generator.py --count 1000 --seed 42 --project-name "<project>_v2"
\`\`\`
```

## File manifest (your reference)

- `SKILL.md` — this file, invocation rules + workflow (workspace copy for repos that vendor skills: `.agents/skills/arize-synthetic-demo/SKILL.md`; Claude plugin checkout may mirror under `~/.claude/skills/arize-synthetic-demo/`)
- `references/approach.md` — high-level tour of the upstream repo
- `references/openinference.md` — attribute cheat sheet
- `references/frameworks.md` — per-provider LLM attrs
- `references/architectures.md` — span tree shapes
- `references/scenarios.md` — scenario recipes
- `references/evaluations.md` — eval dataframe shape
- `references/datasets-experiments.md` — dataset schema + model-family grid + quality matrix + ax CLI sequence
- `templates/generator_skeleton.py` — fill-in-the-blanks Python scaffold
- `templates/snippets/*.py.snippet` — architecture-specific emitters + `dataset_experiments.py.snippet` (drop-in dataset+experiment block)
- `templates/requirements.txt` — pinned deps (includes `arize-ax-cli`)
- `templates/env.example` — env vars
- `templates/gitignore` — protects `.env`, `.venv/`, caches
- `scripts/make_notebook.py` — generator.py -> generator.ipynb
- `scripts/run_demo.py` — env setup + one-shot runner
