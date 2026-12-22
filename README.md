# yacc: Yet Another Context Checkpoint

I developed a severe form of FoCo (Fear of Compaction) while working with earlier frontier models. Then I developed this skill, initially built for Claude.

In long conversations, older messages get replaced by a summary, and details are lost. [`yacc`](SKILL.md) keeps those details in one Markdown file per conversation. The LLM reads the file again after compaction or when you come back to the work.

It can come in handy with LLMs that have a smaller context window, or when you need to pass on the context without sharing too much.

> [!WARNING]
> Read the file before you share it: it leaves out credentials, personal names and email addresses, but keeps IDs, code and messages.

**What it records**

- Your original request, quoted exactly
- Decisions and the reasons for them, including rejected and replaced approaches
- Corrections and test results
- Messages, exactly as sent or drafted
- Open questions, action owners and the next step
- The exact model that acted, where it matters

**When it runs**

- You type `/yacc` or say "checkpoint"
- The work is clearly long or spans several sessions
- At milestones, before pauses and after compaction
- In every new conversation, if you add a rule to your project instructions, such as "Use yacc in every conversation"

**Limits**

- It is a set of instructions, with no scripts or hooks, so updates depend on the LLM following them.
- If files last only for the session, keep the copy it gives you.
- It has nothing to do with the Yacc parser generator.

If you need to share more, use [`yet-another-handover`](https://github.com/funedoog/yet-another-handover).

## Install

**Claude Code:** clone the repo into your skills folder:

```bash
git clone https://github.com/funedoog/yet-another-context-checkpoint ~/.claude/skills/yacc
```

**Claude app:** zip the skill's folder and upload it as a custom skill in the settings.

## Authors

[funedoog](https://github.com/funedoog), with Claude Opus 5.6 as co-author.

## License

MIT-0. Use it however you like, no credit needed. Although, it’d be nice to get some.
