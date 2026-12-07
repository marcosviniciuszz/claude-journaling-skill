# claude-journaling-skill

🇧🇷 Quer ver em PT-BR? [Leia aqui](pt-BR/README.md).

A shared journal across your Claude Code sessions: each session writes down what it did in a single file, and every new session starts already knowing what the others did.

- One short entry per relevant thing (PR, deploy, env change, diagnosis, decision), never secrets.
- Two "hot" weeks (last week and this week) loaded into every session.
- Older weeks archived in `journal/`, read only with your approval so they don't overload the context.

No commands to memorize: install it once and Claude gets a fast memory of what was already done, so it never redoes or runs over someone else's work.

## How to use

Nothing to install or configure: just copy [PROMPT.md](PROMPT.md) and paste it into a Claude Code session. If Claude needs anything (like which folder to use), it asks you.

## How it works

<p align="center"><img src="assets/how-it-works.svg" alt="How it works" width="900"></p>

1. When a session finishes something relevant, it appends one line to `JOURNAL.md`.
2. Every new session opened in that folder (or any worktree inside it) loads `JOURNAL.md` automatically.
3. Every Sunday, weeks older than last week move to `journal/<sunday>.md`, one file per week, never overwritten.
4. Archived weeks stay out of the context. Claude only reads one after asking you first.
