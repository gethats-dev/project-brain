# project-brain

A small folder of plain Markdown that gives your AI coding tool a memory of your project. It works with Claude Code, Codex, Cursor and any tool that reads AGENTS.md, and it moves with you when you switch tools, because it lives in your repo.

This is the format Hats uses. You don't need Hats to use it. Copy the folder, add the lines below, and you're set.

## The folder

```
project-brain/
  rules.md        what the AI must always or never do in this project
  now.md          where things stand, rewritten at the end of each session
  lessons.md      dead ends and things learned the hard way, with the reason
  decisions/      one small file per decision, with the why next to it
```

Keep rules.md and now.md short. They're read at the start of every session, so every line costs attention. Everything else is looked up when it's needed.

## Point your tools at it

Add this to the top of CLAUDE.md (Claude Code):

```
## Project brain
Read these at the start of every session:
@project-brain/rules.md
@project-brain/now.md
Decisions are in project-brain/decisions/ (only status: current ones apply), lessons in project-brain/lessons.md.
Before you finish, rewrite project-brain/now.md with what's done, what's next and anything to watch out for.
When we decide something, add a file to project-brain/decisions/. When something fails for a reason worth remembering, add it to project-brain/lessons.md.
Never put keys or passwords in these files.
```

Add the same lines to AGENTS.md (Codex and other tools), listing the two files as plain paths instead of @ imports:

```
- project-brain/rules.md
- project-brain/now.md
```

For Cursor, put the AGENTS.md text in .cursor/rules/project-brain.mdc with `alwaysApply: true` in its header.

## Why decisions and lessons matter most

When you start fresh in a new tool, the AI re-derives the same decisions and suggests approaches you already tried and rejected, because the reason was buried in an old chat. A decision with its why, and a lesson that says tried this, failed because that, is what stops it.

## Keeping it current

The hard part is upkeep. [Hats](https://gethats.dev) is a free Mac and Windows app that sets this folder up per project, brings in your old Claude sessions and notes, writes now.md at the end of each session, strips out keys, and flags notes that go stale. But the folder is plain Markdown either way.

## License

MIT
