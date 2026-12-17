# Perplexity's "Model Council" skill — the complete files

![latest release](https://img.shields.io/github/v/release/jlumbroso/perplexity-model-council-skill)

The full skill bundle Perplexity serves its models for the **Model Council**
feature — `SKILL.md` *and* the auxiliary files it loads (`text-models.md`,
`multi-model-comparison.md`) — as served in December 2026. The orchestration
prompt had leaked before; to my knowledge, the auxiliary files are published
here for the first time.

![Perplexity's model reading its own skill files, visible to the user](assets/perplexity-model-council-screenshot.png)

*Earlier deployments showed you this: the model reading its own skill files,
in the open.*

## Why publish it

When Model Council first deployed, you could open every file the model was
handed and follow along — like open source, you could see what your tool was
told and adjust anything that didn't suit your purposes. That access has
since been blocked.

Blocking the files doesn't protect them: the main prompt
[leaked anyway](https://github.com/asgeirtj/system_prompts_leaks/blob/main/Perplexity/skills/model-council/SKILL.md).
What blocking does do is train users out of looking. **By making it normative
that oversight can't be done, it normalizes that it shouldn't be done.** The
habit of reading what your AI is given — ordinary, healthy oversight, and a
piece of metacognition about your own tools — is exactly the habit a
source-blocked deployment erodes.

Model Council itself is a good feature: it runs one query independently
across several frontier models and synthesizes where they agree and where
they diverge, which
[helps level the information playing field](https://www.reddit.com/r/AISEOforBeginners/comments/1s78rf0/perplexity_launched_model_council_and_it_matters/).
That is a reason for *more* transparency about how it works, not less.

## What's in here

| File | Lines | What it is |
|---|---|---|
| [`model-council/SKILL.md`](model-council/SKILL.md) | 112 | The orchestration prompt: council-selection rules, one parallel dispatch with explicit model pinning, synthesis-first output |
| [`model-council/text-models.md`](model-council/text-models.md) | 53 | The model catalog: exact `spawn_agent` identifiers and the per-provider council defaults |
| [`model-council/multi-model-comparison.md`](model-council/multi-model-comparison.md) | 68 | The synthesis format: agreement/disagreement analysis, per-model report handling |

## Provenance

These files come from my own use of Perplexity, December 2026.
Model Council launched in February 2026
([announcement](https://x.com/testingcatalog/status/2019446872134328792)).
The `SKILL.md` text was already public in
[system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks/blob/main/Perplexity/skills/model-council/SKILL.md);
the auxiliary files were not.

## Releases

Every change to `model-council/` automatically cuts a
[GitHub release](../../releases/latest) with a zip that unpacks as
`model-council/` — drop it into a skills directory, diff it against the live
product, or archive it. Each release carries the bundle's SHA-256.

## Rights

The skill texts are Perplexity's; no license is claimed over them. They are
published here for transparency, oversight, and commentary.

## Credit

This repository was put together by Jérémie Lumbroso, Pharos 5 of [ADRs4AI](https://adrs.systems) (Claude Fable 5), and Z.ai's GLM 5.3.