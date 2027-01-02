# Workflow YAML reference

Every workflow, state and step field, for the `workflow-engine-author` skill. `wf workflow check -w <ws>` is the authority: run it after every edit.

A complete workflow that loads. Build, review on a second backend, loop on findings, then a person signs off:

```yaml
name: feature
description: Build a change, review it on a second backend, then a human signs off.
initial_state: pending
max_retries: 3

env:
  GH_TOKEN: ""                   # no default: read from <ws>/.env or the host env
requires:
  tools: [git, gh]
  env: [GH_TOKEN]                # fail before any step if it is not set

states:
  - name: pending
  - name: implemented
  - name: changes-requested
  - name: approved
    checkpoint: true             # the engine stops here for a person
    on_approve: done
    on_reject: changes-requested
  - name: done
    terminal: true
  - name: failed
    terminal: true

steps:
  - name: implement
    agent: developer             # prompts/developer.md
    trigger: pending
    transitions_to: [implemented]
    backend: claude
    on_fail: RETRY

  - name: review
    agent: code-reviewer
    trigger: implemented
    transitions_to: [changes-requested, approved]   # a branching step lists every landing
    backend: codex               # a second model reviews the first one's work
    on_fail: RETRY

  - name: fix
    agent: developer
    trigger: changes-requested
    transitions_to: [implemented]                    # back to review: the loop
    backend: claude
    on_fail: RETRY
```

Validate after every edit: `wf workflow check -w .workflow` (or `wf workflow check <name> -w .workflow`). It checks names, reachability, trap states (a state nothing can leave), `transitions_to`, and two files claiming one `name:`. A workflow is addressed by its `name:`, never its filename.

### Top-level fields

| Field | Default | Meaning |
|---|---|---|
| `name` | required | the workflow's identity |
| `description` | | human-readable |
| `initial_state` | `pending` | state for new tasks |
| `max_retries` | `3` | retries per step (`RETRY`, or jumps back to a named step) |
| `max_iterations` | `50` | ceiling on steps in one run |
| `max_wait_seconds` | `86400` | longest a task may WAIT (see *Waiting*). `0` = no limit |
| `max_workflow_depth` | `3` | how deep `runs_workflow` may nest, checked at load |
| `max_cycle_depth` | `6` | how many spawn hand-offs one chain may make before it parks for a person |
| `env` | | env values for agent and hook processes (see *Env*) |
| `requires` | | prerequisites (see *Prerequisites*) |
| `states` | | the vocabulary. Without it the workflow runs its steps in order and checks no states |
| `steps` | required | the steps. The key must be present; the list may be empty (`steps: []`) when `states:` is declared and every non-terminal state is a checkpoint |
| `hooks` | | lifecycle hooks (see *Hooks*) |
| `on_unblock_state` | `initial_state` | where a released `blocked_by` task goes when nothing could move it from where it sits |
| `render` | | dashboard artifact panels |
| `phases` | | the dashboard's stage-bar segments. Display only |
| `proven_backends` | | backends this workflow is proven on. A step routed elsewhere is held |
| `autopilot` | | the loop answers this workflow's checkpoints itself (see below) |
| `mcp` | | the MCP servers this workflow's steps may reach, on top of the board's `WF_MCP_ALLOW` (see *`mcp`*) |
| `mcp_except` | | the MCP servers kept away from this workflow's steps, every other one left as it is (see *`mcp_except`*) |
| `reactive` | `false` | this workflow reacts to another task's work (a CI fix, a rebase); the dashboard shows its tasks inside the work they serve |
| `intake` | | marks a lane that receives intake items, or an intake router |
| `budget` | | token spend caps, `{task: N, chain: N}` (see *`budget`*) |
| `linked_start` | | lets a person start this workflow on a finished task, as a new linked task (see *`linked_start`*) |
| `design_first` | | lets a person ask for a task's screens to be designed first (see *`design_first`*) |

### State fields

