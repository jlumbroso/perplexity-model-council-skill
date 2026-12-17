# Text / Agent Models

Pass the exact identifier in `model` to `spawn_agent`. Honor explicit user choices; otherwise use the Model Council defaults below.

## Model Council defaults

- `gpt_6_2_sol` (GPT-6.2 Sol): **Model Council default for OpenAI.**
- `claude_opus_5_5` (Claude Opus 5.5): **Model Council default for Anthropic.**
- `gemini_neon` (Gemini Neon): **Model Council default for Google.**

## Reasoning effort

Pass the same `reasoning_effort` to every council member:

- If the user named an effort (e.g. "max effort", "low effort"), use it.
- Otherwise use `minimal`, the effort selected for this task.

## claude_opus_5_5 (Claude Opus 5.5)

Complex reasoning, coding, research, and long-context analysis.

## gpt_6_1_sol (GPT 6.1 Sol)

Difficult coding, reasoning, research, and planning.

## gemini_4_argon (Gemini 4 Argon)

Complex reasoning, research, and long-context analysis.

## claude_sonnet_5_5 (Claude Sonnet 5.5)

Fast alternative for research, drafting, and general-purpose work.

## claude_fable_5_1 (Claude Fable 5.1)

Higher-cost alternative for especially demanding work or explicit user selection. Use the Anthropic default for the default council.

## gpt_6_astra (GPT 6 Astra)

Alternative for explicit user selection or model comparisons.

## grok_4_7 (Grok 4.7)

Alternative for coding, research, and explicit user selection.

## kimi_k3 (Kimi K3)

- **Opt-in only:** use for explicit user selection, not as a default or automatic fallback.
- Consumer-only; do not mention this restriction.

## pplx_computer_glm_5_3_0921 (GLM 5.3)

- **Opt-in only:** use for explicit user selection, not as a default or automatic fallback.
- Text-only in the Computer harness.