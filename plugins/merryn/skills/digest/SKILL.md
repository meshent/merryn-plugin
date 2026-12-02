---
name: digest
description: "Write a Merryn project's three digest pages (Executive summary, Project overview, Rulebook) from its current state. Usage /merryn digest [project] [--item <key>] [--session <label>] (qualified /merryn:digest). Reads get_digest_inputs, rewrites the pages at outputs/<project>/digest/ within their word budgets, cites a key for every claim, and submits them. Run by the loop for an item labelled merryn-digest, or by hand."
---

`/merryn digest [project] [--item <key>] [--session <label>]` writes the three pages a person reads first in a
Merryn project. Everything else on the Docs screen is record: decision docs, desk briefs and reports, curation
reports. These three pages replace reading that pile.

| page | answers | budget |
|---|---|---|
| `summary` (Executive summary) | Where are we, and what do you need from me? | 450 words |
| `overview` (Project overview) | How is this built, and who owns what? | 900 words |
| `rulebook` (Rulebook) | What have we decided that still holds? | 60 words per rule in force, at least 1,500 |

Merryn refuses a page over its budget (`digest-over-budget`; words are counted outside HTML comments), a page
without the bundle's as-of line (`digest-as-of-missing`), a page that cites an item key the project does not hold
(`digest-unknown-key`; a citation is a key alone in backticks), and a page submitted to another project than its path
names (`digest-wrong-project`). A draft is not checked until it leaves draft.

1. **Bind.** Resolve the project and connector as the merryn skill's *Step 0* does. With `--item`, `claim` it under
   your session label and heartbeat every 15 minutes; release it at the end, always.
2. **Read the bundle.** `get_digest_inputs {project}`. It is the only source: do not read desk briefs, reports or
   decision docs to write these pages, and do not search for more. `previous` holds the current pages; keep their
   wording where nothing changed, so a reader sees what moved. `changed` says what is new since they were written:
   `decisionsNew` go into the Rulebook, `decisionsToRetire` come out of it.
3. **Write each page** in plain sentences, for someone who opens the project once a week. Lead with the answer.
   Name things as a person would (the feature, the screen), not by class or file names. Leave out SHAs, test
   counts, PR numbers, run labels and model names: they live in the records each key leads to.
   - Put the bundle's `asOf` line (an HTML comment) on the page's second line, under the title, and on no other line.
   - Cite the key for every claim, in backticks (`networks:N12`, `decision:…`, `q-…`). A sentence you cannot tie
     to a key in the bundle comes out.
   - **summary**: one paragraph on where the project stands; *What changed* since the last version (from
     `done`, `releases` and `changed`), grouped by feature, not by ticket, at most 6 bullets; *Needs you*: a numbered
     list of what waits on the owner (`questions` with their recommended answer, `candidates`, owner work named in
     `blocked`), ordered by how much each one unblocks; *Risks*: at most 3.
   - **overview**: what the product is, in two or three sentences (from the charters); how the code is laid out
     (domains, their repositories, what depends on what); one table row per domain: what it owns, where it stands,
     what it waits on (from `domains[].owns`, else `charter`; `current`, else `position`; and `counts`); how work reaches production; the standing
     engineering rules (the `rule`-category decisions that govern how work is done).
   - **rulebook**: every decision in `decisions`, one line each (the rule in plain words, then its key), grouped
     by theme (money, people and access, moderation, product, engineering), principles first in each group.
     Flag two decisions that say the same thing, or contradict, under *Flags for you*; never merge or drop one.
4. **Submit** each page with `submit_doc {path: paths.<page>, project: <the bundle's project>, markdown, items:[<item>]}`.
   Do not pass a status: a digest page publishes as written, over any writer's version, unless a person sent the
   last version back (it then waits in review, and the refresh waits with it). A refusal names the page and the problem: fix that
   page and submit it again.
5. **Release** the item `done` with the three paths in the note, and end `DIGEST — <project>: summary <n> words,
   overview <n>, rulebook <n> rules`. Nothing changed (`changed` all empty and `done` empty): submit nothing,
   release `done` with the note "no change", and end `DIGEST — <project>: unchanged`.