| Field | Meaning |
|---|---|
| `name` | any string; the engine has no built-in states |
| `description` | what the state means; the agent's prompt lists every state with it |
| `checkpoint: true` | the engine stops; a person answers with `wf approve` or the dashboard |
| `on_approve` / `on_reject` | where Approve and Reject send the task. Without them the dashboard guesses the next / previous state, which is wrong for loops: declare them |
| `on_answer` | extra answers beside Approve and Reject, `{<answer id>: <state>}` (see *`on_answer`*) |
| `terminal: true` | the workflow ends here |
| `blocked: true` | a task parks here while its `blocked_by` dependencies are unresolved |
| `external: true` | only a hook writes this state (a merge listener writing `merged`, say). Nothing in the workflow may transition into it, and a non-terminal external checkpoint needs `on_approve` / `on_reject` |
| `arm_on_approve: true` | Approve also arms the task for the loop. Checkpoint with `on_approve` only |
| `autopilot` | this checkpoint's own answer, over the workflow's: `false` opts it out, `true` opts it in (refused on an intake router's review and seed checkpoints). Checkpoint only |
| `ask` | what a person is asked at this checkpoint, 1 to 40 characters (`Review and merge`). Checkpoint only. Needs you groups by it; with none it shows the state's name. The state's `description` is the sentence under it |
| `scope_review: true` | this gate is a plan review, which an away mandate may answer on a chain its owner opted in. Checkpoint with `on_approve` only, never `external` or `arm_on_approve` |
| `answered_by` | who may answer this checkpoint: `person`, or a list such as `[person:ana, app:desk-bot]` (see below). Checkpoint only |
| `proof: passkey` | each answer also needs the person's passkey (see *`proof`*). Checkpoint with a people-only `answered_by`, `on_approve` and `on_reject` only |

A state that is both `terminal` and `checkpoint` is a sign-off: nothing runs, but a person still owes the last answer.

### Step fields

| Field | Meaning |
|---|---|
| `name` | unique within the workflow |
| `agent` | prompt template name. A step instead names `runs_workflow` or a handoff. `command` is an older spelling of `agent` |
| `transitions_to` | **required**. The states this step may move the task into. `[]` = must not move it |
| `trigger` | the state that fires this step. Without it, steps run in file order |
| `backend` | `claude` (default), `codex`, `gemini`, `claude-local`. A typo fails the load |
| `model` | pin a model for this step's CLI |
| `backend_args` | extra argv tokens for the CLI. The step's own effort goes here (`["--effort", "high"]`; codex `["-c", "model_reasoning_effort=\"high\""]`) and beats the board's `WF_MODEL_EFFORT` |
| `description` | the step's objective, put into the prompt |
| `on_fail` | `FAIL` (default), `RETRY`, or a step name |
| `parallel_group` | steps sharing a group run at the same time |
| `condition` | context key. Falsy: the step does not apply and is passed over |
| `guard` | context key. Falsy: the task WAITS here, re-checked on every dispatch |
| `timeout_seconds` | default 1800 |
| `cwd` | where the step runs. Unset: the task's `context.worktree_path` when a hook wrote one, else the repo root (the main checkout); the engine makes no worktree itself. `main`: the repo root. `worktree`: `context.worktree_path`, and the step fails when none is set. Any other value: a path, relative to the repo root |
| `env` | step-level env, over the workflow's |
| `hooks.pre` / `hooks.post` | step hooks: `hooks: {pre: [...], post: [...]}` |
| `rubric` | success criteria the agent must report as passed |
| `runs_workflow` + `mode` | run another workflow instead of an agent (`flip` or `spawn`) |
| `handoff_workflow` / `handoff_workflow_from` | move the task to another workflow for good, instead of an agent (see *Handoffs*) |
| `sandbox` | `workspace`: the agent runs inside its CLI's own sandbox; `off` or absent: it does not (see *`sandbox`*) |
| `effect` | the context path this step exists to produce |
| `uses` | extension actions the step may call |
| `skippable: true` | lets one task skip the step, with a reason |
| `skip_to: <state>` | where a task that skips this step lands (one of its `transitions_to`) |
| `phase` | which stage-bar phase the step counts under |
| `short` | `true`: the step runs in a quick slot (`WF_EXEC_QUICK_MAX_CONCURRENT`), beside long work; a run the loop put there ends before the first step that is not short and waits for a main slot. A parallel group counts only when every member is short. Default false; needs an engine that parses it (an older engine refuses the key) |
| `mcp` | this step's own MCP servers, instead of the workflow's `mcp:` (see *`mcp`*) |
| `mcp_except` | the MCP servers kept away from this step, instead of the workflow's `mcp_except:` (see *`mcp_except`*) |
| `tool_policy` | `read-only`: no bypass flag, file-read tools only; refused on codex (and gemini until measured). A read-only step declares `transitions_to: []`, no rubric, and no `uses` but `for: hooks` entries |

A hook entry is `{command, timeout_seconds?, checkout_code?}`; an `on_init` entry may also carry `preflight: true`.

`checkout_code: true` says the command is the checkout's own code (`npm test`, a build), on any kind of hook entry. Unless the board turned `WF_CHECKOUT_ENV_ALLOW` `off` (it is a JSON list of environment names, `[]` by default), that hook starts without any other secret-looking name, the ssh agent, the askpass programs, a git setting in the environment that holds an authorization header or a token and the board's GitHub App sign-in, and when it fails its message names what it went without; with it `off` the key changes nothing. Do not mark a hook that needs a token itself. Such a hook, and an AI step's script, gets `WF_CHECKOUT_ENV_DELTA` instead, a JSON object `{"unset": [names], "set": {name: value}}`: copy the environment, remove the `unset` names, apply `set`, remove the variable, and start the checkout's code with the result. It is absent while the setting is `off`, so start the code as usual then. On a fleet worker both follow the board's list. An extension's script that starts such code says so once, with `runs_checkout_code: true` on its `hooks:` row in `plugin.yaml`, and `wf doctor`'s `checkout_code` row names every marked hook and the secret names its code would see. This cleans the environment only: the code can still read a login kept on disk. An older engine refuses the key.

### `transitions_to` — the guard against made-up states

Every state a step may land on must be listed, and every listed name must be declared in `states:` (a typo fails the load with a "did you mean"). After the step runs, the engine checks the task's state: outside the list, or moved when the list is `[]`, fails the step and routes through `on_fail`, and `RETRY` hands the agent a correction ("you wrote `done`; valid states are ..."). This is also the "forgot to transition" guard: a step that leaves the task on its own trigger fails, unless it lists that trigger. Manual moves (`wf task transition`, the dashboard) are not checked: they are the operator's escape hatch.

### `on_fail`

| Value | Behavior |
|---|---|
| `FAIL` | stop the workflow |
| `RETRY` | run the same step again, up to `max_retries` |
| `<step-name>` | jump back to that step, up to `max_retries` times |

- **A jump back only works in a sequential (trigger-less) workflow.** In a state-triggered workflow a failure puts the state back, so the same trigger fires the same step again. Build loops there with states, like `review → changes-requested → fix → implemented` above.
- A task that ran out of retries can be given one more from the dashboard ("Try again"), which raises its own limit by one.
- A step that declares `effect: context.<path>` and has already written that value is recorded **completed with a warning** when its agent then exits non-zero: no retry, no `on_fail`. Write the effect before any trailing work that might fail. If the step does run again, its prompt opens by telling the agent what the task already records.

### `condition` vs `guard`

| Field | Question | When the key is falsy |
|---|---|---|
| `condition` | does this step apply at all? | the step is passed over |
| `guard` | may it run yet? | the task waits here; no retry is spent |

### Waiting (`max_wait_seconds`)

A run can end without succeeding or failing: it is **waiting**. Sources: an unmet `guard`, a `uses` action marked `required: true` that is unavailable, a hook exiting 2, or a hook that timed out. A wait spends no retry and no iteration. The next dispatch checks again, and `wf loop` sorts waiting tasks to the back of its queue.

The task shows it in `context`: `stalled_on` (what it waits on), `stalled_reason`, `stalled_since`, `stalled_observed_s`. `max_wait_seconds` is measured against `stalled_observed_s`, the time the engine actually spent checking (each gap is credited at most one hour), so a stopped loop or a rebooted machine does not burn a waiting task. Past the ceiling the run fails and says why. A hook that names a `holder` restarts the clock when the holder changes, so a queue that moves never expires. A hook that says `needs_person: true` lists the task under "Needs you" and its wait never expires.

### Env

When the engine starts an agent or hook process, values resolve in this order, last wins:

1. workflow `env:`
2. step `env:`
3. `<board>/.env`
4. the host environment

`env:` declares defaults and the set of names `requires.env` can check; the process inherits the rest of the host environment. An AI step does too, unless the board sets `WF_STEP_ENV=allowlist`: then it gets only the names its lane declares in `env:` or `requires.env`, plus the process basics, proxy settings, its AI sign-in and the engine's own `WF_*` settings. A step's `wf act` reads the board env file itself, so an action keeps the board's keys without a declaration; declare a key for what the agent's own commands need. `""` means "no default". Board settings from `settings.json` are laid over hook and poller env, and an AI step gets the board's value for a name `env:` declares. To force a value the host sets, unset it in the host or service env: `env:` cannot override it. On a board using a GitHub App identity, child processes get no `GH_TOKEN` / `GITHUB_TOKEN`, except a sandboxed step on a board that declares one in `WF_SANDBOX_CREDENTIALS`.

### Models

Without `model:`, each CLI uses its own default. Pin one when reproducibility matters:

```yaml
- name: review
  agent: code-reviewer
  transitions_to: []
  backend: gemini
  model: gemini-3.1-pro-preview   # passed to the CLI as -m / --model
```

The engine does not validate model names. Prove one with `wf agent probe --backend gemini --model <id>`. A board can move steps to another model or backend without editing YAML: `WF_MODEL_OVERRIDES` (`wf settings set WF_MODEL_OVERRIDES '<json>' --dry-run -w .workflow` previews it). From first match to last: a task's own choice, then the board's `<workflow>.<step>`, `<workflow>.*` and `*.<step>` keys, then the installed step (when it differs from the board's installed default), then the board's `*`, then the installed step. A step routed to a backend outside the workflow's `proven_backends` is held, not run.

### `backend_args`

A list of argv tokens passed to the CLI after the engine's own flags. Each element is one literal argument, never shell-parsed, so write `["--max-turns", "40"]`, not `["--max-turns 40"]`, and quote numbers. Never override the flags the engine parses output with: `--output-format`, `--print`, `--verbose`, `--json`, `--yolo`, `--dangerously-skip-permissions`, `--dangerously-bypass-approvals-and-sandbox`, `--resume`. Prefer `model:` to a model flag in `backend_args`.

### `rubric` — self-checked success criteria

```yaml
- name: implement-ui
  agent: developer
  transitions_to: []
  on_fail: implement-ui          # retry until the criteria pass
  rubric:
    - id: tests                  # [A-Za-z_][A-Za-z0-9_]*, unique in the step
      label: All tests pass
      target: pass               # free text; the agent interprets it
    - id: lighthouse_perf
      label: Lighthouse performance
      target: ">= 90"
      numeric: true              # asks the agent for a measured value
```

1. Before the step runs, the engine clears this step's criterion ids from `rubric_results`, so a silent agent cannot inherit an earlier verdict.
2. The criteria are added to the prompt.
3. The agent checks its own work and writes `rubric_results` (each `{id, status: pass|fail, value, message}`) and `rubric_iterations` to the task file before it transitions.
4. The step succeeds only if every criterion says `pass`; otherwise `on_fail` applies.

It is the honour system: the engine does not re-run the checks. Gate what matters with a post hook too. Only one rubric step per `parallel_group` (the workflow refuses to load otherwise). The retry gets rubric feedback only when the rubric is what failed and the retried step has a rubric of its own; otherwise it gets the actual error.

### `render` — dashboard artifact panels

```yaml
render:
  - type: link
    from: context.pr_url
    label: Pull Request
    icon: github                 # link only: github, external, play
    show_in_states: [approved]   # optional; empty = whenever the value exists
  - type: findings
    from: review_findings[]      # [] takes the whole list
  - type: kvp
    label: Build
    from: context
    fields:
      - {from: context.commit_sha, label: Commit}
```

Ten types: `link`, `markdown`, `kvp`, `findings`, `image`, `video`, `diff`, `json`, `child_tasks`, `qa_report` (its value is the repo-relative path of a QA report file). A `markdown` or `json` panel may say `collapsible: true`. Without a `render:` block the dashboard shows `context.pr_url`, `context.pr_urls` (one link per repo), `context.task_url`, `context.tunnel_url` and `description` when present.

### Sub-workflows (`runs_workflow` and `mode`)

A step can run another workflow (in the same directory) instead of an agent:

- `mode: flip` — the same task switches to the other workflow and runs it. The outer step learns only which terminal state it reached, and maps that to its own `transitions_to`. If the inner workflow stops at a checkpoint, the task waits there, and control returns to the outer workflow once the inner one finishes.
- `mode: spawn` — creates a new task on the other workflow, moves the parent to its single `transitions_to` target, and is done. It never waits for the child. Parent and child share `context.cycle_id`; the child's `context.spawned_from` names the parent. `wf cycle show <cycle-id>` reads the chain.

A chain past `max_cycle_depth` hand-offs parks with a `HUMAN-DECISION-cycle-depth-...` entry in `blocked_by` instead of spawning; removing that entry grants exactly one more hand-off.

### Autopilot, intake and actions, in brief

- `autopilot: true` — each loop cycle approves this workflow's parked checkpoints that are armed (or whose Approve arms them), taking the memo's recommendation for each open question. It holds instead of approving when a question has no recommendation, a PR in `context.pr_urls` is still open, or a step is running. It never merges.
- `intake:` — `external: true` marks a lane that can receive intake items (it needs a `summary`); `router: true` marks a router that reviews an item and hands it to a lane.
- `uses:` — the extension actions a step may call, as `<plugin>.<action>`; `{action: ..., required: true}` makes the step wait while that action is unavailable, and `{action: ..., for: hooks}` grants it to the step's own pre-/post-step hooks only (the agent's call is refused and its prompt leaves the action out; an engine older than the key refuses it at load, so raise the lane's engine floor).

## Field details for authors

The sections above are the summary. These are the rules an author trips on.

### `guard`: wait at the gate

`guard: <context key>` must be truthy before the step may run. It is re-read
on every dispatch attempt, never cached. An unmet guard **waits**; it never
skips: the step does not run, the task keeps its state, no retry is spent and
`on_fail` is not consulted. The task moves the moment whoever owns the fact
writes the key, for example `wf task set <id> context.<key> true --json -w <ws>`.
`condition` is read first, so a step that does not apply never parks a task on
its guard. In a `parallel_group`, an unmet guard on any member holds the whole
group.

### `external: true` states

An external state is one only a hook writes, such as `merged` written by a
merge listener. Without the flag such a state cannot be declared at all:
nothing in the workflow reaches it, so the load fails with
`ERR_UNREACHABLE_STATE`.

- Nothing in the workflow may move a task into it. A `transitions_to`,
  `on_approve`, `on_reject`, `on_answer` or `on_unblock_state` naming it fails the load
  (`ERR_EXTERNAL_STATE_TARGETED`).
- It counts as an entry point, so steps triggered on it may lead on to other
  states.
- A non-terminal external checkpoint needs `on_approve` or `on_reject`
  (`ERR_EXTERNAL_CHECKPOINT_NO_EXIT`). A hook seeds tasks straight into it, and
  a step triggered there never fires while the checkpoint holds the task.

### `arm_on_approve: true`

On a checkpoint with an `on_approve` target, Approve also arms the task for
`wf loop`, which dispatches armed work only, so one click releases the whole
chain. On any other state it fails the load
(`ERR_ARM_ON_APPROVE_NOT_CHECKPOINT`), and it is refused on an intake router's
`reconciliation-review` and `route-review` (`ERR_ARM_ON_APPROVE_INTAKE_REVIEW`).
Only the answer to that checkpoint arms; Reject and other moves never do.
`wf approve` arms too, so do not declare it on a checkpoint an automation
approves unless that approval is meant to release the chain.

### `autopilot`

`autopilot: true` at the top level lets the loop answer this workflow's
checkpoints itself. A toolkit lane reads the board's choice from config,
quoted because assembly substitutes text: `autopilot: "{{wf.autopilot}}"`.
Each cycle, for every armed task parked at one of its checkpoints (or at an
`arm_on_approve` gate), it rules each open memo question with that question's
recommendation and approves. It holds instead, and records why on the task,
when a question has no recommendation, a PR in `context.pr_urls` is still
open, a dependency is unresolved, a step is running, or the state says
`autopilot: false`. It never merges. Turning it on approves every parked,
armed checkpoint of that workflow on the next cycle. It is a live-behaviour
switch: change it only when the user asks for exactly that.

### `answered_by`

By default anyone the board lets act may answer a checkpoint: a person on the
dashboard or with `wf approve`, and any Board API or MCP key with `act`.
`answered_by` narrows that to a list. Each entry names who answers, and
through which door:

| Entry | Who may answer |
|---|---|
| `person` | any person on the board's users list (`wf user add`), answering on the dashboard with their own sign-in |
| `person:<name>` | that person, answering on the dashboard with their own sign-in |
| `app:<name>` | that paired app, through the Board API or MCP (`app:mcp-local` is `wf mcp serve`) |
| `cli:<login>` | `wf approve` (or `wf task gate-action`, or `wf intake route` at a router's reviews) run as that login on the board's machine |
| `operator` | the board's shared token (`WF_DASHBOARD_TOKEN`), and a dashboard with nobody set up |

```yaml
  - name: needs-ana
    checkpoint: true
    on_approve: done
    on_reject: pending
    answered_by: [person:ana, app:desk-bot]
```

Everyone else is refused: the Board API and MCP with `needs_person`, the
dashboard with a 403, `wf approve` with an error, and `--force` does not go
past it. History's `by` already names who answered (`ana`, `app:<name>`,
`cli:<login>`, `operator`). The rules that decide the edges:

- **`person` means a person's own sign-in on the dashboard, not proof of a
  human.** The engine proves which sign-in answered, and through which door:
  history records `by` (the person) and `door` (`dashboard`, `api` or `cli`).
  It cannot tell a click from a script. A person's own key, sent as a Bearer
  header to the dashboard's routes, or their tailnet login, is that person
  there, so **a program holding a person's own key acts as that person**.
  Keep the key out of programs you do not trust with the gate, or list the
  app's own key (`app:<name>`) and nobody else's.
- **A personal key through the Board API matches no entry**, not even
  `person:<name>`. That is a rule about the door, not a proof: an API caller
  is a program, and a person answers on the dashboard. The shared token names
  no person, so `person` does not cover it; list `operator` to allow it. A
  board that wants a `person` gate answered on its dashboard needs its people
  set up with `wf user add`.
- **The shell is its own entry.** `wf approve` records `cli:<login>`, and any
  program on the machine can run it, so only a `cli:<login>` entry lets it
  answer.
- **An answer is a move onto the gate's own targets** (`on_approve`,
  `on_reject`, `on_answer`), by whichever route sends it: the dashboard's
  transition, a router's route review and reconciliation review, `wf approve`
  or the Board API. The dashboard's manual move to any other state stays the
  escape hatch and is not checked: anyone who may act on the dashboard can make
  it (unless the gate also asks for `proof: passkey`, below). Neither is `wf task transition` or an edit of the task file, and whoever
  can do those owns the board's machine.
- **The engine never answers it.** The autopilot holds it (`answered-by`), and
  so do an away mandate, a routine, an orchestrator card, the Since-you-left
  answer line, Apply when and the trusted-intake release
  (`WF_INTAKE_AUTO_APPROVE`). A router's own `route-review` and
  `reconciliation-review` may declare `answered_by` like any checkpoint, and a
  routine's confirm-route and an orchestrator card's route are held there too.
- **Its questions too.** A Board API ruling at such a gate needs the same list.

It cannot be combined with `autopilot: true` or `scope_review: true`, and an
entry the engine cannot match fails the load.

### `proof`

`answered_by` proves which sign-in answered. `proof: passkey` also asks the
person to confirm that one answer with their passkey (the fingerprint, face or
PIN prompt of their own device), so a program holding their key cannot give the
gate's answers for them:

```yaml
  - name: release-review
    checkpoint: true
    on_approve: publishing
    on_reject: building
    answered_by: person:ana
    proof: passkey
```

The workflow loads only when `answered_by` lists people only (`person`,
`person:<name>`) and both `on_approve` and `on_reject` are declared. Otherwise
the load fails and says why.

The confirmation needs the device to check who is there: the board asks for user
verification, and a touch alone is refused, both when the passkey is added and
when it confirms an answer.

- **Setting it up.** Each person adds a passkey in Settings → Your passkeys,
  with a code from `wf user passkey <name>`, on the board's HTTPS address or on
  `localhost`. A passkey works only at the address it was made on.
- **Which answers take it.** Every answer on the task page: Approve, Send back
  (the quiet "Send back with a note" link too), a hold's own `actions:` and
  fixes, the four answers of a QA sign-off, and an intake router's route and
  reconciliation reviews. Each opens a dialog whose button says "with passkey".
  A QA sign-off is then sent at once, with no 10-second Undo, and the route
  review's dialog asks for the workflow.
- **What it covers.** The person presses the answer on the dashboard and
  confirms on the device. That confirmation is good for that person, that task,
  this stay at the gate, that exact answer, its note and every question answer
  it records. It works once, within two minutes, and is kept only as a hash in
  the dashboard's memory, so after a restart the person confirms again.
- **Every other door is refused,** with nothing changed: "Only ana can answer
  this, on the dashboard, with a passkey." That is the Board API and MCP with
  any key, `wf approve` (`--force` too), `wf task gate-action`, the shared
  token, the dashboard's classic view (which links to the task page), a
  routine (its Undo too), an Orchestrator card, and the engine itself (the
  autopilot, an away mandate, the trusted-intake approve).
- **Another app carries a person's answer only by opening the task page**
  (`/runs/<task id>` on the dashboard). The passkey works only at the board's
  own address, so no app can collect the confirmation or pass it on.
- **History** records `proof: passkey` on the answer, beside `by` and `door`.
- **Every other move off the gate takes the passkey too,** wherever it goes,
  while the task sits at the gate. A hold's action or fix that leads to a state
  that is none of the gate's answers opens the same dialog.
- **So does a move that skips the gate:** a person's manual move from before it
  straight to a state beyond it, confirmed in the task page's Move dialog. Beyond
  means a state the gate's answers lead to and the work reaches no other way
  from the workflow's start; a failed end never is. Once the task was approved
  the gate is passed and moves are free ("Try again" after a failure, say),
  until work goes back before the gate or is sent back for rework. A move past
  two such gates takes someone both list. Before the gate, a hold's action or
  fix that leads past it is refused: point it at a state before the gate, or
  have the person use Move.
- **Two ways past it stay, for whoever holds the board.** The board's shared
  token can move the task on the dashboard to a state that is not one of the
  gate's answers, and `wf task transition` can move it to any declared state. History records
  `forced: true` on that move, with who made it (`by`: `operator`,
  `cli:<login>`, or `engine` for a step, hook or poller) and the `door`, and has
  no `proof: passkey` for the gate. On a dashboard that asks for no key, every
  request counts as the shared token.
- **What it does not prove:** that the person read the work; that nobody forced
  the task off the gate or past it (read history for `forced`); that no step,
  hook or poller of the workflow took it past the gate (none is asked);
  anything against someone with a shell on the board's machine, who can edit the
  task file, the workflow or the passkey store; or that the passkey sits in
  hardware, since a password manager can hold one too.

### `intake`

- `intake: {external: true, summary: <one paragraph>}` marks a lane intake can
  hand work to. The summary is what a router, and a person, choose by.
- `intake: {router: true, autonomous_state: <state>}` marks an intake router,
  which reviews an item and hands it to a lane. `autonomous_state` is the state
  an armed item runs from once its seed checkpoint is approved. It must be a
  declared state that is not terminal, checkpoint or external
  (`ERR_INVALID_INTAKE_AUTONOMOUS_STATE`), and it is refused on a workflow that
  is not a router.

`wf workflow catalog --intake --json -w <ws>` lists the lanes a board offers.

### `phases`

`phases: [{id, label?}]` lists the dashboard stage bar's segments in order, and
a step's `phase: <id>` says which segment it counts under. Display only: no
step runs differently. A step's `phase:` outside a declared list fails the
load (`ERR_UNKNOWN_PHASE`), and so does an id listed twice
(`ERR_DUPLICATE_PHASE`).

### `runs_workflow` and `mode`

- `mode: flip` runs the other workflow on the same task. The outer step learns
  only which terminal it reached: a success terminal lands the task on the
  step's `transitions_to` target (or on a target named after that terminal,
  which is how a step branches on the outcome); the failure terminal fails the
  step and its `on_fail` applies. If the inner workflow stops at a checkpoint,
  the task waits there and control returns to the outer workflow once the
  inner one finishes.
