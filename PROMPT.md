I want to install a shared journal across my Claude Code sessions. Every session opened in a folder writes down what it did in a single file, which is loaded automatically into every new session, so each one knows what the others already did.

## Before creating anything, ask me (all at once)

1. **Folder:** which folder will hold the journal? Usually the parent folder of my repositories (e.g. `~/projects`). Sessions opened in it, or in any subfolder/worktree inside it, will use the journal.
2. **Language** of the entries (default: the language of this conversation).
3. **Hot weeks:** how many weeks stay in the journal loaded into every session (default: 2, last week and this week).
4. **What to log:** suggest the default below and ask whether I want to change anything.

If the folder already has a `CLAUDE.md`, don't overwrite it: append the journal section at the end. If `JOURNAL.md` or `journal/` already exist, tell me before touching them.

## What to create

Replace `<FOLDER>` with the absolute path, `<SUNDAY>` with the Sunday that starts the oldest hot week (with 2 weeks: the most recent Sunday, or today if it is Sunday, minus 7 days), and adapt the texts to the chosen language and number of weeks.

### `<FOLDER>/JOURNAL.md`

```markdown
# Session journal

Week since: <SUNDAY>

```

### `<FOLDER>/journal/`

Empty folder, for the archived weeks.

### `<FOLDER>/CLAUDE.md` (journal section)

```markdown
## Shared session journal
The `JOURNAL.md` file (in this folder) is the journal of Claude's sessions. It is loaded below in every session — use it to know what other sessions already did.

Rules:
- When you finish something relevant (PR opened, deploy, env/secret change, diagnosis concluded, decision made), append **one short entry** at the end of `<FOLDER>/JOURNAL.md` (absolute path, even when working in a worktree).
- Format: `- **YYYY-MM-DD HH:MM** · <repo/area> · <what was done, 1–2 lines> · <PR/ticket link if any>`
- No secrets, tokens or env values in the journal. No long texts.
- Never delete other sessions' entries.

Weekly archive (every Sunday):
- `JOURNAL.md` keeps two "hot" weeks: last week and this week. The header has `Week since: YYYY-MM-DD`, the Sunday that starts last week.
- Before writing, compute the Sunday that starts last week (the most recent Sunday, or today if it is Sunday, minus 7 days). If the header is earlier than that, move the entries older than that date to `<FOLDER>/journal/<Sunday of the entry's week>.md` (one file per week, with header `Week since: <that Sunday>`; if it already exists, append at the end) and update the `JOURNAL.md` header to the new date. Never overwrite or delete a file in `journal/`.

Old weeks (`journal/`):
- They are not loaded into sessions, to save context. Do not read or search anything in `journal/` on your own.
- If this week's journal is not enough and an old week could help, ask first ("can I look at the journal for the week of Nov 23?") and only read it after the user says yes, and only the approved week(s).
- If the user explicitly asks to look at the history, you can read it directly.

@JOURNAL.md
```

The `@JOURNAL.md` line must stay at the end of `CLAUDE.md`: it is what makes Claude Code load the journal into every session.

## At the end

Show me what was created and remind me that the rules apply from the next session opened in the folder.
