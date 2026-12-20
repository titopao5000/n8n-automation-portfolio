# n8n-automation-portfolio

A collection of workflow automations built with [n8n](https://n8n.io/), running as a self-hosted n8n Community Edition instance in Docker.

This portfolio follows the four free courses in [n8n Academy](https://n8n.io/education/). Each workflow is exported from n8n as a JSON file, so it can be imported into any n8n instance.

## Tech stack

- **n8n** (self-hosted Community Edition, v3.6.8)
- **Docker Desktop** on Windows 11, with WSL2
- **REST APIs** through the HTTP Request node

## Course roadmap

- [ ] **QS101 n8n Quickstart**: workflows with triggers, HTTP requests, data handling, and a working AI agent
  - [x] Splitting API results with the Split Out node
- [ ] **n8n101 Essentials**: how nodes and executions work, triggers and schedules, moving data between nodes
- [ ] **n8n102 Integrations**: control flow, sub-workflows, error handling, APIs, webhooks, and credentials
- [ ] **n8n103 In Practice**: AI agents with tools and memory, testing, debugging, and production readiness
- [ ] **Foundations pathway certificate** (earned by finishing n8n101, n8n102, and n8n103)

## Workflows

### QS101: Splitting API results with the Split Out node

**File:** [`qs101-splitting-api-results.json`](qs101-splitting-api-results.json)

**Goal:** Turn an API response that holds a nested array into separate items, so later nodes can process each record on its own.

**Flow:**

```
Manual Trigger -> GetPokemon (HTTP Request) -> SplitPokemon (Split Out)
```

| Node | Type | What it does |
| --- | --- | --- |
| Manual Trigger | Manual Trigger | Starts the workflow on demand. |
| GetPokemon | HTTP Request | Sends a GET request to `https://pokeapi.co/api/v2/pokemon?limit=5`. The response is 1 item with a `results` array of 5 Pokemon. |
| SplitPokemon | Split Out | Splits the `results` field, which produces 5 separate items, each with a `name` and a `url`. |

**What this shows:**

- Calling a public REST API from n8n with the HTTP Request node.
- Using the Split Out node to unpack a nested array (`results`) into individual items.
- Why this matters: without Split Out, the API response is a single item, so any downstream node runs only once. After the split, downstream nodes run once per Pokemon.

**Expected result:** 5 items from SplitPokemon, each with a `name` and a `url`, for example `bulbasaur`, `ivysaur`, `venusaur`, `charmander`, and `charmeleon`.

## How to import a workflow

1. Download the workflow's `.json` file from this repo.
2. In n8n, create a new workflow.
3. Open the workflow menu (three dots) and choose **Import from File**, or drag the JSON file onto the canvas.
4. Click **Execute workflow** to run it.

## Notes

- These workflows use public APIs and need no credentials.
- No API keys, passwords, or other secrets are stored in this repo.