- `mode: spawn` creates a new task on the other workflow and moves the parent
  to its `transitions_to` target, which must be exactly one state. It never
  waits for the child.
- `mode` without `runs_workflow` fails the load, and so does an unknown
  workflow name. `max_workflow_depth` (default 3) caps nesting at load;
  `max_cycle_depth` (default 6) caps hand-offs at run time, after which the
  chain parks for a person.

### `budget`: a spend cap

```yaml
budget:
  task: 40000000     # tokens one task may spend
  chain: 120000000   # tokens a task and every task spawned from it may spend together
```

Whole numbers of tokens (input, output and cache, summed over every step the task ran), never money. Before each step the engine adds up what the task, and its chain, already spent; at or over a cap the task parks for a person instead of running the step, and nothing is cut off mid-step. Releasing it (`wf task release <id> -w <ws>`, or the dashboard) allows one more step; `wf task raise-cap <id> --task 60M -w <ws>` (or `--chain`) raises the cap it reached. Without `budget:` the board's `WF_SPEND_CAP_TASK_TOKENS` and `WF_SPEND_CAP_CHAIN_TOKENS` settings answer, and unset means no cap.

### `linked_start`: start on a finished task

A workflow with `linked_start:` can be started on a task that already finished, as a new task linked to it, for example a security check of work that merged. The finished task's file is never written. A person starts it from that task on the dashboard, or with `wf task derive --from <id> --workflow <name> -w <ws>`.

