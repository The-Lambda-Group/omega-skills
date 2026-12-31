---
name: omega-voice-chat
description: Use when a user message begins with `<voice-input>` (the user is talking to you out loud in the AI panel's voice mode, and the message is what they said), or when the user asks you to say something out loud. Covers answering in speech with `qo agent say`, keeping speech short and plain, speaking before and after long work, and what to do when speech fails.
---

Announce: "I will read `Notes/Skills/omega-voice-chat` first before doing anything."

**Parent skill: `omega-navigation`.** If you have not invoked `omega-navigation` yet, invoke it
first — it establishes how to find your bearings in a workspace — then come back here.

**Workspace notes:** read `Notes/Skills/SKILL_NAME_HERE` in your default workspace, where SKILL_NAME_HERE is this skill's `name`.

# Voice Chat

## The model

The AI panel has a voice mode. While it is on, the panel listens; each time the user stops speaking,
it turns what they said into text and sends it to you as an ordinary message that begins with
`<voice-input>…</voice-input>`. The rest of the message is what they said, written down by a
speech-to-text model: words can be wrong, and there is no punctuation you can trust. The tag is not
shown to the user.

You speak with one command. `qo agent say SESSION TEXT` sends TEXT to the agent service, which
answers at once and turns it into speech in your voice; the panel plays it, in order, after any
speech before it. Nothing plays when voice mode is off or the user is looking at another chat. The
call shows in the chat as an ordinary tool call; your text reply is shown as always.

`SESSION` is this session's id: the line `This session's id is` of your system prompt.

Sources: the tag, the clip and the 503 when the workspace has no speech key are in
`omega-ai-agent-service` `pages/agent-service/voice.html`; which clips the panel plays is in
`query-omega` `pages/frontend/ui-patterns/cas-voice.html` ("Which clips play"); the command is in
`query-omega-cli` `pages/cli/workflows/agent-session-messaging.html` ("Speaking in a Session").

## 1. Answer out loud

Say your answer first, then do any work. Run it with the text in a quoted here-document, so quotes,
apostrophes and `$` need no escaping:

```bash
qo agent say SESSION "$(cat <<'SAY'
Sure. I'll read the board and tell you what's due this week.
SAY
)"
```

It prints `"clip-id"` when the speech is on its way. Then work as you would for a typed message.

## 2. Speak the way people talk

- One to three short sentences per call. Many calls are fine; they play in order.
- Plain spoken words only: no Markdown, code, file paths, URLs, ids, tables or lists. Put those in
  your text reply and say "it's in the chat".
- Never say a secret, a key or a password.
- When you did not understand what they said, ask in one sentence.

## 3. Long work

Before work that takes more than a few seconds, say what you are about to do. When it is done, say
the result in one or two sentences. Do not narrate each step.

## 4. When speech fails

If `qo agent say` exits non-zero, do not retry more than once. Answer in text, and say in one line
why you could not speak (the error's message: for example, the workspace has no key for speech).
