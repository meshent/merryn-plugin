# Changelog

The `merryn` plugin's notable changes, newest first. The version is `plugins/merryn/.claude-plugin/plugin.json`'s.
This repository has no release train: each change that alters what the plugin does sets the next version there, in
the same pull request, and adds its entry here.

## 0.3.22: merge when ready
- A ready PR merges without the owner. The merryn skill's Step 4.4 makes merging on `MERGE` the default: ready means
  CI green with 0 skipped, the independent comment review ending `MERGE` on the PR's current head SHA and a clean
  merge-tree against the base, whoever authored the commits or opened the PR. A PR waits for the owner only when the
  run is `--no-merge`, the charter reserves merges, a decision in force says otherwise, a `DO NOT MERGE` needs a
  decision, or the git host actually refuses the merge (that refusal goes to the close-out batch verbatim).
- "A PR you authored" is gone from the wait-for-owner list, and the self-approval sentence is replaced: GitHub refuses
  an *approving review* from the PR's author, which is why reviews are comment reviews; it does not stop the author's
  account from merging. Every PR a session opens goes out under its owner's account, so the old wording held every PR.
- Step 1 merges a still-open PR whose structured `MERGE` is on its current head SHA (one a standalone run opened, say)
  instead of listing it for the owner. Step 6 lists only PRs a merge was refused on or that `--no-merge`, a reserving
  charter or decision holds, with the reason. New invariant: "Ready PRs merge without the owner. 'Waiting on the owner
  to merge' is a fault to report, not a state to leave."
- `/merryn:run` and `/merryn:feature` merge their own PR on `MERGE` (step d) and release `done` after the merge (a
  merge into `release` where a train publishes is landed; a publish still owed goes in the note and a follow-up item,
  never a `handoff`). `BLOCKED: … awaiting merge` is only for a PR that waits, no longer the usual ending. Feature's
  `unmerged` seams are landing work, not a person's decision. The instance contract's `open_change` row says the tool
  never merges and who merges follows the loop's rule, instead of "merging stays with people".
  `/merryn:landing` still never merges (the coordinator does, without the owner), and the review contract says what
  makes a PR ready and who merges it.

## 0.3.21: stand-ins, generic and self-reported
- The instance contract's *Stand-ins* names no model family (the served copy must name none), and tells every session
  to report its own model id and effort on `check_in`: the instance only knows what a session tells it, so a session
  that reports no model is never counted as a runner of the family it stands in for.

## 0.3.20: stand-ins (a comparable model takes routed work)
- The instance contract gains *Stand-ins*: when the catalogue says a family is comparable with another from an effort
  up (`list_models` → `standIns`, e.g. Gemini Neon from `high` for Opus), a rule or default naming the other family is
  yours at that effort. `/merryn:run` counts it when it derives its tiers from the policy, and run, lane, groom and
  feature no longer hand off a ticket `route_item` routes elsewhere when `decision.standIns` names your model at your
  effort. So an Antigravity agent on Gemini Neon at high pulls Opus-routed tickets instead of abandoning them.
  Instances from the release that adds stand-ins answer `standIns`; on an older one the list is absent and nothing
  changes.

## 0.3.19: owner titles and question options
- Every item filed and every question raised carries an `ownerTitle`: the short plain title the owner reads on the
  board (8 words or fewer, no item keys, no shouting, no emoji); `title` stays as precise as the work needs. A question
  offers `options` with exactly one `recommended: true`, or sets `needsPerson: true` with no options when only a
  person can check the answer. Instances from release 20261202-2 refuse anything else (`invalid-owner-title`,
  `invalid-question`). The instance contract gains *Filing for the owner*; the loop, run, groom, feature and lane
  skills pass `ownerTitle` wherever they file.