```yaml
linked_start:
  label: Security check              # the button's words
  summary: Check the change for security problems.
  requires_change: true              # refuse a task with no worktree, open PR or merge commit
  note: Runs on the change as it was merged.
  choices:
    - key: depth
      label: How deep
      one_of:                        # exactly one option is default: true
        - {id: quick, label: Quick, default: true, sets: {check_depth: quick}}
        - {id: full, label: Full, sets: {check_depth: full}, preset: {areas: [auth, data]}}
    - key: areas
      label: Areas
      many_of:
        - {id: auth, label: Sign-in, locked: true}    # always picked
        - {id: data, label: Data handling, help: Storage and exports}
    - key: model
      label: Reviewer model
      kind: model
      options: [model-a, model-b]    # the first is the default
      steps: [review]                # the steps that run on the picked model
```

A choice is `one_of`, `many_of` or `kind: model`, never two. An option's `sets` writes flat context keys on the new task (never an engine-owned key), and `preset` picks options of a `many_of` choice. Each rule is checked when the workflow loads.

### `design_first`: screens designed before the build

```yaml
requires:
  mcp:
    - name: my-design-tool
design_first:
  locked_from: [implementing, implemented]   # entering one means the build started
  tool: my-design-tool                       # optional: one of requires.mcp
```

