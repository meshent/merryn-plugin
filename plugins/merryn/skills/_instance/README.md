# The instance — every tool a Merryn instance serves, and its REST twin

A Merryn instance serves one tenant (an organization), which may hold several projects. It exposes the same services twice: an MCP server at `POST /mcp`
(JSON-RPC 2.0 over streamable HTTP, plain JSON responses) and a REST API under `/api/v1`. Both take the same
bearer token (`Authorization: Bearer mk_…`), the same scopes and the same rate limit, so a skill may use either
and get the same behaviour. `GET /api/openapi.json` is the REST schema.

**Scopes.** `read` sees; `work` pulls, claims, writes items and submits docs; `answer` answers and reopens
the desk's questions and records the principles the owner approves there, in the token's own project (it can be
bound to one); `admin` implies it and also changes charters. Admin comes in two reaches: on a token bound
to no project it is **instance admin**; on a token bound to a project it is **project admin**, which administers that
project only (its charters, policies, templates, skills, runners and dispatch secrets, import, the knowledge reindex,
import and listing of its own entries, and the link sweep over its own items) and answers `403 instance-admin-only` on the routes that act on the whole instance: minting,
listing and revoking tokens, the connector allowlist, the model catalog, integrations, creating or editing projects,
the tenant-wide escalation policy and the mirror run. `tools/list` only shows the tools
your token's scopes allow; a call without the scope answers `forbidden`.

**Project-bound tokens and links.** A token bound to one project links only inside it: a `parent`, `dependsOn` or
`blocks` key it adds (`create_item`, `update_item`, `bulk_update`, clone) must name an existing item in its project, and
another project's key answers exactly like a key that does not exist (400 `unknown-item`; `unknown-feature` for a
parent); a released question's `blocks` drops such keys. Links already stored (made by an instance-wide token) are not
re-judged by an edit that leaves them alone, but acting on them stays inside the project: answering or re-opening a
question never unblocks, re-blocks or notes another project's item (each reads `not-found`, like a missing key, and
items elsewhere that link the question are not listed); convert judges the parent again as the token sees it; the
sub-task depth check counts only the project's own children. An instance-wide token links and acts across projects as
before.

**Binding.** Each device registers the instance as a user-scope MCP server (the plugin README shows how; the
server name is whatever the device chose, `merryn-<tenant>` by convention). Without MCP, call the REST route below
at the same host, piping the header to curl on stdin rather than putting it on the command line:
`printf 'Authorization: Bearer %s\n' "$<VARIABLE>" | curl -sS -H @- "https://<instance-host>/api/v1/..."`
(`printf` is a shell built-in, so the token is in no process's arguments; a request body goes in a file,
`-d @<file> -H 'Content-Type: application/json'`, because stdin carries the header; process substitution, `-H @<(…)`, fails in Git Bash on
Windows). If that fails, stop rather than put the header on the command line; never use `-v` or `--trace`,
which print it. Never print a token.

