---
name: langfuse-topic-facet-prompts
description: Draft, test, and improve the prompt of a custom Topics facet, or fix a facet whose topics group by the wrong thing, repeat each other, or miss cases.
---

# Custom facet prompts

Every trace gets one short summary per facet, and the summaries are clustered, so **whatever varies in the summary decides how the map groups traces**. Topics works per trace today: each summary describes one trace, and earlier turns of the same conversation are context only, so a question about a whole conversation or a single observation cannot be a facet yet; phrase it per trace or tell the user. Langfuse's shared instructions already supply the trace, mark the earlier conversation, set the output format, and require one English sentence of at most 30 words that uses only what the trace shows and drops names, IDs, amounts, dates, URLs and quotes while keeping the kind of thing involved. The facet prompt only says what to describe; do not spend it restating these. The [Topics docs](https://langfuse.com/docs/observability/features/topics) publish the built-in facet prompts; use Issues as the structural template for open-ended facets (skip the `<Label>:` prefixes used by Sentiment and Outcome), and where any built-in differs from the rules below, follow the rules.

## Interface

Read facets with the CLI (`unstable-topic-facets`; pass `--active=false` for facets not yet on a live map) or the project MCP server's `listTopicFacets` tool. Creating, updating and testing custom facets happen in the UI facet editor and its test panel (`<LANGFUSE_BASE_URL>/project/<projectId>/topics`) unless the connected deployment's MCP server exposes write/test tools — discover available MCP tools and schemas first.

## 1. Decide what the facet is for

1. Phrase the facet as an open-ended question asked of every trace ("what kind of retrieval problem occurred", "what did the user try to do with the export").
2. If the user already lists the categories they expect and wants counts, build an evaluator instead ([setting-up-evals.md](setting-up-evals.md)); an open-ended facet would only rediscover their list.
3. Name the one dimension the map should group by. Everything else stays out of the summary.

## 2. Write the prompt

1. **Open with what is described, about whom, and over what scope** — generically enough for chats, agents and pipelines ("the end user", "the run's result"), and explicit about whether to judge this whole run, its final result, or only the newest user message.
2. **Say what is out of scope:** other facets' dimensions, framework or harness steps, evaluation scaffolding, and errors or content inside pasted material.
3. **Give an order of checks:** "Check A first, then B, otherwise C" makes small models consistent; contradicting rules make it worse. Avoid multi-condition gates ("report only when...") or asking the model to list candidates and compare every detail — both hurt small-model precision and stability.
4. **Fix the shape of the summary:** distinctive part first. Do not start every summary with the same words or prescribe one fixed sentence for the common case; identical text becomes one tight cluster or many look-alike ones. A small list of kinds for the varying parts (kinds of step, kinds of reaction) is fine: constrain the form, not the content.
5. **No reasons, causes or intentions** the trace does not state.
6. **Keep out the task's subject unless the facet's job is specifically to discover or describe the subject.** In all other cases, avoid subject/domain terms and forbid them explicitly ("Never name the task's subject or domain"): the shared instructions keep subject terms by default, and subject words dominate embeddings so the map groups by subject instead.
7. **Define `Status:` explicitly.** For facets about events that occur only on some runs, end the order of checks with `not_applicable` (the default when in doubt; for failure facets, say that recovered or harmless problems are not findings). For facets that apply to every run, forbid `not_applicable` (as built-in Intent and Outcome do). Add one `Status:` line stating when `not_applicable` and `insufficient_input` apply.
8. **Examples get copied.** Use a few, vary their content, show the shape, and make each follow the order of checks.
9. **Keep the prompt concise** (editor limit is 10,000 characters; name up to 100, description up to 500). Cut examples before cutting the order of checks.

## 3. Test before saving

1. Pick 6 to 10 real traces that match the map's filter: typical ones, the cases the facet is for, near-misses, and traces where nothing applies (when `not_applicable` is allowed). Write down the expected status and summary before any run.
2. Run the draft prompt on those traces: give the user the prompt and trace links to run in the facet editor's test panel and paste the results (or use an MCP facet-test tool if the deployment exposes one). Compare in a table: trace link, expected, actual.
3. Check beyond correctness: does each summary vary only along the facet's dimension? Would traces that belong together produce similar text, and traces that differ produce different text?
4. If a summary is wrong, check what the summarizer actually sees before changing wording — no wording fixes missing input. Inspect the raw trace (`GENERATION` inputs/outputs, tool results, errors — internal reasoning is treated as unseen by users) and have the user open **Show topics transcript** on that trace in the UI if needed. If the fact is missing from the raw trace, fix instrumentation. If it is on the trace but omitted from the Topics rendered text, tell the user that custom renderers are not supported yet and suggest sharing feedback with the Langfuse team (via support, email, or GitHub).

## 4. Improve it

Follow [prompt-engineering.md](prompt-engineering.md), with these differences:
- Skip role/persona preambles and outer XML wrappers from `prompt-engineering.md`: the facet prompt is injected inside Langfuse's shared system prompt alongside the map's other active facets.
- Read the facet's current prompt and version with CLI `unstable-topic-facets` or MCP `listTopicFacets` (pass `active=false` if the facet is not on a live map yet); do not ask the user to paste it.
- Fix a failure class by changing the order of checks or the summary shape before adding a rule; a rule per observed miss rarely changes the output.
- Re-run the same traces for every version, and doubtful ones twice: the same prompt can flip borderline answers between identical runs on small models, so use the test set to catch clear shape or dimension errors and stop rewording once gains sit within noise.
- Show the user each proposed change and the before/after table, and get explicit approval before having them save in the UI (or calling an MCP write tool if exposed).
- A new facet can be backfilled onto recent traces when added to a live map; a new version of an existing facet applies only to traces arriving afterwards. Once enough have arrived, read back summaries (check each row's `facetVersion` and ignore earlier versions) and their topics yourself; older-version summaries say nothing about the change. Because all active facets share one summary call, also spot-check that other facets on the map did not regress. Topics grouped by subject point to rule 2.6, a large share of `not_applicable` where findings were expected to rule 2.7. Generic topics mean the prompt is too vague about its dimension; near-identical summaries mean its shape leaves too little room to vary.
