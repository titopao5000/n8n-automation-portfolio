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
  - [x] Merging data from two sources with the Merge node
  - [x] Looping and batch processing RSS feeds with the Loop Over Items node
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

### QS101: Merging data from two sources with the Merge node

**File:** [`qs101-merging-data.json`](qs101-merging-data.json)

**Goal:** Combine data from two different sources into one data set, and see how the Merge node's modes change the result.

**Flow:**

```
                          -> GetCustomerData (Customer Datastore) -> Input 1 -+
Manual Trigger -----------+                                                  +-> Merge
                          -> Characters (Code) -------------------> Input 2 -+
```

| Node | Type | What it does |
| --- | --- | --- |
| Manual Trigger | Manual Trigger | Starts the workflow on demand and runs both branches in parallel. |
| GetCustomerData | Customer Datastore (n8n training) | Returns the training customer list: Operation **Get All People** with **Return All** enabled, which gives 5 customers. |
| Characters | Code (JavaScript) | Returns 4 fixed items, each with a `name` and a nested `country.name`: Jay Gatsby, José Arcadio Buendía, Max Mustermann, and John Smith. |
| Merge | Merge | Input 1 is GetCustomerData and Input 2 is Characters. It is saved in **Combine** mode with **Matching Fields** (Merge by Fields), matching Input 1 `name` with Input 2 `name`. |

**What this shows:**

- Running two branches in parallel from one trigger, then bringing them back together with the Merge node.
- **Append** puts every item from Input 1 first, followed by every item from Input 2, in one list.
- **Combine** with **Merge by Fields** (shown as **Matching Fields** in this n8n version) works like a database join. It keeps only the items whose key field matches in both inputs and merges their fields. Here the key is `name`, so the output lists the customers who also appear in the Characters data.

**Expected results:**

- The Customer Datastore returns 5 customers: Jay Gatsby, José Arcadio Buendía, Max Sendak, Zaphod Beeblebrox, and Edmund Pevensie.
- **Append** (step 6 of the exercise): 9 items, the 5 customers followed by the 4 characters.
- **Combine / Merge by Fields on `name`** (the saved configuration): 2 items, `Jay Gatsby` and `José Arcadio Buendía`, because only those names appear in both data sets.
- These results come from the customer records bundled in the training node and the Characters code. The workflow has not been run yet, so click **Execute workflow** to confirm them.

### QS101: Looping and batch processing RSS feeds with the Loop Over Items node

**File:** [`qs101-looping-batch-processing.json`](qs101-looping-batch-processing.json)

**Goal:** Read RSS feeds from multiple sources one at a time by processing them in batches with the Loop Over Items node.

**Flow:**

```
Manual Trigger -> FeedURLs (Code) -> BatchFeeds (Loop Over Items) --loop--> ReadFeed (RSS Read) --+
                                          ^                                                     |
                                          +-----------------------------------------------------+
```

| Node | Type | What it does |
| --- | --- | --- |
| Manual Trigger | Manual Trigger | Starts the workflow on demand. |
| FeedURLs | Code (JavaScript) | Returns 2 items, each with a `url`: `https://medium.com/feed/n8n-io` and `https://dev.to/feed/n8n`. |
| BatchFeeds | Loop Over Items (Split In Batches) | Splits the incoming items into batches of **Batch Size** 1, so one feed URL is passed on at a time through its **loop** output. |
| ReadFeed | RSS Read | Reads the feed at `{{ $json.url }}`. Its output is connected back to BatchFeeds, which sends the next batch until every URL has been processed. |

**What this shows:**

- Creating a loop by connecting a node's output back to an earlier node, with the Loop Over Items node handling the batches.
- Processing the feeds in batches of 1, one URL per pass of the loop, as the exercise asks.
- Using the **loop** output of Loop Over Items for each batch. The **done** output is left unconnected in this exercise; when the loop finishes it would carry the combined items from all batches.

**Expected results:**

- FeedURLs returns 2 items, one per feed URL.
- When the loop finishes, the combined output holds the feed items from both sources. The lesson screenshot showed 2 feed URLs and 22 items in total. That count comes from that screenshot and was not verified here, because the workflow has not been run from this setup. Feed contents also change over time, so the total can differ.

## How to import a workflow

1. Download the workflow's `.json` file from this repo.
2. In n8n, create a new workflow.
3. Open the workflow menu (three dots) and choose **Import from File**, or drag the JSON file onto the canvas.
4. Click **Execute workflow** to run it.

## Notes

- These workflows use public APIs and need no credentials.
- No API keys, passwords, or other secrets are stored in this repo.
