---
name: "yacc"
description: "YACC (Yet Another Context Checkpoint): keeps one durable Markdown context file for a long or multi-session conversation. Use when the user says yacc or checkpoint, on resume or after compaction when a context file exists, and at milestones, pauses or handovers in long work. Not for short chats unless the user's instructions ask for it, and not for the Yacc parser generator."
---

# YACC: Yet Another Context Checkpoint

Maintain one durable context file per conversation. Its purpose is to protect the conversation against compaction: it records what a summary of earlier turns tends to lose - decisions, corrections, superseded approaches, key results, and what was sent or only drafted. It is not a handover; a standalone handover for a receiver outside this conversation is a separate document. Prefer it over uncertain recall. New explicit user corrections and verified evidence override older file content.

## File identity and storage

- Name a new file `YYYY-MM-DD_<slug>_context.md`, using the conversation's start date and a short kebab-case subject. If the start date is unknown, use the file's creation date and disclose that fallback.
- Keep the name fixed. Record subject changes inside the file.
- Reuse this conversation's existing context file, whatever its name. Never create a competing copy.
- A new conversation continuing earlier work gets its own file. Read the predecessor, carry forward relevant context and open work, and record `Continues: <file>`. The only edit to the predecessor is `Continued in: <file>`.
- Use available durable storage, preferably accessible across conversations. If storage is session-local, disclose that limitation once and deliver a copy before each pause or handover and at the end of the work, because undelivered updates are lost when the session ends.

## When to read and update

Read on resume, after compaction, and immediately before every write.

Create the file when the user asks for a checkpoint, or once the work is clearly long or will span several sessions. Do not create one for a short or one-off chat, unless the user's project or custom instructions ask for one in every conversation; then create it on the first substantive turn. Capture the original request while it is still accessible.

Update after meaningful evidence, test results, decisions, corrections, external responses, agreed or sent communications, or completed course modules. Also checkpoint before a planned pause, handover, conversation switch, or long tool run.

As a backstop, update approximately every 10-15 substantive exchanges, and whenever the user says "checkpoint" or "yacc". Skip writes when nothing material changed. Compaction may make earlier wording inaccessible; event-based checkpoints are the primary safeguard.

## Document structure

Start with a `#` title, then these sections in order, each as a `##` heading with exactly the name shown, so later updates can locate them reliably. Omit irrelevant sections, except Original request and Metadata.

1. **Original request** - quote the original assignment exactly when accessible. Otherwise write, outside a quotation: "Original unavailable; known goal: ..."
2. **Metadata** - conversation title and available ID/link; predecessor/successor references; Updated; Coverage through the last specific event; Status; Sources; Evidence boundary; Inaccessible/unknown. Distinguish live inspection from supplied snapshots, including their dates, and state what was actually changed.
3. **Working context** - environment, versions, constraints, preferences, communication rules, critical details, references, attachments, and artifact locations.
4. **Investigation and decisions** - events, actions, results, hypotheses, corrections, rejected and superseded approaches with reasons. Include subject changes and deliberate decisions not to ask, investigate, or communicate something.
5. **Communications** - exact final SENT and agreed DRAFT messages, with known dates and channels. Record flaws and whether corrections are pending or sent; never silently rewrite a historical sent message.
6. **Current state and continuation** - open questions; internal and external actions with owners and blockers; the next step with prerequisites and freshness checks; reusable snippets with execution status, results, and limitations.

For courses, preserve the original assignment and record module objectives, completed exercises, sourced concepts, and gaps to revisit in the applicable sections.

## Template

````markdown
# <Conversation subject> - context

## Original request

> <exact original wording>

<or, outside a quotation: Original unavailable; known goal: ...>

## Metadata

- **Conversation:** <title>; <ID/link if available>
- **Continues:** <predecessor file, if any>
- **Continued in:** <successor file, if any>
- **Updated:** YYYY-MM-DD
- **Coverage:** through <last specific event>, YYYY-MM-DD
- **Status:** Open | Waiting on <role> | Closed YYYY-MM-DD - <outcome>
- **Sources:** <conversation range, attachments, exports, tickets>
- **Evidence boundary:** inspected <...>; changed <...>; live inspection <...>; supplied snapshots <what, dated>; unverified <...>
- **Inaccessible/unknown:** <...>

## Working context