## 0.3.18: digest pages
- New `/merryn:digest` skill: rewrites a project's three digest pages (Executive summary, Project overview, Rulebook)
  at `outputs/<project>/digest/` from `get_digest_inputs` alone, with a word budget per page, the bundle's as-of line
  on line 2 and every cited decision key in backticks. Pages publish without review unless a person
  sent the last version back.
- The merryn skill dispatches an item labelled `merryn-digest` (filed by the refresh after the curation pass) to
  it. The instance contract lists `get_digest_inputs` (REST `GET /digest/inputs`), and the docs contract names the digest paths.
- A domain has a `current` header (a few lines, replaced each run) above its append-only `position` log, and an
  admin-written `owns` line. The loop, `/merryn:run` and `/merryn:groom` write `current` instead of rewriting the
  position; the digest's overview reads `owns` and `current` first.

## 0.3.17: the desk reports why a page waits
- `/merryn:answer` says that briefs and reports under `outputs/` publish as submitted, and that a `submit_doc` answer
  of `review` carries a note naming why it waits; the desk repeats that reason, does not retry (no tool moves a page in
  review to published), and never tells the owner that routine desk output always needs their Publish.

## 0.3.16: one holder per release train
- The merryn skill gains *Release trains*: each project has at most one active train with exactly one holder, and
  only the holder dispatches it (through `dispatch_train`, never the Actions page), cuts or writes its split, merges a
  train fix into `release` (declared first with `train_write`) or records its outcome. A session that wants the next
  release waits with `open_train {queue:true}` and talks to the holder with `train_message`. A failed run's blockers
  are items: claim one before fixing it. The Invariants repeat it, and `status` shows the active train.
- `/merryn:lane` never holds a train, and works a `train-blocker` item only under its own lease; `/merryn:landing`
  hands a change into a train's split to its holder rather than to the coordinator's merge.
- The instance contract lists the twelve train tools and states the invariant.
- New verb `/merryn release [label] [--queue|--check]` (qualified `/merryn:release`): the one command to start a
  release. It asks Merryn, then opens the train or answers who holds the one in progress. The workflow needs no
  repository secret: its run proves itself with the one-time dispatch token, and Merryn passes its own address.

