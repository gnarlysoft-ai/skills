# Recipes: a workflow of your own, without wf-toolkit

wf-toolkit's lanes give a board worktrees, PRs, a test gate, review findings and memos. A team that writes its own workflows builds the same pieces from the engine and `wf_sdk`, the developer kit every hook can `import`. This page is one plugin that has all five, and each part can be used alone:

1. [A worktree per task](#a-worktree-per-task): `hooks/worktree.py`
2. [A plan memo with questions for a person](#a-plan-memo): `hooks/memo.py`
3. [A test gate](#a-test-gate): `hooks/test-gate.py`
4. [Review findings that must agree with the verdict](#review-findings): `hooks/review-findings.py`
5. [Publish a PR, checked by the hook, not the agent's word](#publish-a-pr): `hooks/pr-open.py`

Every file below is tested as written: the engine's test suite lays the files over `wf plugin init`'s output, installs the plugin on a throwaway board and runs a task through every step with a stand-in agent. Field details are in [workflow-yaml.md](workflow-yaml.md). `wf --sdk-path` prints the kit's folder, and each module there documents its calls.

## Set it up

```bash
wf plugin init my-flow --output <dir>      # <dir>: a plugins folder outside the repo
```

Add the files on this page under `<dir>/my-flow/`, then commit, assemble and install them as SKILL.md's steps 5 and 6 say. The board needs `git` and `gh` (signed in), and its test command in `<ws>/.env`:

```bash
TEST_COMMAND=<the command that runs your tests, from the repo root>
```

A hook runs with `python3` from PATH. The engine puts `wf_sdk` on its `PYTHONPATH`, and these hooks use nothing else beyond the standard library.

## The workflow

`plan` writes a memo and stops for a person. `implement` builds in the task's own worktree and the test gate checks it. `review` returns findings, and `fix` loops until the review is clean. `publish` opens a PR and stops for the sign-off.

**`workflows/feature.yaml`**

```yaml
name: feature
description: Plan, build in a worktree of its own, test, review, open a PR, then a person signs off.
initial_state: pending
max_retries: 3

env:
  TEST_COMMAND: ""          # no default: set it in <ws>/.env
  BASE_BRANCH: main         # what a task's branch starts from
requires:
  tools: [git, gh]
  env: [TEST_COMMAND]

hooks:
  on_init:                  # before every run: make or reuse the task's worktree
    - command: python3 "$WF_WORKSPACE_DIR/hooks/worktree.py"
      timeout_seconds: 120
  on_terminal:              # the task ended: remove its worktree, keep its branch
    - command: python3 "$WF_WORKSPACE_DIR/hooks/worktree.py"
      timeout_seconds: 120

render:
  - type: findings
    from: review_findings[]
    label: Review findings

states:
  - name: pending
  - name: planned
    checkpoint: true
    on_approve: ready
    on_reject: pending
  - name: ready
  - name: implemented
  - name: changes-requested
  - name: approved
  - name: pr-open
    checkpoint: true
    on_approve: done
    on_reject: changes-requested
  - name: done
    terminal: true
  - name: failed
    terminal: true

steps:
  - name: plan
    agent: planner
    trigger: pending
    transitions_to: [planned]
    description: >
      Read the task. Write your plan as a wf.memo/1 document to memo.json in
      your working folder: a markdown block with the plan, and a question
      block (with an id and a recommendation) for each decision only a person
      can make. Then set the state to planned.
    hooks:
      post:
        - command: python3 "$WF_WORKSPACE_DIR/hooks/memo.py"
    on_fail: RETRY

  - name: implement
    agent: developer
    trigger: ready
    transitions_to: [implemented]
    description: >
      Build the change the plan describes, following the Operator Feedback.
      Commit it on the current branch. Then set the state to implemented.
    hooks:
      post:
        - command: python3 "$WF_WORKSPACE_DIR/hooks/test-gate.py"
          timeout_seconds: 1800
    on_fail: RETRY

  - name: review
    agent: reviewer
    trigger: implemented
    backend: claude           # set codex or gemini here for a second opinion
    transitions_to: [changes-requested, approved]
    description: >
      Review the branch's commits against BASE_BRANCH. Write your findings to
      review_findings.json in your working folder: a JSON list of
      {category, path, line, body}, category A (must fix), B or C; [] when
      clean. With any A finding set the state to changes-requested, else to
      approved.
    hooks:
      post:
        - command: python3 "$WF_WORKSPACE_DIR/hooks/review-findings.py"
    on_fail: RETRY

  - name: fix
    agent: developer
    trigger: changes-requested
    transitions_to: [implemented]
    description: >
      Fix each category A finding in review_findings in the task file, and
      any feedback a person left. Commit. Then set the state to implemented.
    hooks:
      post:
        - command: python3 "$WF_WORKSPACE_DIR/hooks/test-gate.py"
          timeout_seconds: 1800
    on_fail: RETRY

  - name: publish
    agent: publisher
    trigger: approved
    transitions_to: [pr-open]
    description: >
      Push the current branch to origin and open a pull request into
      BASE_BRANCH with `gh pr create`, its body summing up the change. Then
      set the state to pr-open.
    hooks:
      post:
        - command: python3 "$WF_WORKSPACE_DIR/hooks/pr-open.py"
    on_fail: RETRY
```

Every agent a step names needs a prompt. The step's `description:` already says what to do there, so a prompt only says who the agent is:

**`prompts/planner.md`**

```markdown
You plan changes to this repository. You read code and write plans; you never change code.
```

**`prompts/developer.md`**

```markdown
You are a careful developer. Make the smallest change that does the job, test it, and commit it.
```

**`prompts/reviewer.md`**

```markdown
You review changes for bugs, missing tests and unclear code. You never change code yourself.
```

**`prompts/publisher.md`**

```markdown
You publish finished work: push the branch and open its pull request. You never change code.
```

## A worktree per task

Each task gets its own checkout, so two tasks never share files. Every step runs in the folder `context.worktree_path` names, so the hook only has to make the worktree and write that key. `on_init` runs before every run, so the hook reuses a worktree it already made. On `on_terminal` the same file removes the worktree and keeps the branch.

**`hooks/worktree.py`**

```python
"""on_init: give the task a git worktree of its own. on_terminal: remove it."""
import os
import subprocess
from pathlib import Path

from wf_sdk import hook, tasks

ctx = hook.context()
task_id, repo = ctx["task_id"], Path(ctx["repo_dir"])
path = Path(ctx["workspace_dir"]) / "worktrees" / task_id


def git(*args: str) -> subprocess.CompletedProcess:
    return subprocess.run(["git", "-C", str(repo), *args], capture_output=True, text=True)


if ctx["event"] == "on_terminal":
    if path.is_dir():
        git("worktree", "remove", "--force", str(path))
    hook.passed()

if not path.is_dir():
    branch = f"wf/{task_id}"
    if git("rev-parse", "--verify", "--quiet", f"refs/heads/{branch}").returncode == 0:
        made = git("worktree", "add", str(path), branch)
    else:
        made = git("worktree", "add", "-b", branch, str(path), os.environ.get("BASE_BRANCH") or "main")
    if made.returncode != 0:
        hook.failed(f"git worktree add failed: {made.stderr.strip()}")
    tasks.set(task_id, "branch", branch)
if ctx.get("worktree_path") != str(path):
    tasks.set(task_id, "context.worktree_path", str(path))
hook.passed()
```

- The worktree sits in the board's own `worktrees/` folder. Add the board folder to the repo's `.gitignore` if `git status` lists it.
- A step that must run in the main checkout instead says `cwd: main`.
- A step with `sandbox: workspace` refuses a checkout that holds the board folder, as the main checkout does. A task worktree does not hold it, so sandboxed steps can run here. Such a step records commits with `wf task patch`, not `git commit`, and cannot push or open the PR itself, so leave `publish` unsandboxed.

## A plan memo

A memo is the page a person reads at a checkpoint: prose, tables, verdicts, and question blocks they answer on the dashboard's memo tab. Their answers reach the next agent's prompt as `## Operator Feedback`. The planner writes `memo.json`. The hook checks it with `wf memo validate`, attaches it to the task as `context.memo` and removes the file, so it is never committed.

**`hooks/memo.py`**

```python
"""post hook: check the agent's memo.json and attach it to the task."""
import json
import subprocess
from pathlib import Path

from wf_sdk import hook, tasks

ctx = hook.context()
src = Path(ctx["step_cwd"]) / "memo.json"
if not src.is_file():
    hook.failed(f"Write your plan as a wf.memo/1 document to {src} before you finish.")
check = subprocess.run(["wf", "memo", "validate", str(src)], capture_output=True, text=True)
if check.returncode != 0:
    hook.failed(f"{src.name} is not a valid wf.memo/1 document:\n{(check.stdout + check.stderr)[-2000:]}")
tasks.set(ctx["task_id"], "context.memo", json.loads(src.read_text()))
src.unlink()
hook.passed()
```

A question block is `{"type": "question", "id": "<id>", "label": "...", "value": {"prompt": "...", "options": [...], "recommendation": "..."}}`. The other block types are `markdown`, `link`, `kvp`, `findings`, `image`, `video`, `diff`, `json`, `child_tasks`, `section`, `verdict`, `table` and `heading`; every block needs a `label`, and `wf memo validate` names what is wrong with any of them. A failing post hook's `message` goes to the retried agent, so a broken memo is fixed by the agent that wrote it.

## A test gate

The agent saying "tests pass" is not proof. The hook runs the board's `TEST_COMMAND` in the step's folder. A red run fails the step, and the end of its output goes to the retried agent.

**`hooks/test-gate.py`**

```python
"""post hook: run the board's TEST_COMMAND where the step ran; red fails the step."""
import os
import subprocess

from wf_sdk import hook

ctx = hook.context()
command = os.environ.get("TEST_COMMAND", "").strip()
if not command:
    hook.failed("TEST_COMMAND is not set: add it to the board's .env.")
run = subprocess.run(command, shell=True, cwd=ctx["step_cwd"], capture_output=True, text=True)
if run.returncode != 0:
    tail = (run.stdout + run.stderr)[-3000:]
    hook.failed(f"The tests failed (exit {run.returncode}). Fix them; the end of the output:\n{tail}")
hook.passed()
```

Give the hook entry a `timeout_seconds` longer than the suite takes: the default is 30 seconds, and a hook that times out makes the task wait instead of failing it.

## Review findings

The reviewer writes `review_findings.json`. The hook checks the shape, checks that the verdict agrees with the findings (any category A means `changes-requested`), stores them on the task with `wf task findings`, and removes the file. The dashboard shows them through the workflow's `render:` panel, and the `fix` step reads them from the task file.

**`hooks/review-findings.py`**

```python
"""post hook: the review's findings must be well formed and agree with its verdict."""
import json
import subprocess
from pathlib import Path

from wf_sdk import hook

ctx = hook.context()
path = Path(ctx["step_cwd"]) / "review_findings.json"
if not path.is_file():
    hook.failed(f"Write your findings to {path} (a JSON list, [] when clean) before you finish.")
try:
    findings = json.loads(path.read_text())
except ValueError as e:
    hook.failed(f"{path.name} is not JSON: {e}")
if not isinstance(findings, list):
    hook.failed(f"{path.name} must hold a JSON list of findings.")
bad = [i for i, f in enumerate(findings)
       if not isinstance(f, dict) or f.get("category") not in ("A", "B", "C")
       or not isinstance(f.get("path"), str) or not isinstance(f.get("body"), str)]
if bad:
    hook.failed(f"Findings {bad} need category A, B or C, a path and a body.")
blocking = sum(f["category"] == "A" for f in findings)
want = "changes-requested" if blocking else "approved"
if ctx["task_state"] != want:
    hook.failed(f"{blocking} category A finding(s), so the state must be {want}, not {ctx['task_state']}.")
stored = subprocess.run(["wf", "task", "findings", ctx["task_id"], "--file", str(path),
                         "-w", ctx["workspace_dir"]], capture_output=True, text=True)
if stored.returncode != 0:
    hook.failed(f"wf task findings failed: {stored.stdout}{stored.stderr}")
path.unlink()
hook.passed()
```

A reviewer on another backend (`backend: codex` or `gemini` on the `review` step) catches what the builder's model misses.

## Publish a PR

The publisher pushes and runs `gh pr create`. The hook asks `gh` whether an open PR exists for the branch and records it as `context.pr_urls`, so the dashboard links it. A person's Approve at `pr-open` is refused while that PR is not merged (`--force` overrides and is recorded), so the sign-off comes after the merge.

**`hooks/pr-open.py`**

```python
"""post hook: an open PR must exist for the task's branch; record it on the task."""
import json
import subprocess
from pathlib import Path

from wf_sdk import hook, tasks

ctx = hook.context()
cwd = ctx["step_cwd"]
branch = subprocess.run(["git", "branch", "--show-current"], cwd=cwd,
                        capture_output=True, text=True).stdout.strip()
view = subprocess.run(["gh", "pr", "view", branch, "--json", "url,state"], cwd=cwd,
                      capture_output=True, text=True)
if view.returncode != 0:
    hook.failed(f"No pull request for {branch}: push it and run gh pr create. gh said: {view.stderr.strip()}")
pr = json.loads(view.stdout)
if pr["state"] != "OPEN":
    hook.failed(f"The pull request for {branch} is {pr['state']}, not open: {pr['url']}")
tasks.set(ctx["task_id"], "context.pr_urls", {Path(ctx["repo_dir"]).name: pr["url"]})
hook.passed()
```

## Test a hook

`wf_sdk.testing` runs a hook the way the board does, on a throwaway board, with no agent. Put the kit on `sys.path` in your tests' `conftest.py`:

```python
import subprocess, sys
sys.path.insert(0, subprocess.run(["wf", "--sdk-path"], capture_output=True,
                                  text=True, check=True).stdout.strip())
from wf_sdk.testing import wf_board  # noqa: F401  (the pytest fixture)
```

Then a test:

```python


def test_a_wrong_verdict_fails(wf_board, tmp_path):
    (tmp_path / "review_findings.json").write_text('[{"category": "A", "path": "x.py", "body": "broken"}]')
    run = wf_board.run_hook("hooks/review-findings.py", event="post_step", step="review",
                            context={"task_id": "T1", "task_state": "approved", "step_cwd": str(tmp_path)})
    assert run.exit_code == 1 and "changes-requested" in run.answer["message"]
```