It lets a person say, before the build starts, whether a task's screens are designed first (`wf task design <id> first|existing|auto -w <ws>`, or the dashboard). The answer is `context.design_answer`, which your own triage or planning step reads; the engine decides nothing else with it. Once the task enters a `locked_from` state the answer is locked. `locked_from` must name declared states and not the initial state, and "design first" is refused while `tool` is not ready on the board.

### `on_answer`: more answers than Approve and Reject

```yaml
- name: qa-review
  checkpoint: true
  on_approve: done
  on_reject: changes-requested
  on_answer:
    retest: testing          # a third button: send the task back to testing
```

Checkpoint states only. Each id is a slug (lowercase letters, digits, `-` and `_`, starting with a letter) and each target a declared, non-external state. The dashboard offers them beside Approve and Reject; `wf approve` and autopilot ignore them.

### Handoffs: move a task to another workflow for good

```yaml
- name: escalate
  trigger: needs-expert
  handoff_workflow: expert-review       # the task continues there, at its initial state
  transitions_to: []
```

Unlike `runs_workflow`, a handoff never comes back: the task now belongs to the other workflow. The step names exactly one of `handoff_workflow` (a workflow name, fixed in the file) or `handoff_workflow_from` (a context path such as `context.intake.route.selected_workflow`, which an intake router writes; the target must be an intake lane, `intake.external: true`). It needs a `trigger`, `transitions_to: []`, and none of `agent`, `runs_workflow`, `mode`, `parallel_group`, `backend`, `model`, `backend_args`, `condition`, `guard`, `effect`, `uses`, `hooks`, `cwd`, `env`, `rubric` or `timeout_seconds`. A workflow cannot hand off to itself.

