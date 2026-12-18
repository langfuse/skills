---
name: langfuse-topic-facet-prompts
description: Draft, test, and improve the prompt of a custom Topics facet, or fix a facet whose topics group by the wrong thing, repeat each other, or miss cases.
---

# Custom facet prompts

Every trace gets one short summary per facet, and the summaries are clustered, so **whatever varies in the summary decides how the map groups traces**. Topics works per trace today: each summary describes one trace, and earlier turns of the same conversation are context only, so a question about a whole conversation or a single observation cannot be a facet yet; phrase it per trace or tell the user. Langfuse's shared instructions already supply the trace, mark the earlier conversation, set the output format, and require one English sentence of at most 30 words that uses only what the trace shows and drops names, IDs, amounts, dates, URLs and quotes while keeping the kind of thing involved. The facet prompt only says what to describe; do not spend it restating these. The [Topics docs](https://langfuse.com/docs/observability/features/topics) publish the built-in facet prompts; use Issues as the structural template for open-ended facets (skip the `<Label>:` prefixes used by Sentiment and Outcome), and where any built-in differs from the rules below, follow the rules.

## Interface

Discover the connected project MCP server's Topics tools and schemas first to read facets (include inactive facets for ones not yet on a live map; do not ask the user to paste the prompt), test drafts on traces (MCP-only), and create or update facets. If a facet already asks this question, improve it or replace it on the map instead of adding a second one. If write or test tools are unavailable on a deployment, read via CLI `unstable-topic-facets` and have the user test and save in the UI facet editor (`<LANGFUSE_BASE_URL>/project/<projectId>/topics`).

## 1. Decide what the facet is for

1. Phrase the facet as an open-ended question asked of every trace ("what kind of retrieval problem occurred", "what did the user try to do with the export").
2. If the user already lists the categories they expect and wants counts, build an evaluator instead ([setting-up-evals.md](setting-up-evals.md)); an open-ended facet would only rediscover their list. Keep the default output, **A summary**. Choose **A summary and a label** only when the user asks for fixed buckets to explore instead of count ([Choose the output](https://langfuse.com/docs/observability/features/topics#custom-facets)): label names and descriptions are appended to the prompt automatically, so give only the order for deciding the label and keep it out of the summary.
3. Keep it to one question. Everything else stays out of the summary. From a short request, neither guess nor interview. Look at a few matching traces, then tell the user in one message which question you think the facet should answer about each trace, with two or three example traces and the summary each would get, and ask what is off. Ask a separate question only if the goal itself is unclear.

## 2. Write the prompt

1. **Open with what is described, about whom, and over what scope** — generically enough for chats, agents and pipelines ("the end user", "the run's result"), and explicit about whether to judge this whole run, its final result, or only the newest user message.
2. **Say what is out of scope:** other facets' dimensions, framework or harness steps, evaluation scaffolding, and errors or content inside pasted material.
3. **Give an order of checks:** "Check A first, then B, otherwise C" makes small models consistent; contradicting rules make it worse. Avoid multi-condition gates ("report only when...") or asking the model to list candidates and compare every detail — both hurt small-model precision and stability.
4. **Fix the shape of the summary:** distinctive part first. Do not start every summary with the same words or prescribe one fixed sentence for the common case; identical text becomes one tight cluster or many look-alike ones. A small list of kinds for the varying parts (kinds of step, kinds of reaction) is fine: constrain the form, not the content.
5. **No reasons, causes or intentions** the trace does not state.
6. **Keep out the task's subject unless the facet's job is specifically to discover or describe the subject.** In all other cases, avoid subject/domain terms and forbid them explicitly ("Never name the task's subject or domain"): the shared instructions keep subject terms by default, and subject words dominate embeddings so the map groups by subject instead.
7. **Define `Status:` explicitly.** For facets about events that occur only on some runs, end the order of checks with `not_applicable` (the default when in doubt; for failure facets, say that recovered or harmless problems are not findings). For facets that apply to every run, forbid `not_applicable` (as built-in Intent and Outcome do). Add one `Status:` line stating when `not_applicable` and `insufficient_input` apply.
8. **Examples get copied.** Use a few, vary their content, show the shape, and make each follow the order of checks.
9. **Keep the prompt concise** (up to 10,000 characters; name up to 100, description up to 500). Cut examples before cutting the order of checks. Name the facet after what it asks about ("Handoff reason"), not a variant of another facet; the name cannot be changed later.

## 3. Test before creating or updating

1. Pick 6 to 10 real traces that match the map's filter: typical ones, the cases the facet is for, near-misses, and traces where nothing applies (when `not_applicable` is allowed). A map preview can sample up to 10 traces with start times — supplement with observations (keeping each trace's start time) when you need specific edge cases. Write down the expected status and summary before any run.
2. Run the facet-test tool once per trace with the draft prompt (and against the existing facet for a baseline — creates nothing, may incur model charges; if unavailable, give the user the prompt and trace links for the editor's test panel). Compare in a table: trace link, expected, actual.
3. Check beyond correctness: does each summary vary only along the facet's dimension? Would traces that belong together produce similar text, and traces that differ produce different text?
4. If a summary is wrong, check what the summarizer actually sees before changing wording — no wording fixes missing input. Inspect the raw trace (`GENERATION` inputs/outputs, tool results, errors — internal reasoning is treated as unseen by users) and have the user open **Show topics transcript** on that trace in the UI if needed. If the fact is missing from the raw trace, fix instrumentation. If it is on the trace but omitted from the Topics rendered text, tell the user that custom renderers are not supported yet and suggest sharing feedback with the Langfuse team (via support, email, or GitHub).

## 4. Improve it

Follow [prompt-engineering.md](prompt-engineering.md), with these differences:
- Skip role/persona preambles and outer XML wrappers from `prompt-engineering.md`: the facet prompt is injected inside Langfuse's shared system prompt alongside the map's other active facets.
- Fix a failure class by changing the order of checks or the summary shape before adding a rule; a rule per observed miss rarely changes the output.
- Re-run the same traces for every version, and doubtful ones twice: the same prompt can flip borderline answers between identical runs on small models, so use the test set to catch clear shape or dimension errors and stop rewording once gains sit within noise.
- Show the user each proposed change and the before/after table, and get explicit approval before creating or updating the facet via MCP (reading it first for its current revision and connected live maps) or having them save in the UI. When updating an existing facet, tell the user up front that it creates a new version applying only to future traces across all connected live maps (no backfill via API/MCP; pinned snapshots are unaffected), restarting those facets' topics so earlier topics and sizes stop being comparable.
- A newly created facet starts unattached: test it on historical traces with a snapshot that summarizes new traces, or attach it to a live map (preserving existing facets when updating the map; backfilling recent traces onto a live map is UI-only). Once enough new-version summaries have arrived, read them back (check each row's `facetVersion` and ignore earlier versions) and inspect the resulting topics yourself. Because all active facets share one summary call, also spot-check that other facets on the map did not regress. Topics grouped by subject point to rule 2.6, a large share of `not_applicable` where findings were expected to rule 2.7. Generic topics mean the prompt is too vague about its dimension; near-identical summaries mean its shape leaves too little room to vary.