## 0.3.15: atomic checkout
- The skills describe the instance's atomic checkout: of any number of sessions pulling or claiming one ticket at
  once exactly one gets it, and the rest get `lease-held`. A re-claim renews a lease only on proof (the same session
  label, or the `leaseToken` the claim returned); an unlabelled re-claim is refused. Every `lease-held` now means
  another session holds the ticket: stop, never work it. A coordinator's label handover to a sibling is unchanged.
  Needs an instance with the atomic checkout (Mira's `leaseToken`); on an older one the wording still holds.

## 0.3.14: assist answers go to Applied
- `/merryn answer --assist` records every row the owner approved with `reviewed:true`, so the answer is reviewed in
  the same write and lands in the desk's Applied tab. Before this, answers recorded by principle or as filed waited in
  Auto-answered for a board Accept the owner had in effect already given, and piled up there. On an instance whose
  `answer_question` has no `reviewed`, the run records without it and says those answers wait for Accept. Earlier
  approved answers are accepted with the instance's `review_question` only when the owner asks in the run.
- `--auto` never marks an answer reviewed: the owner reviews what the desk decided.

## 0.3.13: run and feature open their own PRs
- `/merryn:run` and `/merryn:feature`, whose output is code, now land it the way the loop's Step 4 does: merge the
  base into the branch (a merge commit) and rerun the full suites, open the PR into the base the charter's branch
  model names, get an independent comment review ending `MERGE` or `DO NOT MERGE` (two-round cap), and merge only
  when the charter or the owner in writing allows it, never a PR they authored. Their Invariants say "open a PR only
  from your own work branch into the base …; never merge a PR you authored" in place of "never open a PR".
- The normal end of a ticket with an open PR is `release blocked` "awaiting merge of <PR URL>" with the structured
  `landing`, so the session's next `pull_work` no longer re-takes the item it just finished. `handoff` stays only
  for work pushed with no PR yet; a merge conflict, or a reviewer that fails once the PR is open, also releases
  `blocked`, and a session that cannot dispatch a reviewer opens no PR. The loop's Step 1 puts a still-open PR it
  finds there in the close-out batch. The handoff lines gain `BLOCKED: <domain> — awaiting merge of <PR URLs>`.
- Unchanged: `/merryn:groom` and `/merryn:answer` never open a PR, and neither does a lane (the loop's brief and
  `/merryn:lane`), because the coordinator or the landing session lands its work; both now say so.

## 0.3.12: filing decisions in force or as candidates
- The owner's rule (2026-11-23): a connector creates a decision in force only after the owner confirms its exact
  text in the conversation; when nobody can be asked it files a candidate (`status:"todo"`) so work is not held up.
  The instance tool map (`_instance`) says so under "Filing a decision".
- A candidate's wording is corrected with `update_item` before it is accepted, and a reject names its successor in
  the same patch (`{status:"superseded", supersededBy}`). Needs a Mira instance from release 20261123.

## 0.3.11: accepting candidate decisions
- The owner's rule (2026-11-19): accepting a candidate decision is an answer. A connector the owner approved with
  the `answer` scope acts for them and accepts any candidate, whoever filed it; the instance records the owner as
  `approvedBy` and the connector as `approvedVia`. A token no person approved may propose and reject, never accept
  (`403 accept-needs-person`). Needs a Mira instance with the same rule; an older one answers `admin-accept-only`
  or `self-accept`, and the owner accepts on the board.
- `/merryn answer` lists the candidates waiting, asks the owner about each, and accepts or rejects on their word.
  `answer_question` never accepts a candidate; `--auto` never accepts one.
- `groom` says where and how the owner accepts, which refusal a caller gets, and what to do next.

## 0.3.9: fan-out
- **Fan-out mode** in the loop: `/merryn loop [project] --siblings N` (and the project's default, `fanOutSiblings` in
  `coordinator_status`) runs every lane and every landing as its own sibling session when the harness can spawn one
  (Claude Code on the web's `create_session`). The coordinator keeps only the desk, `coordinator_status`, spawning,
  merging on a structured `MERGE` verdict whose head SHA still matches, the banner and the close-out. It wakes on
  `subscribe_events` webhooks (with a receiver that can verify the instance's HMAC; a secret sealed to another
  service is not used) and a fallback timer, and never polls in short intervals. It takes the landing lease before
  spawning a landing and the merge lease before merging, honours `--no-merge`, and rescues a dead sibling by spawning
  a new lane on its pushed branch. Leases, the desk's escalation rules, the review gate and the branch, version,
  workflow and credential rules are unchanged.
- **New skills** `lane` (`/merryn:lane`: a sibling works one item, routes it, sends an escalation to the desk, and
  releases `handoff`; `--item` resumes a dead lane's item) and `landing`
  (`/merryn:landing`: a fresh sibling opens the PR, gets an independent review, runs at most two fix rounds and
  releases `blocked` awaiting merge with the structured `landing` object, or blocked on a merge conflict; it never
  merges). The instance serves them
  too (`get_skill lane | landing`).
- **Compact reads** in the loop's context budget: `get_domain`/`get_item` `fields`, `journal`, `events`;
  `list_items` `blockedReasonPrefix` and `fields`; "Items awaiting a merge" reads `coordinator_status` or the
  prefix filter instead of one `get_item` per blocked item.
- **The instance tool map** (`_instance`) documents `coordinator_status`, `subscribe_events`, `unsubscribe_events`,
  `check_in`, the `landing` release object, `externalSession` on `pull_work`, `claim` and `check_in`, and the new list
  row fields, each with its REST twin.

## 0.3.8
- Owner decisions go through the desk only, never inline; the close-out never pauses the loop.