**Projects.** An instance may host several projects (an organization's products), each owning its domains,
board view and docs mirror target. `list_projects` (REST `GET /projects`) lists them, the home project first.
`pull_work`, `list_items`, `list_domains`, `list_active`, `list_open_questions` and `submit_doc` take a
`project` argument (REST: a `project` query parameter on `/items`, `/domains`, `/work/active`; a field on the
pull and doc bodies); a lane serving one project always passes it. An unknown project is an error, never an
empty list. An instance that does not serve `list_projects`, or lists none, hosts one project: pass no
`project` there.

## Choosing the connector

A session can have several Merryn connectors attached, one per instance or per project-bound token. Claude Code
registrations are usually named `merryn-<tenant>`; claude.ai connectors look like `Merryn_<Project>`, so their
tools are `mcp__Merryn_<Project>__*`. A connector is a Merryn one when its tools include `pull_work` and
`list_open_questions`. Every skill in this plugin resolves the connector the same way, before its first call:

1. **Named:** the `[project]` word or `--server <name>` the person typed. Match it case-insensitively against
   each connector's name with any `merryn`/`Merryn_` prefix and `-`/`_` removed, and against the project its
   instructions name ("This token works in project '<id>' only"). If nothing matches, list the connected ones
   and stop.
2. **Only one:** exactly one Merryn connector is attached, so use it.
3. **Inferred:** exactly one connector matches the session's repository name or the Claude project's name.
4. **Ask:** otherwise, ask which project, offering the connected ones by name. Call nothing until they answer.
   Never fall back to a default name.

A connector bound to one project is that project: pass no `--project`. An instance-wide connector serving several
projects still takes `--project <id>` (or the `[project]` word, which then names the project inside it).

## The tool map

One line each: what it does · scope · REST twin (relative to `/api/v1`).

### Session
| tool | purpose | scope | REST |
|---|---|---|---|
| `initialize` (MCP method, not a tool) | handshake; its `instructions` carry the working loop, which wins over any skill text; a client whose `capabilities` advertise `create_session` (or `sibling-sessions`) is also told about the fan-out mode | any valid token | none (`GET /me`, read scope, says who the token is) |
| `check_in` | tell the instance about this session (harness, model, effort, device, cwd, repo, `canDispatch`); `externalSession` records the harness's own session id beside a lane label; `canDispatch` containing `sibling-sessions` (or `create_session`) adds the fan-out guidance and `fanOut:true` to the answer | work | `POST /sessions/check-in` |

### Fan-out (a coordinator running siblings)
| tool | purpose | scope | REST |
|---|---|---|---|
| `coordinator_status` | the coordinator's per-wake digest, compact rows only: `leases` {key, session, externalSession, branch, heartbeatAt, expiresAt}; `handoffs` awaiting landing (todo, `resumeFrom` set, no lease) {key, repo, resumeFrom}; `awaitingMerge` {key, prUrl, verdict, headSha, tests passed/failed/skipped}; `questions` {open, escalated keys}; `pullable` per domain (the `pull_work` rule, read-only, before repo and file-scope checks); `fanOutSiblings` (the project's default). Each list is `{count, rows (at most 20), more}`; about 300 open items fit in under 4 KB | read | `GET /coordinator/status?project=…` |
| `subscribe_events` | push instead of poll: POST a signed JSON event to `url` (https, a host that resolves only to public addresses, checked at connect; no redirects followed) for `kinds` lease-released, lease-expired, question-answered, change-merged in the project (a change linking several projects reaches each, naming only its own keys); `X-Merryn-Signature: sha256=hex(HMAC-SHA256(secret, X-Merryn-Timestamp + "." + body))` and `X-Hub-Signature-256: sha256=hex(HMAC-SHA256(secret, body))`; `sealedSecret` is the HMAC key as given (16-4096 characters, never echoed; a secret sealed to another service will not verify), else the answer carries a generated one once; `ttlHours` default 24, max 168; at most 20 per project; delivered at least once, best effort (two attempts) | work | `POST /events/subscriptions` |
| `unsubscribe_events` | remove a subscription by `id` (yours, or any with admin); another project's or principal's id reads `not-found` | work | `DELETE /events/subscriptions/{id}?project=…` |

### Domains (the project's charters)
| tool | purpose | scope | REST |
|---|---|---|---|
| `list_projects` | the projects on this instance, home first, with each one's domain ids | read | `GET /projects` |
| `list_domains` | every domain with its project, `owns` line, `current` header, position log and repo policy (`project` narrows it) | read | `GET /domains` |
| `get_domain` | one domain: the binding charter, `owns` line, `current` header, position log, repo policy, counts, recent journal, ETag. Compact: `fields` (domain fields such as `charter`, `position`, `repoPolicy`, `files`, `loop`, `review`, or `counts`, `notes`, `journal`; `id` and `etag` always, unknown names come back in `unknownFields`) and `journal` (lines, 0-50, default 8); with neither, the full answer as before | read | `GET /domains/{id}?fields=…&journal=N` |
| `update_domain` | patch a domain with its ETag; lanes may change current (a few lines on where the domain stands, replaced each run), position (the log below it), flags, lastActivity; every other field (title, repo, repos, charter, charterSummary, owns (one line: what the domain owns), repoPolicy, queues) needs admin | work (admin for other fields) | `PATCH /domains/{id}` with `If-Match` |

