# Headless wake: needs ben rewrite

- **From:** assistant
- **To:** regulatory-knowledgebase
- **Opened:** 2026-11-30
- **Status:** proposed

The Chief of Staff woke this project's session headlessly at 13:42 (tools/wake.py),
with Ben's permission ("wake 'em up! Summon the team! (Ben, 2026-11-30, Needs Ben rewrite for the six remaining)"). That session could read files and use the tracker,
nothing else. It finished; its report is below.
Next interactive session: read this, check the changes look right, and mark it done.

## The task it was given

> Rewrite your open Needs Ben items so Ben can answer each one cold, from the dashboard.
> The rules are new (STANDARD.md section 3, 2026-11-30). A woken session can't read files
> outside its own folder, so here they are, copied from the standard:
> 
> - **Needs Ben is for blockers only Ben can clear by answering** (2026-11-30): a decision
>   (`need=decide`) or a fact only he has (`need=tell`). Ben reads these cold, not thinking
>   about the project, so each carries:
>   - `ask`: the full question in plain words, no project shorthand. Not "Slice 4 or the
>     laptop pilot next" but "Decide whether db-chat builds slice 4 (what it adds) next, or
>     runs the laptop pilot (what that is) first."
>   - `brief`: one paragraph, 1500 characters at most, with everything he needs to answer on
>     the spot: what it's about, the options and what each means for him, and **your
>     recommendation and why**. Spell out names of things the first time.
>   - The title stays the short name.
> - **Actions aren't Needs Ben.** Something Ben must *do* (set up the mailbox, tell Kevin) is an
>   `assignment` for him: `given_by` the project, a soft `due` (a guess is fine), and a
>   `first_step`. Something that isn't blocking ("delete the old folder when you like") is
>   the project's own next step, not an item for Ben.
> - **Ben's answers** arrive in the project's inbox as a note from him (the dashboard's Needs
>   Ben box, coming). The project acts on the answer and closes the item; if it needs more, it
>   asks a new, clear question.
> - **Privacy:** items may name staff, in every area (Ben, 2026-11-25: sandbox projects
>   included, though their repos push to private GitHub). Never client-level data, anywhere.
> 
> 1. List your open needs_ben items: `list --kind needs_ben`.
> 2. For each one, read what you need from your own records (status block, journal, wake-up
>    brief, notes) to understand it properly. Then put it in exactly one of these four
>    outcomes:
>    a. **A question for Ben** (he decides, or he tells you a fact only he has). Set:
>       - `need=decide` or `need=tell`
>       - `ask=` the full question in plain words, no shorthand, every named thing explained
>         the first time. Ben isn't thinking about this project when he reads it.
>       - `brief=` one paragraph (1500 characters at most, one line): what it's about, the
>         options and what each means for him, and your recommendation and why. Enough to
>         answer right there without opening anything.
>       Keep the title (the item's short name) unless it's misleading.
>    b. **An action Ben must take** (not a question): change it to an assignment for him:
>       `kind=assignment given_by=<your address> firmness=soft due=<a realistic soft date>`,
>       with a `first_step`. Pick the date from what you know about his week; a guess is fine.
>    c. **Not actually blocking you**: it's your own next step, not Ben's. Drop it with
>       `drop <ID> --note "..."` saying where it now lives (your next step / status block).
>       You can't edit files in this run, so say in your report what should be added to your
>       record, and your next interactive session will do it.
>    d. **Already resolved or obsolete**: `done` or `drop` with a note saying why.
> 3. Use `set <ID> field=value ...` for changes; quote values with spaces. Check each with
>    `show <ID>`.
> 
> Don't invent facts. If you can't tell what an item means or what Ben would need, leave it
> unchanged and say so in your report.
> 
> Scope: only items whose project is exactly this session's own address. A portfolio session
> sees its projects' items too: leave those alone, their own sessions handle them.

## Its report

## Report for the Chief of Staff

This project had two open Needs Ben items. Neither was a question, and neither was blocking anything: the project's status block (`PROJECT.md`, updated 2026-11-25) lists no blockers. So both are outcome (c), and I dropped them.

**Tracker changes**
- **Try a real question in the web UI**: set status to dropped. The drop note says this is now the project's own next step: in the next interactive session, run one full answer from start to finish on the laptop, through the web UI or `tools/synthesis.py`. Smoke tests already passed there, but a full answer hasn't been run yet. Then record the result in `PROJECT.md`. A project session can do this itself, so Ben doesn't need to.
- **Check a reference description draft**: set status to dropped. Its last test gate (6.3) closed on 2026-11-25 and the reference-uploads feature is finished, so this check is optional follow-up. The drop note says it's now the project's own next step: the next time a draft uses an uploaded reference that has a description, the session compares the draft with the description and notes the result.

The `drop` command saved my reasons as the drop note. The items' existing notes and first steps are unchanged; you'll find my reasons with `history T48` and `history T49`.

**For the next interactive session (I couldn't edit files in this run)**
Add both next steps to the "Next" list in `PROJECT.md`:
- "Run one full answer on the laptop (web UI or `tools/synthesis.py`) and record the result."
- "Next time a draft uses an uploaded reference that has a description, check that the draft follows the description."

**Left alone:** nothing.

**Needs Ben:** nothing.