- **Environment:** <systems, versions>
- **Constraints and preferences:** <...>
- **Communication rules:** <...>
- **Critical details and references:** <IDs, keys, configuration names>
- **Attachments and artifacts:** <name - durable location, or labelled session-local / inaccessible / last known location>

## Investigation and decisions

- YYYY-MM-DD - <event, action or result> - <evidence>
- **Hypothesis:** <...> - <supported / refuted / untested, with evidence>
- **Decision:** <...> - <reason>
- **Decided not to:** <ask / investigate / communicate ...> - <reason>
- **Superseded:** <X>, replaced by <Y>, because <Z>
- **Rejected:** <approach> - <reason>
- **Subject change:** YYYY-MM-DD - <from> -> <to>

## Communications

### <Recipient role> - DRAFT | SENT YYYY-MM-DD via <channel>

```text
<exact message text>
```

- **Known flaws:** <...> - correction pending | correction SENT YYYY-MM-DD

## Current state and continuation

- **Open questions:** <...>
- **Internal follow-ups:**
  - <action> - <owner> - Pending | Blocked - <blocker> | Done YYYY-MM-DD
- **External actions:**
  - <action> - <owner> - Pending | Blocked - <blocker> | Done YYYY-MM-DD
- **Next step:** <action>
  - **Prerequisites:** <...>
  - **Freshness checks:** <what to re-verify before acting>
- **Reusable snippets:**

  ```<language>
  <code or query>
  ```

  Execution status: <executed where, when, result | not run>. Limitations: <...>
````

## Status vocabulary

Use only these values, so statuses can be checked for consistency:

- **Conversation status** (Metadata): `Open`, `Waiting on <role>`, or `Closed YYYY-MM-DD - <outcome>`.
- **Message status** (Communications): `DRAFT` or `SENT YYYY-MM-DD via <channel>`.
- **Action status** (Current state and continuation): `Pending`, `Blocked - <blocker>`, or `Done YYYY-MM-DD`.

## Content rules

- Use standard Markdown without classification tags or a legend.
- Distinguish facts, reports, inferences, proposals, decisions, and completed actions in prose. Attribute evidence per claim, bullet, table, or clearly scoped section.
- Our own statements or agreement alone are not verification. Prepared code is not executed code; agreed communications remain DRAFT until sending is confirmed. Drafted questions have not yet been asked.
- **People, everywhere in the file, including quotes:**
  - Our side is "we". Where it matters who acted or decided, use a role (e.g. Project Lead) for people and the specific model name and version (e.g. Claude Opus 5.6) for the AI. If the model changed during the conversation, name the one that acted; if it is unknown, write "model unknown" rather than guess. Never write "I".
  - Everyone else: technical identifier (username, account key) or role; Participant when unknown.
  - No personal names, email addresses or gendered pronouns. In quotes, replace names with `[username]` or `[role]`.
- Summarize routine discussion. Preserve critical wording, errors, code, queries, IDs, numbers, dates, and final communications exactly, except credential redactions and name replacements.
- Never invent missing details. Mark relevant unknowns and open questions explicitly.
- Never include credential values. Describe their storage location instead.
- Prefer durable references. Retain essential original paths when necessary, labelled session-local, inaccessible, or last known location.
- Keep the file concise without sacrificing context needed to resume reliably. Remove repetition and condense closed history. Preserve important decisions, corrections, unresolved issues, and essential evidence; refer to another file only by its name, and only when that file has been saved or delivered; never use such a reference in place of a decision, a correction or the content of the next step.

## Save procedure

1. Read the complete current saved file; never rebuild it from recall or truncated output.
2. Merge external changes. Apply the precedence rules; ask only about material contradictions that remain unresolved. Use version checks or conditional writes where supported.
3. Make targeted edits, update Metadata, and retain relevant superseded decisions with what replaced them and why. When a decision supersedes earlier work, bring Status, open questions, actions and Next step into line with it in the same save; nothing there may contradict a recorded decision.
4. Verify valid UTF-8, nonempty content, Original request and Metadata, consistent statuses, and no credential values. Review credential-pattern matches; redact actual values only. Check for personal names, email addresses and gendered pronouns.
5. Persist under the same identity, without delivering the file. Deliver a download link or file only when the user asks ("checkpoint", "send the context file"), before a pause or handover, and once at the end of the work. On delivery, add one line stating what changed and the new coverage boundary.
6. If saving or delivery fails, state what failed and provide the complete sanitized Markdown. Never claim persistence that was not confirmed.