### Items (tickets, features, questions, requests, notes, decisions)
| tool | purpose | scope | REST |
|---|---|---|---|
| `list_items` | filtered list (domain, kind, status, tier, repo, q, `blockedReasonPrefix`, limit, default 100); each row is key, domain, kind, status, tier, priority, repo, release, title, the live lease holder (`leased`) and `updatedAt`, plus, when set, `leaseSession`, `externalSession`, `blockedReason` and `resumeFrom` (cut to 240 characters) and the structured `landing`; `q` matches key, title, body and `blockedReason`; `fields` keeps only the named row keys (`key` always); body, acceptance criteria, `blocks`, `dependsOn` and links are omitted (`get_item` each, or use the REST twin) | read | `GET /items?…` (adds owner and leased filters, returns full items, default limit 1000; `blockedReasonPrefix` too, and `fields=…` returns the compact rows instead) |
| `get_item` | one item: body, acceptance criteria, links, the structured `landing` when one was recorded, ETag and its last 20 events (`get_history` has them all). Compact: `fields` (item fields to keep; `id` and `etag` always; `events` by name) and `events` (0-20, default 20) | read | `GET /items/{key}?fields=…&events=N` (events: `GET /items/{key}/events`) |
| `create_item` | create a task, feature, question, request, note or decision (a decision created with no `status` is in force, `done`: only after the owner confirmed its text in this conversation; when nobody can be asked, file a candidate with `status:"todo"`; see "Filing a decision" below); also takes `parent`, `labels`, `release`, `dueDate`, `storyPoints`, `assignee` (+`assigneeSoft`), `watchers` and `template` (below) | work | `POST /items` |
| `update_item` | patch fields with the item's ETag (412 when stale); status never becomes in-progress this way; labels, dueDate (yyyy-MM-dd), storyPoints (0-100) and watchers too, never the assignee (use `assign_item`) | work | `PATCH /items/{key}` with `If-Match` |

### Authoring and assignment (tickets)
| tool | purpose | scope | REST |
|---|---|---|---|
| `draft_item` | describe it: free text, a pasted tracker row (header and row) or a tracker issue as JSON becomes a `create_item` draft for you to check; only keys in dependency phrases (depends on, blocked by, requires, after) become `dependsOn`, other keys come back as `related`; nothing is created | work | `POST /items/draft` |
| `assign_item` | assign a ticket (intent, separate from the checkout): `me`, `next-free-agent`, a principal, or `none` to unassign; `soft` makes it a preference; an optional `reason`; each change appends an `assigned` event. `pull_work` offers you your own assigned tickets first and skips one hard-assigned to someone else | work | `POST /items/{key}/assign` |
| `comment` | a Markdown comment on the ticket's timeline (a `comment` event); @mentions resolve to principals the caller can see, item keys are recorded as links | work | `POST /items/{key}/comments` |
| `bulk_update` | status, priority, tier, assignee, release, labels (add/remove) and dependsOn (add/remove) on up to 200 tickets, each written with the ETag you read; a stale ETag fails only that ticket and is reported; one event per ticket names the batch | work | `POST /items/bulk` |
| `import_items` | import another tracker's export into one domain (`format`: jira-json, jira-csv, ado-csv, planner-xlsx as base64, merryn-json); `dryRun` (the default) returns the field mapping and what would be created; source keys are kept as the external reference, so a re-import skips them | work | `POST /items/import` |
| `list_my_work` | the caller's assigned, checked-out, watched and @mentioned tickets (`project` narrows it) | read | `GET /my-work` |

`create_item`'s `template` names a kind (task, feature, question, request, note): every field the call leaves out
(body, acceptanceCriteria, tier, priority, labels, a question's options, a request's level) comes from the project's
template for that kind, and the kind defaults to it; a field the call names wins, even when empty. A project with no
saved templates uses generic defaults. The templates themselves are REST only: `GET /templates` (read) and
`PATCH /templates` with `If-Match` (admin; a kind set to null returns to its default).