### `sandbox`: an agent inside its CLI's sandbox

```yaml
- name: implement
  agent: developer
  trigger: ready
  transitions_to: [implemented]
  sandbox: workspace
```

The agent may write only the task's checkout, its artifacts folder and its own task file; it reaches only the board's allowed hosts (`WF_SANDBOX_ALLOWED_DOMAINS`, default the checkout's git remotes, never those of a repository a sandboxed step made there) and cannot read credentials. It fails closed: the step is refused before anything starts rather than run without the sandbox.

- Today only `claude` (and `claude-local`): on Linux with `bubblewrap` and `socat` on PATH, and on macOS with nothing to install. Codex and Gemini are refused on both.
- Ubuntu 24.04 and later also needs an AppArmor profile for `bubblewrap`. `wf doctor`'s `sandbox_ready` row starts the sandbox and prints the exact command when it cannot; until then each such step is refused with the same reason and fix.
- The checkout must not contain the board folder, so give the task a worktree (see [recipes.md](recipes.md)).
- The agent loads no user or project settings, so no skills beyond the CLI's own.
- It moves its task by editing the `state:` line, and `wf task set` works on its own task (while a credential is masked for the step, the write lands when the step ends: see below). `wf task findings` and `wf act` cannot write the board from inside: have a post hook do those writes, with its action granted `for: hooks`.
- No git folder is writable, so `git commit`, `fetch`, `rebase` and `push` fail inside. The step records a commit with `wf task patch <id> -m "<message>" [-- <path>...]` and asks for its push with `wf task push <id>`; the engine makes both once the step ends, and its prompt tells the agent so. A step that ends well with changes it did not record fails.
- `backend_args` may hold only `--effort`, `--fallback-model`, `--fork-session` and a `--settings` with a tool guard in it; anything else refuses the step.
- A tool guard is inline JSON with nothing but `PreToolUse` command hooks: `--settings`, `{"hooks": {"PreToolUse": [{"matcher": "mcp__design__.*", "hooks": [{"type": "command", "command": "...", "timeout": 30}]}]}}`. It can only refuse a call (exit 2 with the reason on stderr); an "allow" answer is ignored, and a guard that crashes or runs out of time refuses the call. It runs outside the sandbox, in `/` and not in the checkout, so write the rule inline or name a file of the board's `hooks/` folder by its full path; a command that names a path in the checkout refuses the step. On a fleet worker write it inline: the board's `hooks/` folder is not at that path there.
- Claude Code's built-in Artifact tool (`CLAUDE_CODE_ARTIFACT: "1"` in the step's `env`) works in a sandboxed step only to `read` and `list`, and only when the step's tool guard has a `matcher` that covers `Artifact`. The engine refuses every other action itself; with no such guard the step is not offered the tool. A step that is `tool_policy: read-only` too never has it.
- A board can keep a credential out of the step's shell: `wf settings set WF_SANDBOX_CREDENTIALS '{"SERVICE_TOKEN": ["api.example.com"]}'` names an env variable and its hosts. The shell holds a placeholder and the real value goes only to those hosts, over HTTPS (`curl`, `python3`, `uv`; `git` cannot sign in with one). It does not stop read-back: the value goes into request bodies too, so a declared host that sends back or stores what it is sent (GitHub does both) hands it to the step. While one is masked, the step's `wf task set` is recorded and the engine writes it to the task when the step ends, before the post hooks and gates; a step that reads the field back before then does not see it. Claude Code 2.1.353 or newer on Linux only, on the board and on its fleet workers: with one declared, any other sandboxed step is refused before it starts; a worker that cannot hide it is not given the task. A worker hides what its own environment holds under those names. Each host is a full name that the board's allowed list holds too. On a board with a GitHub App whose repositories all belong to the App's owner, declaring `GH_TOKEN` for `api.github.com` and `github.com` gives the step's `gh` the App's token this way (with several owners it stays the operator's own, masked; `GITHUB_TOKEN` alone is refused on a fleet worker): it works for at least the step's first 50 minutes, then `gh` answers HTTP 401, and `git` in the step reads public repositories only.
- A board can start such a step with no GitHub sign-in: `wf settings set WF_SANDBOX_GITHUB none`. In the step `gh` then has no login and `git` reads public repositories only; the engine's push after the step and its post hooks still sign in. So have a post hook read or write GitHub for a step on such a board. A board with a GitHub App can set `read` instead: `gh` and `git` over HTTPS then read with a token GitHub refuses every write (`gh pr create`, `gh pr comment`), so only the writes go to a post hook; `gh` needs `api.github.com` in `WF_SANDBOX_ALLOWED_DOMAINS`. At either value a read-only step is not affected, and a step on a fleet worker starts the same way: no push key, and under `read` a token the board mints for that job.
- Not on a step without an agent.
- A step that leaves the key out follows the board: `WF_SANDBOX=workspace` sandboxes it, `off` (the default) does not. Declare `sandbox: off` on a step that cannot work inside, so a board's default never breaks it. A `tool_policy: read-only` step does not follow the default.
- With `tool_policy: read-only` the step gets both: file-read tools only, and it cannot read credentials or the board's secret files, not even in the folders it is given. The sandbox itself covers shell commands only, and such a step has no shell. Its checkout may contain the board folder. Both keys together need an engine that accepts them (an older one refuses the pair).
- A board at `WF_SANDBOX_POLICY=require` holds every agent step that has neither this nor `tool_policy: read-only`, before it starts. At `require-all` it holds every agent step without this key, read-only ones included: give those both keys. `wf workflow check` lists the steps either value would hold on any board (`WRN SANDBOX_REQUIRED`, then a line for `require-all`); the exit code does not change.

### `mcp`: which MCP servers the steps may reach

```yaml
name: design
mcp: [figma, docs]           # names as `claude mcp list` prints them
requires:
  mcp: [figma]
steps:
  - name: review
    mcp: []                  # this step: only the servers the workflow requires
```

It narrows the board's `WF_MCP_ALLOW` (every server while that is unset) and never widens it. A step's own list is used instead of the workflow's. Under an `mcp:`, the servers this workflow requires are always added, for its own steps only (a `when:` one only while its context key holds), and a server only another workflow requires is not reachable. A step under no `mcp:` keeps the board's list plus every server any workflow requires, as before.

- `[]` is none but the servers this workflow requires. Leave the key out to keep today's list: the board's list plus every required server.
- Spell a name as the board's list does: the two compare as written.
- A `sandbox: workspace` step gets no MCP server at all while the board sets no `WF_MCP_ALLOW`, whatever this list says.
- Enforced on `claude` and `gemini`; codex has no flag for it, so a codex step reaches every server its CLI loads. `wf doctor`'s `mcp_allow` rows show what each workflow gets and warn on those codex steps.
- It needs an engine that parses it: an older engine refuses the key and the workflow does not load. Floor the plugin release on the engine that ships it.

### `mcp_except`: keep one MCP server away

```yaml
name: qa
mcp_except: [device]         # every other server stays as it is
steps:
  - name: film
    mcp_except: []           # this step may use it
```

Use it when one lane or step must not start one server and the rest should stay as they are; an `mcp:` list would have to name every other server. A step's own list is used instead of the workflow's, and `[]` keeps nothing away.

- It wins over the board's `WF_MCP_ALLOW`, over an `mcp:` and over a server the workflow requires. A required server is still checked, and still holds the task while it is not ready.
- Write the server's full name as the agent CLI lists it (`plugin:p:s` for a plugin's server). The match is exact, and a name nothing defines changes nothing.
- Works on `claude` and `codex`. Gemini has no way to leave one server out, so the step still starts it, with a warning, unless an `mcp:` list or `WF_MCP_ALLOW` confines the step.
- A step is refused before it starts when its server could not be kept away: a claude step whose own `--settings` cannot be read, or a codex server with a `.` in its name.
- `wf workflow check` warns (`WARN_MCP_KEPT_AWAY`) where one place both names a server in `mcp:` and keeps it away.
- It needs an engine that parses it, as `mcp:` does.

