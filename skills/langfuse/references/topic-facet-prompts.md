---
name: langfuse-topic-facet-prompts
description: Draft, test, and improve the prompt of a custom Topics facet, or fix a facet whose topics group by the wrong thing, repeat each other, or miss cases.
---

# Custom facet prompts

Every trace gets one short summary per facet, and the summaries are clustered, so **whatever varies in the summary decides how the map groups traces**. Topics works per trace today: each summary describes one trace, and earlier turns of the same conversation are context only, so a question about a whole conversation or a single observation cannot be a facet yet; phrase it per trace or tell the user. Langfuse's shared instructions already supply the trace, mark the earlier conversation, set the output format, and require one English sentence of at most 30 words that uses only what the trace shows and drops names, IDs, amounts, dates, URLs and quotes while keeping the kind of thing involved. The facet prompt only says what to describe; do not spend it restating these. The [Topics docs](https://langfuse.com/docs/observability/features/topics) publish the built-in facet prompts; reuse their structure, and where they differ from the rules below, follow the rules.

## 1. Decide what the facet is for

1. Phrase the facet as an open-ended question asked of every trace ("what kind of retrieval problem occurred", "what did the user try to do with the export").
2. If the user already lists the categories they expect and wants counts, build an evaluator instead (`setting-up-evals.md`); an open-ended facet would only rediscover their list.
3. Name the one dimension the map should group by. Everything else stays out of the summary.

## 2. Write the prompt

1. **Open with what is described and about whom**, generically enough for chats, agents and pipelines ("the end user", "the run's result").
2. **Say what is out of scope:** other facets' dimensions, framework or harness steps, evaluation scaffolding, pasted material.
3. **Give an order of checks:** "Check A first, then B, otherwise C" makes small models consistent; contradicting rules make it worse.
4. **Fix the shape of the summary:** distinctive part first. Do not start every summary with the same words or prescribe one fixed sentence for the common case; identical text becomes one tight cluster or many look-alike ones. A small list of kinds for the varying parts (kinds of step, kinds of reaction) is fine: constrain the form, not the content.
5. **No reasons, causes or intentions** the trace does not state.
6. **Keep out the task's subject** when the facet is not about the subject, and say so explicitly ("Never name the task's subject or domain"); the shared instructions keep it by default. Subject words dominate the embedding and the map groups by subject instead.
7. **End the order of checks with a step that returns `not_applicable`**, and make it the answer when in doubt for facets about rare events. Say that recovered or harmless problems are not findings. Like the built-in prompts, add one `Status:` line saying when the facet is `not_applicable` and when the input is `insufficient_input`.
8. **Examples get copied.** Use a few, vary their content, show the shape, and make each follow the order of checks.
9. **Stay under 4,000 characters** (editor limit; name up to 100, description up to 500). Cut examples before cutting the order of checks.

## 3. Test before saving

You cannot run a draft facet; the user runs it in the facet editor's test panel, one trace at a time.
1. Pick 6 to 10 real traces that match the map's filter: typical ones, the cases the facet is for, near-misses, and traces where nothing applies. Write down the expected status and summary before any run.
2. Give the user the prompt text and trace links; they run each in the test panel and paste the results. Compare in a table: trace link, expected, actual.
3. Check beyond correctness: does each summary vary only along the facet's dimension? Would traces that belong together produce similar text, and traces that differ produce different text?
4. If a summary is wrong, first check that the fact is visible in the trace at all (final output, errors, tool results). No wording fixes missing input.

## 4. Improve it

Follow `prompt-engineering.md`, with these differences:
- Read the facet's current prompt and version from `unstable-topic-facets` (or the MCP facet tool; pass `active=false` if the facet is not on a live map yet); do not ask the user to paste it.
- Fix a failure class by changing the order of checks or the summary shape before adding a rule; a rule per observed miss rarely changes the output.
- Have the user re-run the same traces for every version, and the doubtful ones twice: the same prompt can give a different answer on the same trace.
- Show the user each change and the before/after table; they save what they approve.
- A new facet can be backfilled onto recent traces when the user adds it to a live map; a new version of an existing facet applies only to traces arriving afterwards. Once enough have arrived, read back the summaries with the new `facetVersion` and their topics yourself; older-version summaries say nothing about the change. Topics grouped by subject point to rule 2.6, a large share of `not_applicable` where findings were expected to rule 2.7. Generic topics mean the prompt is too vague about its dimension; near-identical summaries mean its shape leaves too little room to vary.