### Checkout (leases)
| tool | purpose | scope | REST |
|---|---|---|---|
| `pull_work` | select the next eligible item and claim it in one step; `pulled:false` lists why candidates were skipped; `externalSession` (the harness's own session id) is recorded on the lease | work | `POST /work/pull` |
| `claim` | take one named item; one live lease per session label (per token without a label); `externalSession` is recorded on the lease (informational: never part of the holder check) | work | `POST /items/{key}/claim` |
| `heartbeat` | extend your lease by its original TTL; every 15 minutes; `not-holder` means someone else holds it now: stop; `no-lease` means yours lapsed or was released: `claim` again at once unless `get_item` shows someone else released it | work | `POST /items/{key}/heartbeat?session=<label>` (the label is a query parameter) |
| `release` | end the lease: `done` (+commits), `blocked` (+question), `handoff` (+resumeFrom), `abandon`; a landing passes `landing` {prUrl, headSha, baseSha, verdict `MERGE` or `DO_NOT_MERGE`, reviewUrl, tests {passed, failed, skipped}}, stored on the item beside the free-text note (400 `invalid-landing` names what is wrong) | work | `POST /items/{key}/release` |
| `list_active` | every live lease: holder, session, `externalSession`, branch, since when (filter by repo, domain) | read | `GET /work/active` |

### Release trains (one holder per train)
**The invariant.** Each project has at most one active release train, and every train has exactly one holder (a
principal and a session label). Only the holder dispatches the train, cuts or writes its split, merges a train fix into
`release`, or records its outcome; a fix to a train blocker is an ordinary item under the train, so at most one session
claims it. Everyone else is refused with the holder named, and the attempt is recorded on the train (`violations`). A
lapsed train lease sends the train to the desk (`abandoned`, a question for the owner), never to another session.
Only the holder or a person (a board session, or a connector a person approved, with the answer scope) transfers or
closes a train; only a person approves a run or checks off a prerequisite.

| Tool | What it does | Scope | REST twin |
|---|---|---|---|
| `open_train` | take the project's train slot: `label`, `session` (required), `repos` [{repo, ref?, headSha?}], `ref` (default `release`), `split`; 409 `train-active` names the holder; `queue:true` waits in line instead (202 `queued`, your position): when the train closes, the first live entry holds the next one | work | `POST /trains` |
| `get_train` | one train by `key` (or the project's active one): holder, state (planning, dry-running, blocked, awaiting-owner, live, deployed, failed, abandoned), split and refs, runs, blockers, prerequisites, approvals, declared writes, violations, queue, messages | read | `GET /trains/{key}` |
| `list_trains` | the project's trains, newest first, compact (`active:true`: only the active one) | read | `GET /trains?active=true` |
| `heartbeat_train` | the holder renews the train lease (4 h), or a queued session its place; every 15 minutes | work | `POST /trains/{key}/heartbeat?session=<label>` |
| `transfer_train` | hand the train to `toSession` (holder or person); restores an abandoned train's state | work | `POST /trains/{key}/transfer` |
| `dispatch_train` | the holder dispatches the train workflow (`dryRun` default true, `heads` {repo: sha} required live, `split`, `override` reason over open blockers); refused with `blockers-open`, `prerequisites-pending`, `approval-required` or `approval-void` (a head moved); answers the run's inputs (including `merryn-api`, this instance's address) and a one-time token; the workflow's first job presents it to `POST /train-runs/{key}/verify` and its last reports to `POST /train-runs/{key}/report`, both without a bearer token, so the repository keeps no Merryn secret or setting | work | `POST /trains/{key}/dispatch` |
| `record_train_run` | the run's `conclusion` and `failures` [{repo, project, code} or {repo, test}]; each failure is a blocker item deduplicated by signature (`repo|project|code`, `repo|test:<class>`) | work (or the run's token) | `POST /trains/{key}/runs` |
| `approve_train` | the owner's approval of a `dry` or `live` run on exactly `split` and `heads` | answer, a person | `POST /trains/{key}/approve` |
| `train_prerequisite` | the owner's checklist: `add` (holder or person), `check` / `uncheck` (a person only) | work | `POST /trains/{key}/prerequisites` |
| `train_message` | a message on the train to `holder`, `queue`, `all` or a session label | work | `POST /trains/{key}/messages` |
| `train_write` | the holder declares a change into the split (or a `trainFix` into `release`) before merging it; the GitHub check (`POST /trains/check-write`) passes only declared changes | work | `POST /trains/write` |
| `close_train` | `deployed`, `failed` or `abandoned` (holder or person); frees the slot and promotes the queue | work | `POST /trains/{key}/close` |