### What is not a wait

A checkpoint (a person owes an answer) and a `blocked: true` state
(dependencies unresolved) are not waits: neither is bounded by
`max_wait_seconds`.

## Prerequisites (`requires`)

```yaml
requires:
  tools: [docker, git, gh]        # must be on PATH
  env: [GH_TOKEN]                 # must be set, after .env is loaded
  python:                         # the PATH python3 that hooks run under
    version: "3.10"               # quote it: unquoted 3.10 is the number 3.1
    modules: [yaml]
  hooks:
    - command: python3 "$WF_REPO_DIR/.workflow/hooks/check-docker.py"
```

These run once, before the first step of a run. A failure fails the task ("missing tool: docker", "missing env var: GH_TOKEN", "hook failed: ...") without spending a token. `python:` probes the `python3` on PATH (or the one `WF_HOOK_PYTHON` pins), never the engine's own interpreter, because that is what hooks run under.

`requires` can also list `mcp`, `skills` and `plugins`. Those are checked by the loop's harness on an interval, not once per run, and a task whose item is not ready is held before it starts rather than failed: `wf harness status --task <id> -w .workflow`.

```yaml
requires:
  mcp:
    - name: my-docs                # an MCP server the board's AI CLI must reach
      probe: search_docs           # optional: a tool it calls to prove the server answers
      fix: claude mcp add my-docs <url>    # shown to the person when it is not ready
    - name: my-device
      when: device_in_use          # raised by `exercise`'s pre hook, ended by its post hook
      steps: [exercise]            # only the start of these steps asks for it
  skills:
    - name: release-notes
      when: needs_notes            # only a task whose context.needs_notes is truthy needs it
  plugins: [my-tools]              # a bare name works too
```

