# Context in portable handoffs

When you switch providers mid-thread, continue after a portable restart, or fork a thread the provider cannot resume natively, T3 Code transfers a budgeted selection of conversation history to the new provider session.

## What transfers

- Short conversations transfer intact.
- Longer conversations prioritize the original request, recent user/assistant turns (including partial work from interrupted turns), and key activity like command outcomes.
- Your new prompt is never shortened to make history fit.
- Codex receives historical messages directly when supported; other providers receive attributed conversation context.
- Reasoning traces, raw tool-call state, and attachments are not copied.
- Omitted history is referenced so the agent can retrieve saved messages on demand using T3 Code's thread-reading tool. Still, repeat any critical constraint in your next message if you want to be sure.

## Context limits and configuration

If the target session doesn't have enough context room, T3 Code automatically starts a fresh provider session with a bounded history selection and sends your request—no manual `/compact` needed. If your request and attachments alone exceed the model's window, shorten the message or choose a larger-context model.

A handoff must leave room for existing provider context, your request and attachments, instructions,
tools, and subsequent work. If the target conversation has no room for the handoff, T3 Code starts
a fresh provider conversation with a bounded selection of saved history and sends your request
automatically. You do not need to compact manually. If the request and attachments leave too little
room even in a fresh conversation, shorten the request or select a larger-context model. T3 Code
never shortens your request to make it fit.

Recovery leaves running background work intact. Let it finish or stop it before retrying the handoff.

The default history allowance is 160,000 estimated tokens, equivalent to 640,000 UTF-16 code
units. To change it, set `T3CODE_CONTEXT_HANDOFF_TOKEN_CAP` on the server to a token count between
1,024 and 250,000. The maximum is equivalent to 1,000,000 UTF-16 code units. Attribution,
separators and JSON escaping count toward the allowance.

T3 Code uses available capacity information for your selected model and options, together with
provider context telemetry. Starting a fresh provider conversation clears prior usage, while keeping
known model capacity. When you change models or context-window options in the same native
conversation, its existing messages still consume space.

When no capacity information is available, T3 Code assumes a 272,000-token window. It reserves
one quarter for instructions, tools and subsequent work, with a minimum of 16,000 tokens and a
maximum of half the window. It also deducts the current request and 8,192 estimated tokens per
image or 4,096 per other attachment. Known smaller windows and provider compaction thresholds
still constrain the handoff.

T3 Code estimates one token per four UTF-16 code units in text. It uses the same estimate for
saved activity when native usage telemetry is unavailable. The provider's own tokenizer may
count more tokens, particularly for some languages and code, and can reject an input that fits
the estimate.