`list_active` and the loop's start show the active train and its holder (`trains`). The `release` prompt (`/merryn
release` with the plugin) is the one command to start a release: it opens the train when none is active, and otherwise
answers who holds it (`queue=true` waits; `check=true` only reports). A train is never pulled, claimed,
patched or released like an item; its blockers are.

### The desk (questions and decisions)
| tool | purpose | scope | REST |
|---|---|---|---|
| `list_open_questions` | every open question with what each one holds (unbounded) | read | `GET /items?kind=question&status=todo` (full items, default limit 1000, `limit` up to 5000) |
| `answer_question` | record an answer with provenance; returns the items it held to todo; `reviewed:true` records the owner's approval in the same write (refused `review-needs-person` for a token no person approved) | answer (admin implies it) | `POST /items/{key}/answer` |
| `review_question` | accept a desk answer (by principle, rule or as filed) so it moves to Applied; optional `etag` refuses one changed since read (412) | admin, or answer through a person or a token a person approved | `POST /items/{key}/review` |
| `reopen_question` | the veto: archive the answer, return the question to the desk, hold its items again | answer (admin implies it) | `POST /items/{key}/reopen` |
| `desk_evaluate` | deterministic signals for one question: escalation categories hit, candidate decisions, similar and duplicate questions; decides nothing | read | `GET /desk/evaluate/{key}` |
| `get_escalation_policy` | the categories that always go to a person (tenant default overlaid by the domain's) | read | `GET /escalation-policy`, `GET /domains/{id}/escalation-policy` |
| `get_decision` | one decision or answered question, its citations and its supersededBy chain | read | `GET /decisions/{key}` |
| `list_decisions` | decisions and answered questions (domain, category, since, q) | read | `GET /decisions` |

**Filing a decision: in force or a candidate.** A connector can do both, and which one depends on whether the
owner is there to confirm it (the owner's rule of 2026-11-23):
- **The owner is in the conversation:** show them the decision's exact title and statement and ask. Only on their
  yes, create it in force: `create_item {domain, kind:"decision", category, title, statement}` with no `status`
  (it defaults to `done`). Through a connector the owner approved, the instance records the owner as `approvedBy`
  and the connector as `approvedVia`, and it cannot tell whether they saw the text. Never create one in force
  that the owner did not confirm in this conversation.
- **Nobody can be asked** (an unattended run, a lane, a blocked item): file a **candidate** with `status:"todo"`
  so the work is not held up. A candidate decides nothing until the owner accepts it on the board (Desk,
  Candidates) or through their connector. A non-admin token no person approved that sends `done` or no
  `status` gets a candidate (`todo`) back. Creating any decision, candidate or not, needs the `answer` or
  `admin` scope: on `forbidden` or `project-not-allowed`, file a `note` labelled `decision-candidate` instead,
  as groom does.
- **Fixing a candidate before it's accepted:** whoever may accept it may correct its `title`, `statement`,
  `body`, `category` or `scope` with `update_item` (instances from release 20261123) instead of filing a second
  one. To reject it in favour of another decision in force in this project, send
  `{status:"superseded", supersededBy:"<key>"}` in one patch. A candidate rejected on such an instance with no
  successor may name one later with `{supersededBy}` alone; one rejected earlier is linked by an admin.

`create_item` binds more fields than an older instance's advertised MCP schema lists: `question` (a question's
text), `for` and `level` (a request's consumer and the seam's level) and `blockedReason` are accepted on create, by
MCP and by `POST /items` alike. Pass every field the item needs in the one `create_item` call. Only if the client
refuses a field outside the advertised schema, create without it and set it with one `update_item`. That
works for every field except on a question: its `question`, `title`, `options`, `blocks` and `status` belong to
the desk, so patching them needs the `admin` scope (a work token gets `forbidden`). File a question with
everything in the one `create_item` call, or with `release {outcome:"blocked", question}`.

**Filing for the owner (instances from release 20261202-2).** Set `ownerTitle` on every item you file and every
question you raise: the short plain title the owner reads on the board, 8 words or fewer, no item keys, no capitals
shouting, no emoji ("Pick the retry backoff for uploads", not "K12 — ⛔ BACKOFF DECISION NEEDED"). `title` stays as
precise as the work needs; the board shows `ownerTitle` and falls back to `title`. A question offers `options` with
exactly one `recommended: true` (never "(Recommended)" written into a label), or, when only a person can check the
answer, sets `needsPerson: true` and offers no options. Anything else is refused when it is filed (`invalid-question`,
or `invalid-owner-title`), with a message naming what is wrong: fix the call and file it again. Both rules hold for
`create_item`, `update_item` (`ownerTitle`), `release`'s `question` and their REST twins.

### Knowledge
| tool | purpose | scope | REST |
|---|---|---|---|
| `search_knowledge` | ranked search over decisions, answered questions, charters and decision docs; each hit has a key to cite | read | `GET /knowledge/search?q=…` |
| `why` | for a topic or an item key, the decisions, answers and docs that bear on it | read | `GET /knowledge/why?topic=…` or `?key=…` |
| `get_history` | an item's history across events, code changes and releases, oldest first | read | `GET /items/{key}/history` |

### Docs and the mirror
| tool | purpose | scope | REST |
|---|---|---|---|
| `submit_doc` | submit markdown at a docs-repository path, linked to items; the mirror commits it | work | `POST /docs` |
| `get_digest_inputs` | one project's digest facts: decisions in force, the desk, each domain's charter summary and newest position entry, counts, blocked and recently done work, releases since the last digest, the current digest pages, `changed` (what is new against them) and `asOf` (the line each page carries). Lists are capped; `omitted` counts the rest. The `digest` skill writes the pages from it | read | `GET /digest/inputs?project=` |
| `mirror_status` | the docs still waiting for the mirror (up to 100) | read | `GET /mirror/status` (mirror configuration, last run and commit, last error, conflicts and a pending count; the pending docs themselves: `GET /docs?status=pending&limit=500`) |
| `append_event` | a journal line on an item (note, commit, status) or on `<domain>:journal` (kind journal). Data keys only the server writes (`approver`, `approvalBackfilled`, `via`, `ticketComment`, `tool`, `comment`, any case) are dropped and named in the answer's `stripped` | work | `POST /items/{key}/events` |

### Code changes and releases
| tool | purpose | scope | REST |
|---|---|---|---|
| `list_changes` | pull requests and branches linked to work, newest first | read | `GET /changes` |
| `list_releases` | deployments, releases and package publishes with what shipped | read | `GET /releases` |
| `open_change` | open a pull request through the repository's git host and link it to items; it never merges (who merges follows the loop's merge rule: a ready PR merges without the owner) | work | `POST /changes` |

### Routing
| tool | purpose | scope | REST |
|---|---|---|---|
| `get_policy` | a domain's routing policy, if one is configured (null is normal) | read | `GET /domains/{id}/policy` |
| `route_item` | evaluate one item against its domain's routing policy; read-only, claims nothing; `decision.standIns` lists the models that may take it in the routed model's place | read | `POST /items/{key}/route` |

**Stand-ins.** The catalogue can say that one model family is comparable with another from an effort up
(`list_models` → `standIns`: `{model, for, minEffort, reason}`: family A from `high` stands in for family B). A rule or
default that names `for` is then **yours** when you run `model` at `minEffort` or above: pull it, keep it, and work it
at the effort the rule asks for (or the nearest your model lists). You know your own model and effort; the instance
only knows what you tell it, so report both on `check_in` (`model`, `effort`). None reported means the catalogue
default (`high`) for the effort, and no model means the registry cannot count you as a runner. The check-in guidance
says a stand-in in words (*Stand-in: A at high stands in for B here*), and `route_item`'s `decision.standIns` lists
them per item. It is one-way: `for` never takes `model`'s work through it. "A different model" anywhere in these
skills means one your model is not and does not stand in for.

## REST only
`GET /me`, `GET /ping`, `GET /tickets` and `GET /tickets/{key}` (the ticket table: filters, `sort`, `dir` and
`groupBy` = domain, status, assignee, tier or release), `GET /tickets/export?format=csv|json` (the table's filter,
unpaged), `POST /items/{key}/watch` (work), `GET /docs` and `GET /docs/{id}` (submitted docs), `GET /knowledge/status`
(read), `GET /templates` (read), `PATCH /templates` (admin), and the caller's own saved Tickets filters:
`GET /filters`, `POST /filters`, `PATCH /filters/{id}` (`If-Match`) and `DELETE /filters/{id}` (read scope; a filter
is the principal's own, in one project, and its `url` is the shareable `/tickets?<query>`), and the ticket actions
(work): `POST /items/{key}/clone`, `POST /items/{key}/convert` (`If-Match`; task, feature or question; converting an
open question that holds nothing needs answer scope) and the caller's own comment's `PATCH` or
`DELETE /items/{key}/comments/{id}` within 15 minutes of posting it. Admin: the token registry (`/agents`), import,
mirror run and conflicts, escalation and routing policy writes, knowledge reindex (a project admin's rebuilds and
curates its own project's entries only), knowledge entries (`POST /admin/knowledge/entries` imports and the paged
`GET /admin/knowledge/entries` lists, both within the caller's read scope; a restricted caller's import reports the
links it refused under `dropped`) and the link sweep (`GET /admin/links`, `POST /admin/links/clean`; a project admin's
covers its own project only, with links into other projects masked). A skill in this plugin never
calls an admin route unless the charter hands it that job.
