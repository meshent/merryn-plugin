---
name: release
description: "Start a Merryn project's release train, or be told one is in progress. Usage /merryn release [project] [label] [--queue] [--check] (qualified /merryn:release). Merryn holds the state across every session: it opens the train for you when none is active, and otherwise answers who holds it. --queue waits for the next train instead; --check only reports. The agent then drives the train as its holder."
---

`/merryn release [project] [label] [--queue] [--check]` is the one command that starts a release. Merryn holds the
state every session shares: each project has at most one active release train, and only its holder drives it. The
agent still runs the train (dispatch, fixes, proposal to the owner); Merryn only says who may.

With `--check`, only ask and report: do step 2's reading, end with `ALREADY HOLDING`, `REJECTED` or `CLEAR`, and stop;
open, queue, heartbeat or dispatch nothing, even when you hold the train.

1. **Bind.** Resolve the project and connector as the merryn skill's *Step 0* does. Use your session label (the one you
   pass to `claim` and `heartbeat`); without one, stop and say so: a train is held by a session.
2. **Ask Merryn, never guess.** `list_trains {active:true}` (the served `release` prompt also states it). Do not infer
   the state from branches, tags or workflow runs.
   - **Active and held by you** (the holder's session is yours): `ALREADY HOLDING — <key>`; carry on at step 4.
   - **Active and held by another session, or abandoned on the desk:** touch nothing of the release. With `--queue`,
     `open_train {label, session, queue:true}`, renew your place with `heartbeat_train` every 15 minutes, ask the
     holder with `train_message`, and end `QUEUED — position <n> behind <key>`. Otherwise end
     `REJECTED — <key> (<label>, <state>) in progress, held by <holder> since <openedAt>`, with its last run and open
     blockers. Never dispatch the workflow, cut or write its split, or merge a train fix while you do not hold it.
   - **None active:** step 3.
3. **Start it.** `open_train {label (default today's date, YYYY-MM-DD), session, repos, ref, split}`. Merryn answers
   the train (`STARTED — <key> held by <you>`), or `train-active` when another session opened one a moment before
   you: end `REJECTED` as above with the holder Merryn names.
4. **Drive it as its holder**, following the merryn skill's *Release trains*: `heartbeat_train` every 15 minutes;
   `dispatch_train {dryRun:true}` for the rehearsal (Merryn dispatches the workflow or answers its exact inputs and
   command, with a one-time token the run's first job presents; nothing to set up in the repository);
   `record_train_run` (each failure is one blocker item; claim one before fixing it); propose the release to the owner
   with the dry run's results (a live run needs their `approve_train` on exactly the heads it ships, and every
   prerequisite checked off); `train_message` for the queue; `close_train` when deployed or given up, which hands the
   next train to the first session in the queue.

End with exactly one of `STARTED`, `ALREADY HOLDING`, `QUEUED`, `REJECTED` or `CLEAR`, as above. Nothing here relaxes
the merryn skill's *Invariants*.
