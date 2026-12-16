---
name: langfuse-topics
description: Explore Langfuse Topics, the clustered map of production traces, to find what users do with an agent, where it breaks, and what to evaluate next.
---

# Topics

Fetch the [Topics docs](https://langfuse.com/docs/observability/features/topics) first for concepts, setup steps and UI names.

## Topics or evals?

- **Topics** answers "what is happening that we haven't thought to check?". Nothing is defined up front; topics are discovered from the data and new ones appear as traffic changes.
- **Evals** answer "how often does X happen" or "is this output good by criterion X". The criterion comes first, and the score per trace can be compared over time, alerted on, or used as a gate.

Use Topics to find what to evaluate, then an evaluator to measure it ([setting-up-evals.md](setting-up-evals.md)). Never report a topic's share of traces as a metric: some traces stay unassigned, names are written by a model, and a summary can change between runs. Counts of a known state come from evaluators.

## Interface

Topics works per trace today: every summary, topic and assignment refers to one trace. Discover the connected project MCP server's Topics tools first (`list*`/`get*`, `previewTopicMap`, `createTopicMap`, `updateTopicMap`, `refreshTopicMap`, `deleteTopicMap`, plus facet tools in [topic-facet-prompts.md](topic-facet-prompts.md)); the CLI's `unstable-topic*` resources cover reads (and management once the CLI catches up to the server's OpenAPI spec; `testTopicFacet` is MCP-only). When write or test tools are unavailable on a deployment, have the user make the change in the UI (`<LANGFUSE_BASE_URL>/project/<projectId>/topics`) and verify by reading the result back.

## Workflows

### 1. Check setup
1. List maps. None means Topics is not set up: walk the user through the docs' setup (detail/management calls also return `409` with setup guidance if models are not configured). A 404 on the list call means the deployment predates the Topics API.
2. Read each map's `filter` — or test a candidate filter with `previewTopicMap` (no model calls) to check estimated counts and summary coverage before creating a map. A filter on environment alone often pulls in helper calls such as title generation, which then dominate the map; propose a `traceName` filter.
3. The daily update skips a live map with fewer than 100 applicable summaries per facet. For fewer traces or a fixed window, run `refreshTopicMap` (or **Refresh map** in the UI) and poll `getTopicMap` with `refreshRequestId` to confirm each `runId` became the serving `facets[].clusteringRunId`, or create a snapshot (`createTopicMap` `kind: "snapshot"`; snapshot minimums are in the docs). Confirm with the user before paid actions (live maps, snapshots with `summarize`, refreshes); creating a live map does not backfill historical traces, and `updateTopicMap` replaces supplied lists wholesale (`getTopicMap` first to preserve existing `facetIds` and pass `ifRevision`).

### 2. Read a map
1. Scope topic, summary and assignment calls to one `mapId` (unscoped calls aggregate all live maps and omit snapshots). On the facet that matches the question, start from the largest topics and from topics on Issues or negative Sentiment.
2. For each topic of interest, read its summaries and open 5 to 10 traces. Confirm or correct the name in your own words.
3. Report patterns largest first, each with one or two trace links; give trace counts as approximate sizes within this map, not as rates. Let the user choose what to pursue.

### 3. Cross facets
List one Intent topic's assignments (`topicStableId`, scoped to `mapId`), then query Outcome, Issues or Sentiment for those trace IDs in batches of up to 100 (`traceId` `any of` filter) and join on `traceId` (or the reverse) to see which kinds of requests go badly. Use `topic-summaries` when you also need `not_applicable` or `awaiting_map` traces (`topic-assignments` returns only `assigned` and `outlier`). On both endpoints, keep paging while `meta.cursor` is non-null, even after a short or empty page.

### 4. Go from a topic to a fix
After reading traces, propose one of: a prompt change ([prompt-engineering.md](prompt-engineering.md)), missing context or knowledge for the agent, an instrumentation gap, or an evaluator for the pattern so it is measured from now on ([setting-up-evals.md](setting-up-evals.md)).

### 5. Follow change over time
- Live-map topics, counts, summaries and assignments cover only the request window: the last 7 days by default, at most 30 via `fromTimestamp`/`toTimestamp` (echoed as `window`). Use the same window for every call you compare or join. Topics shrink and disappear as their traces age out, which is not evidence of a fix.
- Compare topics across updates by `stableId`, not by `versionId` or name; names are rewritten when a topic changes.
- Changing a facet's prompt creates a new facet version (`facetVersion` on each summary). The next update clusters only the new version's summaries, so the map restarts from traces summarized since the change; do not compare its topics or sizes with the earlier version's.

## Which layer is wrong?

| Symptom | Likely cause | Check |
|---|---|---|
| Topics split by subject or domain on a facet about something else | facet prompt | summaries name the task's subject |
| Many identical summaries, look-alike topics | facet prompt | how many distinct summaries there are |
| One large "no reply" or "unknown ending" topic | trace content | raw trace `GENERATION` output vs the trace's **Show topics transcript** view in the UI; structured or client-side replies may be missing |
| Errors never mentioned | trace content | whether errors are recorded on the trace and shown in its **Show topics transcript** view |
| Most traces unassigned | expected on facets about rare events; otherwise clustering | per-facet status counts returned with the topics list: not applicable (expected), outlier (clustering), awaiting map (too new or too few summaries) |
| No summaries | setup | docs: Paused processing and the `GENERATION` input/output requirement; else check the map `filter` (e.g. environment name) and the empty or too-large input counts |

Many small topics are normal on large maps; only look-alike ones point to the facet prompt. For a facet prompt problem, use [topic-facet-prompts.md](topic-facet-prompts.md).