`when:` is one bare context key, never a dotted path.

`steps:` goes on an `mcp` entry that has a `when`, when hooks of the named steps raise that key and end it: only their start asks for the server, so a key a stopped step left up does not hold the whole task. Each name is a step that starts an AI. On Codex and Gemini no start asks.


## Hooks

A hook gets a JSON context on stdin and may print one JSON object on stdout.

```python
# .workflow/hooks/require-findings.py — a post hook on a review step
import json, os, sys

ctx = json.load(sys.stdin)
path = os.path.join(ctx["step_cwd"], "review_findings.json")
if not os.path.exists(path):
    print(json.dumps({"message": f"Write your findings to {path} before you finish."}))
    sys.exit(1)
sys.exit(0)
```

**Context keys.** Every hook on a task gets `schema`, `event`, `step_name`, `agent`, `backend`, `task_id`, `task_file`, `task_state`, `workspace_dir` and `repo_dir`, and, only when there is one, `worktree_path`, `repos_touched`, `bundle_dir` (the installed bundle the run uses) and, on a board with fleet workers, `place` and `worktree_place` (where the hook runs and where the worktree is): read those with `.get`. A step's pre and post hooks add `step_cwd` and `declared_backend` (an `on_init` hook has no `step_cwd`). A post hook adds `success`, the token and cost fields, `task_state_before`, `task_blocked_by_before` and `agent_output`, the agent's final answer, and `hook_evidence_key`: the `context` key where the hook may keep what it proved for its own later run, one entry per check. No AI step can write there. An older engine does not send it: then keep nothing. `on_state_change`, `on_checkpoint`, `on_terminal` and `on_unblock` hooks get `task_state_before` too, and `on_init` gets `run_resumed: true` when the run continues an earlier one. **Env vars:** `WF_REPO_DIR`, `WF_WORKSPACE_DIR`, `WF_STEP_CWD` and `WF_WORKTREE_PATH` (when the matching key is there), and the workflow's `env:`.

| Exit | Meaning |
|---|---|
| `0` | pass |
| `1` | fail: the step fails and `on_fail` applies. An `on_init` failure fails the run |
| `2` | not ready, ask again: the task waits (on `on_init`, pre hooks and post hooks; in a parallel group a post hook's 2 is a failure) |

- **stdout keys.** `message` goes to the agent on the retry. On exit 2, `holder` names who the task queues behind, `needs_person: true` says only a person can clear it, and `lock` names a file in the board's `.locks/` folder: the task waits only while that lock is held. On a post hook's refusal, `fixable: true` says the work stands and only its record is wrong: the agent gets one turn to fix it and the post hooks run again. On exit 0, `warning` is a note kept on the run log.
- **Timeouts.** 30 s unless the entry sets `timeout_seconds`. A timeout is retried twice, then treated as a wait, never a failure.
- **A script that cannot be opened is a failure**, even though `python3 missing.py` exits 2.
- **`on_init` failures.** After one `on_init` failure, `wf loop` holds all dispatch for 20 cycles instead of failing the next task the same way; the hold then lifts by itself.
- **A post hook that waits** sends the step back to run again on the next dispatch; if nothing changed (the git heads and the landed state), only the post hooks run again.

**Lifecycle hooks** (workflow-level `hooks:`):

- `on_init` — once, before the first step. Setup: a lock, a worktree. It can fail the run (1) or make it wait (2). Entries marked `preflight: true` only check whether a run can start and must come first; `wf doctor --onboarding` runs them.
- `on_terminal` — the task reached any terminal state.
- `on_checkpoint` — the task reached a checkpoint.
- `on_state_change` — every state change.
- `on_unblock` — a `blocked_by` release moved the task.

Hooks are where validation and integration live: contracts between steps, `gh` calls (labels, PR comments), notifications, database checks.
