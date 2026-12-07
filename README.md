# claude-journaling-skill

A shared journal across your Claude Code sessions: each session writes down what it did in a single file, and every new session starts already knowing what the others did.

- One short entry per relevant thing (PR, deploy, env change, diagnosis, decision), never secrets.
- Two "hot" weeks (last week and this week) loaded into every session.
- Older weeks archived in `journal/`, read only with your approval so they don't overload the context.

No commands to memorize: install it once and Claude gets a fast memory of what was already done, so it never redoes or runs over someone else's work.

## How to use

Copy [PROMPT.md](PROMPT.md) and paste it into a Claude Code session. It asks for the folder and anything else it needs, then installs everything.

## How it works

```mermaid
flowchart LR
    S1[Session A] -- writes an entry --> J[(JOURNAL.md<br/>last week + this week)]
    S2[Session B] -- writes an entry --> J
    J -- loaded at start --> N[New session]
    J -- every Sunday,<br/>older weeks --> A[(journal/<br/>archived weeks)]
    A -. only with your approval .-> N
```

1. When a session finishes something relevant, it appends one line to `JOURNAL.md`.
2. Every new session opened in that folder (or any worktree inside it) loads `JOURNAL.md` automatically.
3. Every Sunday, weeks older than last week move to `journal/<sunday>.md`, one file per week, never overwritten.
4. Archived weeks stay out of the context. Claude only reads one after asking you first.

---

🇧🇷 Quer ver em PT-BR? [Leia aqui](pt-BR/README.md).
