---
name: workflow-engine-setup
license: MIT
description: >
  Set up the Workflow Engine on a machine: a fresh Linux dev box (a cloud VM
  such as EC2) or a Mac. Opens with one short interview (at most two rounds of
  four questions) whose answers go into one answers file; its last question
  is what else the person needs, matched against the engine's feature
  catalog and shown as what it can do now, later, or not. Downloads the
  engine's installer with the user's own GitHub sign-in and runs its two
  passes: the machine pass installs the engine, then, once a board exists for
  one repository (shared lanes, the GitHub extension and a project plugin, or
  a plugin of the user's own, started from the starter workflow), the board pass applies the
  answers and installs everything the lanes declare and the board's
  services. The user writes secrets themselves,
  and the board pass is run again until `wf doctor --onboarding` signs the
  board off green or every remaining need is named with its fix. Use when
  someone asks to install, set up, onboard, or copy a Workflow Engine board
  onto a machine.
---

# Set up the Workflow Engine

You are setting up the Workflow Engine on the machine this shell runs on. Work
through the steps **in order**. Every step ends with a **Verify** command; do
not start the next step until it passes.

The engine installs itself. Its installer has two passes: the **machine pass**
(the release's installer package, step 2) installs the engine, and the **board
pass** (`wf setup install --board`, step 4) installs everything a board's lanes
declare, then the board's services, and finishes on `wf doctor --onboarding`.
You run the two passes, make the board between them, and pass on what they
say. You install nothing they install, and you grade nothing yourself: the
finish line is step 6, the board pass's own verdict.

Every decision that is the user's is asked once, in the interview before step
1, and written into one answers file that `wf plugin new` and the board pass
read (step 3c).

## Rules

- **Never ask for a secret in the chat.** No token, password, API key or
  private key is typed into this conversation, echoed, logged or written by
  you. Step 5 gives the user a command they run themselves.
- **Never print a config or credentials file**, whole or in part: an env file,
  an MCP or agent CLI config, a `git diff` of one. "Keys only" through a text
  filter (`sed`, `grep`, `awk`) counts as printing it: a filter that does not
  match prints the secret, and the same filter behaves differently on macOS
  and Linux. To learn what such a file holds, list its key names with a parser
  (the block below these rules), never its lines. When that block refuses a
  file, ask the user what it holds; do not read it another way.
- **If you see a secret anyway, say so at once.** Name the file and the key,
  never the value, and tell the user to rotate it. A token that reached this
  conversation stays in its transcript.
- **The installer is one consent.** Ask once, before the machine pass runs
  (step 2): say what both passes install as this user, then wait for a yes.
  That yes is the consent to every per-user step of both passes, re-runs
  included: running the board pass is that consent, so do not ask again item
  by item. An admin step (a system package, an apt source, on Linux the
  updater's files and keeping user services running after logout, or Homebrew's
  own installer on a Mac without it, which runs `sudo` itself) runs only after
  one yes to the plan that printed it: a pass with any comes back with one
  `consent` need. Show every admin command of that plan (each action with
  `admin: true`), say what it changes, and run the need's command (it carries
  `--yes <plan id>`) only once the user says yes; never give a `--yes` they did
  not. A `password` need is theirs to run in their own terminal, where `sudo`
  asks for their password (which never comes into this chat). An `admin` need
  (no admin rights for this user, or a `wf.env` already there that a person
  must edit) carries its exact command: show it and let them, or the machine's
  owner, run it.
- **Ask the user's decisions once, in the interview** (the next section),
  before anything is installed and never one by one later (the exceptions
  are step 3f's question, the offers in "A GitHub App for the board" and
  "Optional: sign the board's MCP servers in as the board", and the offers in
  "Optional: Design my dashboard" and "Optional: Write down what the repository
  protects"): which agent CLI
  (backend), models and effort the lanes run on, and turning on pollers or
  intake. Installing the board's services (the loop and a dashboard that is
  writable: it saves settings and answers checkpoints) comes with the board
  pass, so with the installer's one yes. Only the disk is asked when it comes
  up: any install over about 500 MB, or any install at all while the disk is
  more than 90% full. Say what each choice does and what it costs, then wait.
  The one other question is step 3f's, about what the project's audit found.
- **Read the engine that is running.** To read engine code, use the interpreter
  in the first line of `command -v wf` (`head -1 "$(command -v wf)"`). A machine
  can hold older engine copies (an install from before the versioned layout, a
  previous version directory) that answer differently.
- **Never put a broad personal token into a service file** (for example
  `gh auth token` into a LaunchAgent or a systemd env file) to satisfy a doctor
  row. If doctor requires a token and nothing on the board reads it (check the
  workflow that declares it and that workflow's hooks and prompts), stop and
  report it as a defect with the workflow's name; do not work around it. A
  board's own `GH_TOKEN` is a least-privilege token the user makes, in the
  board env file (step 5).
- **Never touch another board.** If `wf` is already installed or the machine
  already has boards (`wf host --json` lists them), tell the user what you
  found and ask how to proceed before step 2. Never restart, reinstall or
  remove another board's services. The installer refuses to move an engine
  that a board runs from or an updater owns: never work around a refusal.
- **Never read or copy from another board.** Not another board's config,
  plugin or tasks, not the desktop app's `boards.json`, not shell history, not
  another project's agent memory, and write nothing into any of them. This
  board's values come from the interview's answers and from this repository. The
  one exception is a profile the user hands you (the profile section after
  step 3).
- **Stop at user steps.** Signing in to GitHub, signing in to the agent CLI,
  typing secrets and running an admin command are the user's. Say exactly what
  to run and wait.
- **Keep the project plugin in a git repository the user owns.** It holds the
  board's lane settings, so the user must be able to find, review and back it
  up. The interview asks where it goes; never put it under an application-data
  or cache directory, and never leave it untracked.
- **Verify after-merge steps before you hand them over.** Any command you give
  the user to run after a PR or a merge (`git switch`, `git pull`, a cleanup)
  must be proven safe in this repository first: check what it would overwrite
  or delete, local files git does not track included. A branch switch or a
  pull can overwrite or delete a local file the two sides track differently
  (a local `.mcp.json`, for one).
- **Never say "done" on your own word.** Done means the board pass exits 0
  (step 6), or every remaining need is named with its fix and who owes it.
- **Report the outcome, not the mechanism.** The last thing you tell the user
  is whether a task can run end to end on this board, or what stops it and who
  owes the fix. "Services active" or "pollers ok" does not answer that.
- **Report the installer verbatim.** Show each need's `detail` and `command`
  as the engine wrote them. A doctor row comes through as a need named
  `doctor.<code>`, carrying doctor's own fix.

Listing the key names of a config file without printing a value. It reads
JSON, and a file in which every line is one plain `NAME=VALUE` (blank and `#`
lines apart). It refuses anything else (TOML, YAML, INI, JSON that does not
parse, a value that runs over several lines, a `NAME=` with nothing after it):
it exits 1 and shows nothing from the file, because guessing at the format is
how a value gets printed.

```bash
python3 - path/to/file <<'PY'
import json, re, sys
text = open(sys.argv[1]).read()
# One assignment on one line: the value is quoted and closed, or has no quote and no backslash.
# A bare value is never empty and never starts with "=": a token padded with "=" reads as NAME=.
assignment = re.compile(r"""(?:export\s+)?([A-Za-z_][A-Za-z0-9_]*)=(?:"[^"]*"|'[^']*'|[^"'\\=][^"'\\]*)""")
def json_names(value, prefix=""):
    if isinstance(value, dict):
        for key in value:
            yield prefix + str(key)
            yield from json_names(value[key], prefix + str(key) + ".")
def line_names(text):
    for number, line in enumerate(text.splitlines(), 1):
        line = line.strip()
        if line and not line.startswith("#"):
            found = assignment.fullmatch(line)
            if not found:
                sys.exit(f"refused: line {number} is not one plain NAME=VALUE; nothing from this file is shown")
            yield found.group(1)
try:
    names = list(json_names(json.loads(text)))
except ValueError:  # not JSON: every line must be an assignment, or no name is printed
    names = list(line_names(text))
print("\n".join(names))
PY
```

## The interview

Before step 1, and before anything is installed, hold one short interview: at
most **two rounds of at most four questions**. Every decision that is the
user's is in it, so nothing is asked again later in the run, and nothing in it
is something you can detect or derive. The answers go into the settings file
(the next section); step 3c writes them into the one answers file that
`wf plugin new --answers` and the board pass (`wf setup install --board
--answers`, step 4) read.

**How to ask.** Use your agent's structured question tool if it has one (in
Claude Code, AskUserQuestion); otherwise ask in plain text, one question at a
time. Ask round 1, then round 2. Every question offers its choices with the
recommended one first, and always takes free text instead; when a choice needs
a value (a name, an address, a percent), the free text carries it.

**With the user's own workflows** (answer 1), only questions 1, 4, 7 and 8
apply, and of 4 only the week: the workflows they write name their own AI CLI.
Questions 2, 3, 5 and 6 set up the shared lanes, so round 2 is questions 7 and
8 alone. A tool that asks round 1 at once still shows 2 and 3: say in each
that it is for the shared lanes only, and leave its answer out of the settings
file.

**Look first; this changes nothing.** Run it before round 1, so that no
question asks what the machine already says:

```bash
uname -s; uname -m
for t in gh git python3 curl uv claude codex gemini wf; do printf '%-8s ' "$t"; command -v "$t" || echo MISSING; done
df -h "$HOME"
gh auth status
git config --global user.name || echo "MISSING: git user.name"
git config --global user.email || echo "MISSING: git user.email"
git rev-parse --show-toplevel && gh repo view --json nameWithOwner --jq .nameWithOwner
command -v wf && wf --version && wf host --json
```

If `wf` is already installed or `wf host --json` lists boards, the rule on
other boards applies first: tell the user what you found and ask how to go on.

**A web app.** From the same look, decide whether the repository is a web app,
without asking: a `package.json` with a web framework among its dependencies
and a dev script (`dev`, or a `start` that serves the pages), or a
server-rendered app with a start command its README, Procfile or Makefile
names. When it is, read from its own files the dev command, the port it
listens on (the script's flags, the framework's config, else the framework's
documented default), the test command, the screen sizes its browser tests
already use, and how a person signs in: no sign-in, a user and password form,
a login route that exists only in development, or a saved signed-in browser
session its browser tests already load. Question 3 then offers the web-app
starter.

### Round 1: the board

1. **Which repository does the board work on, whose workflows does it run,
   and where do its lanes live?**
   - *Use the shared lanes, on the repository this session runs in*
     (recommended, when the look found one): ready-made workflows that
     develop, review and publish its changes, tested with the command its own
     files name, in `~/wf-plugins`; show its `owner/name` and that command in
     the choice
   - *I'll write my own workflows, on the repository this session runs in*:
     no shared lanes; a plugin of the user's own, in `~/wf-plugins`, starts from the starter
     workflow and holds the workflows they write once the board is set up (step 6)
   - *Use the shared lanes, on another repository of the user's*: its
     `owner/name`, cloned in step 3a
   - *I'll write my own workflows, on another repository of the user's*: its
     `owner/name`, cloned in step 3a
   - Free text: another repository with its test command; or another lanes
     folder, which must be a folder of the user's in a git repository they
     own, never an application-data or cache directory. Either one says
     whether it takes the shared lanes or the user's own workflows.
2. **Where does the board's work come from, and whose pull requests does it
   watch?** Several may be chosen. With no tracker chosen, the work is the
   tasks made on the board, and no tracker is polled.
   - *Watch the pull requests of the repositories it works in* (recommended):
     show them, the board's repository and any other `owner/name` typed here.
     The board reruns a failed check once, then starts a task to fix it, and
     starts one task per pull request to answer its unresolved review
     comments, so each repository listed spends agent runs. Not chosen, the
     board watches no pull requests, and its Red CI fixer and Review comments
     checks stay off
   - *Labelled GitHub issues*: of the board's repository, and of any other
     `owner/name` typed
   - *Jira issues*: the site address, the account email and the project key,
     typed (the API token is a secret, written in step 5)
   - Free text: the repositories or the Jira project, as above, or other
     `owner/name` repositories whose pull requests it watches.
3. **When does the board test the work (the QA stage)?** Developing,
   reviewing and publishing always run; this is the check of the running app.
   - *Later* (recommended): no test environment yet; finished work reads
     deferred until the user sets one up, and the board says when it sees one
   - *Now*: a test environment is up; its address, typed
   - *Never*: there is nothing to test after merge (a library, a CLI, scripts)
   - Free text.

   When the look found a web app (above), and only then, offer this choice
   first, as the recommended one, and Later loses its (recommended) mark:
   *Before the merge, on the app's own dev server, with the web-app starter*
   (recommended): QA starts the app from each task's branch, tests it in a
   browser, and puts its result and proof videos on the pull request, which a
   person merges. In the choice, show what the look found, for the person to
   confirm: the dev command, its port, the test command, the screen size
   screenshots are taken at, and how QA signs in. Only what the look could not
   find is asked, and the free text carries it. For how QA signs in, ask only
   what its method needs: `none` nothing, `form` the NAMES of the two
   variables that hold the test account (never their values: the user writes
   those in step 5), `dev-endpoint` the dev-only login route, `session` the
   path of the saved signed-in browser session. Any other choice is today's
   path, with no starter.
4. **Which AI CLI may the board use, and how much of its plan's week?** Its
   account (a plan with a weekly limit, or an API key billed per token) is the
   user's own sign-in, step 5. The board can read only Claude Code's week
   today: with `codex` or `gemini` the percent is saved but slows nothing down,
   so say that when the answer is one of them.
   - *The AI CLI already signed in here, slowing down at 80% of its week*
     (recommended): past that line, only work already begun or put first
     starts
   - *That CLI with no limit*: for an API-key account, which has no weekly
     meter
   - *Another AI CLI the look found* (`claude`, `codex` or `gemini`), slowing
     down at 80%
   - Free text: the CLI, and another percent from 1 to 100, or 0 for no
     limit.

### Round 2: the AI and how hands-off

5. **Which model and effort do the lanes run on?** They decide what every task
   costs, so they are the user's answer, never your pick. In the question,
   offer EVERY model and effort level the chosen CLI accepts, read from its
   own help (`claude --help` lists `--effort` as low, medium, high, xhigh,
   max), never a shortlist of your own; the value is passed to the CLI as
   typed.
   - *Its most capable model, at high effort* (recommended; `high` only where
     the CLI takes an effort level): say what that costs against the week
   - *A lighter model, at medium effort*: cheaper, for simpler work
   - Free text: any model and effort from those lists.

   The effort becomes the board's level for that model's family
   (`WF_MODEL_EFFORT`), so every run on it starts there. Gemini CLI has no
   effort option: ask only for the model.
6. **What may the board do on its own?** Several may be chosen; what is not
   chosen stays a person's act.
   - *Keep the shared lanes up to date* (recommended): each new lanes release
     is installed when no agent runs
   - *Answer its own checkpoints with the memo's recommendation* (autopilot;
     it never merges)
   - *Start new tracker items without my Approve*, where the tracker vouches
     for them (offer it only when round 1 chose a tracker)
   - *Merge a pull request once every check passes*: the board pass then
     names the command that turns it on, for the user to run
   - Free text.

   With the web-app starter (answer 3), offer neither autopilot nor merging,
   and write `no` for both: if the person asks for either, say in one sentence
   that this starter keeps a person before every merge, and leave both off.
7. **Who else sees the board, and from where?** Several may be chosen.
   - *Only me, from my own computer* (recommended): an SSH tunnel or the
     desktop app ("Reach the dashboard from your other devices", at the end)
   - *Read-only viewers too*: their names, typed
   - *From my phone and other devices too*: over the tailnet, each person
     signing in with their Tailscale login (the same section)
   - Free text.
8. **What else do you need the board to do?** Ask it open, last: the tools,
   trackers, platforms or kinds of work they need beyond the choices above.
   The needs list (below) answers it.
   - *Nothing else for now* (recommended): the interview ends here
   - *Show me what it can do first*: read the catalog (below), show its
     areas, then ask this question again
   - Free text: each need, in their own words.

**The needs list.** Each need answer 8 names goes on it, and so does a
free-text answer to an earlier question that none of its choices covers
(another tracker or AI CLI, say); that question still takes one of its own
choices for the settings file.
With no need, there is no list. Otherwise match each need against the engine's
own feature catalog, `docs/features.md` in the engine's repository, and never
answer from memory. Nothing is installed yet, so read it with the user's `gh`
sign-in:

```bash
gh api "repos/gnarlysoft-ai/workflow-engine/contents/docs/features.md?ref=main" \
  -H "Accept: application/vnd.github.raw" > ~/.wf-setup-features.md
```

If `gh` is not signed in yet or prints `Not Found`, say the list comes after
GitHub access (step 1a) and show it there. Then show one short list, each need
under one of three headings, written as what it asks for, in plain words:

- **Can now:** an entry does it (Shipped, Behind a setting, or the part of a
  Partial entry that works): how, in one line, from its **Use** line, naming
  the setting when it is behind one.
- **Later:** the catalog has it under "Not shipped yet", or as what a Partial
  entry says is missing: planned, with its issue number when the catalog
  names one.
- **Can't:** no entry covers it: not something the engine does.

The list is shown and stops there. Never send it, or anything else, on your
own, and never put the repository's name or any task's text in a report.
Sending the Later and Can't lines to the engine's makers, after the person's
yes, comes in a later release of this skill; until then nothing leaves this
machine.

**Never asked: detect or derive it.** The OS and CPU, the repository's stack,
its default branch and, when its own files name one, its test command (its
README, CLAUDE.md or AGENTS.md, its CI config, `package.json` `scripts.test`,
a Makefile), whether it is a web app and what the look reads from one (above:
its dev command, port and screen sizes, and how QA signs in when its files
show it), an existing `gh`
sign-in, the CLIs installed, a git identity already set (a missing one is the
user's to set in their own terminal, like a sign-in: step 3a), the dashboard
port (the first free one from 8787), the engine version (step 1b), and every
Claude Code plugin, skill, MCP server, CLI and tool the lanes declare: the
board pass derives those from the lanes, so they are never asked and never
listed here. Whether a task designs its screens first is not asked either: it
is answered per task (when the task is made, at its route review, or by the
GitHub or Jira extension's design label), and no board-wide answer has a reader.

**Where each answer goes.** Each answer is a variable of the settings file,
and step 3c (3e for two of them) turns it into a key of the answers file,
which the reader named after it applies:

| Answer | Settings file | Answers file key: its reader |
|---|---|---|
| 1, the repository | `REPO_DIR`, `BOARD`, `TEST_COMMAND`, `GITHUB_REPOS` | `plugin.test_gate_command` and `plugin.base_branch`: `wf plugin new`; `integrations.github.config.GITHUB_REPOS`: the board pass |
| 1, the lanes folder | `PLUGINS_DIR` | none: where step 3 puts the lanes, the project plugin and the answers file |
| 1, whose workflows | `LANES` | none: step 3c reads it. `shared` scaffolds the project plugin on the shared lanes (`wf plugin new`); `own` scaffolds a plugin with a starter workflow (`wf plugin init`) and writes only what a board without the shared lanes reads (below) |
| 2, where work comes from | `TRACKERS`, `GITHUB_REPOS`, `JIRA_SITE`, `JIRA_EMAIL`, `JIRA_PROJECT` | `integrations.github` (its poller and intake on or off) and `integrations.jira` (step 3d installs it): the board pass |
| 2, pull requests watched | `PR_REPOS` | `settings.WF_PR_REPOS`, the repositories comma-separated (`owner/name`), which the shared lanes' pull-request pollers scan: the board pass. Empty writes nothing, so the board watches no pull requests |
| 3, the web-app starter | `STARTER`, `DEV_COMMAND`, `DEV_PORT`, `CAPTURE_VIEWPORT`, `QA_AUTH_METHOD`, and what the method needs: `QA_AUTH_USER_ENV` and `QA_AUTH_PASS_ENV`, `QA_AUTH_ENDPOINT` or `QA_AUTH_STORAGE_STATE` | the starter's blanks in `plugin` (`dev_server_command`, `dev_server_port`, `capture_viewport`, `qa_auth_*`): `wf plugin new --starter`; the starter's own `settings`, beside the interview's, which win: the board pass. With it, `QA` is `now` with the dev server's own address, and merging and autopilot stay off whatever answer 6 says |
| 3, QA | `QA`, `QA_URL` | now and never: `settings.WF_QA_APPLICABLE` (the board pass) and `plugin.qa_applicable`, `plugin.qa_base_url_default` (`wf plugin new`); later: only `stages_deferred`, every optional stage the installed lanes declare (step 3e), since the deferral alone holds QA off and `wf stage undefer` hands the choice back to `WF_QA_APPLICABLE` |
| 4, the AI CLI | `BACKEND` | `plugin.backend_default`: `wf plugin new` |
| 4, the week | `THROTTLE` | `settings.WF_BUDGET_THROTTLE_PCT` (0 is off): the board pass |
| 5, model and effort | `MODEL`, `EFFORT` | every `plugin.model_*`: `wf plugin new`; `settings.WF_MODEL_EFFORT`, the effort for that model's family (Opus stays at `xhigh` when it is another one; no key with Gemini CLI, which has no effort option): the board pass |
| 6, lanes up to date | `LANES_UPDATE` | `settings.WF_PLUGIN_DELIVERY`, `auto` for yes and `detect` for no: the board pass |
| 6, autopilot | `AUTOPILOT` | `plugin.autopilot` (`wf plugin new`) and `settings.WF_AUTOPILOT` (the board pass) |
| 6, start new items | `AUTO_START` | `settings.WF_INTAKE_AUTO_APPROVE`, only for a tracker whose installed extension vouches for its items (step 3e): the board pass |
| 6, merging | `AUTO_MERGE` | `settings.WF_AUTO_MERGE`: off is written; on is a need naming `wf settings set WF_AUTO_MERGE '*' --yes`, which the user runs |
| 7, viewers | `VIEWERS` | `viewers`: the board pass names `wf user add <name> --role viewer` for each, since it prints that person's key once |
| 7, from my phone and other devices | none | no key: the installer does not set up the tailnet; after step 6, the tailnet path of "Reach the dashboard from your other devices" does |
| 8, what else is needed | none | no key: it is shown as the needs list, and nothing is written |

**With the user's own workflows** (`LANES=own`), the answers file holds only
`settings.WF_BUDGET_THROTTLE_PCT` (answer 4's week) and `viewers` (answer 7).
Every other answer above sets up the shared lanes, and the workflows the user
writes decide it for themselves: each step's AI CLI and model (`backend:`,
`model:`; an effort level goes in its `backend_args`), the test command, any
QA stage, `autopilot:`, and whether anything merges. No tracker is installed
and no pull request is watched, since each needs a workflow to take its items:
the work is the tasks made on the board, and a tracker's extension can be
installed later, naming the workflow its items land in.

**After the interview** the run asks only about what it finds: the
installer's one yes (step 2), boards already on this machine (the rules), a
file the key-name lister refuses, a channel that does not resolve (step 1b),
an install the yes did not cover or the disk cannot take (steps 3c and 4a),
labels to create in a shared repository (step 4b), an MCP server a lane uses
that the board hides (step 4c), and each admin command, which the user runs.

## Before you start: one settings file

Your shell may not keep variables between commands, so keep them in a file and
start every command block with `. ~/.wf-setup-myproject.env`, with `myproject`
replaced by the board's name (the repository folder's name, the same value as
`BOARD` below) in every block and file name. One file per board:
a machine can hold several boards, and a shared `~/.wf-setup.env` from an earlier
setup is another board's values, which the rules forbid reading. It holds no
secrets. Fill it in from the look and the interview. Every answer below ships
empty on purpose: each is the user's answer, never your pick and never another
board's values (`MODEL` and `EFFORT` decide what every task costs). The one
exception is a profile the user hands you (the profile section after step 3).

```bash
cat > ~/.wf-setup-myproject.env <<'EOF'
# Where the product is distributed (read access is required while it is private)
ENGINE_REPO=gnarlysoft-ai/workflow-engine
PLUGINS_REPO=gnarlysoft-ai/workflow-engine-plugins
STORE_REPO=gnarlysoft-ai/workflow-engine-integrations
# Release channel: the one your vendor gave you. Empty when you were given
# none: it never defaults, and step 1b takes the newest release instead.
CHANNEL=
# The engine version to install, without the v (step 1b fills it in)
VERSION=
# Where the installer package is downloaded to (step 1c)
PKG_DIR="$HOME/wf-install"
# Question 1: the repository the board works on, and the board's name (= the
# folder's name)
REPO_DIR="$HOME/code/myproject"
BOARD=myproject
# Question 1: where the shared lanes, this board's project plugin and its
# answers file live: a folder of the user's, never an application-data or
# cache directory
PLUGINS_DIR="$HOME/wf-plugins"
# Question 1: shared (the shared lanes) or own (workflows the user writes, in
# a plugin of theirs, from the starter workflow). With own, every answer below but THROTTLE and
# VIEWERS stays empty: the interview says why
LANES=
# The board's dashboard port on this machine: the first free one from 8787
PORT=8787
# The interview's answers. Step 3c stops while one it needs is empty. A value
# with a space goes in double quotes (TEST_COMMAND="npm test"): unquoted, the
# shell drops it, and step 3c stops.
# Question 1: the repository's test command, from answer 1 or its own files
# (step 3a); empty when nothing names one
TEST_COMMAND=""
# Questions 1 and 2: owner/name of each repository the board works in, the
# board's own first, comma-separated
GITHUB_REPOS=
# Question 2: owner/name of each repository whose pull requests the board
# watches, comma-separated; empty when it watches none
PR_REPOS=
# Question 2: none, github, jira, or github,jira
TRACKERS=
# Question 2, with jira only: the site address, the account email, the
# project key
JIRA_SITE=
JIRA_EMAIL=
JIRA_PROJECT=
# Question 3: now, later or never; with now, the test environment's address
QA=
QA_URL=
# Question 3, with the web-app starter only (empty otherwise): web-app, the
# dev command, its port, the screen size screenshots are taken at (several:
# comma-separated, the main one first), and how QA signs in: none, form,
# dev-endpoint or session. With form, the NAMES of the two variables that hold
# the test account, never their values; with dev-endpoint, the dev-only login
# route; with session, the path of the saved signed-in browser session. With
# the starter, QA is now, QA_URL the dev server's own address
# (http://localhost:<port>), and AUTOPILOT and AUTO_MERGE are no
STARTER=
DEV_COMMAND=""
DEV_PORT=
CAPTURE_VIEWPORT=
QA_AUTH_METHOD=
QA_AUTH_USER_ENV=
QA_AUTH_PASS_ENV=
QA_AUTH_ENDPOINT=
QA_AUTH_STORAGE_STATE=
# Question 4: the AI CLI (claude, codex or gemini), and the percent of its
# plan's week to slow down at, 0 for off
BACKEND=
THROTTLE=
# Question 5: the model the lanes run on, and the board's reasoning effort for
# it: low, medium, high, xhigh or max (empty with gemini, which has none)
MODEL=
EFFORT=
# Question 6, yes or no each: keep the shared lanes up to date, autopilot,
# start new tracker items without an Approve, merge once every check passes
LANES_UPDATE=
AUTOPILOT=
AUTO_START=
AUTO_MERGE=
# Question 7: the read-only viewers' names, space-separated (empty for none)
VIEWERS=""
export PATH="$HOME/.local/bin:$PATH"
EOF
```

`BOARD` must be the repository folder's name, exactly: `wf init` records it as
the board's `repo_name`, and the board pass names this board's two services
after it, `local.wf.loop.<BOARD>` and `local.wf.dashboard.<BOARD>` (user
services of this account; "Where things are" at the end says where their
files and logs are). Use a folder name of letters, digits, `-` and `_`.

**The installer's reader.** Both passes print `wf.install/1` with `--json`:
JSON lines: `step` lines (`start`, `ok`, `skip`, `fail`, `needs`), one `plan`, and
a last `result` with `done`, `exit` and `needs` (`[{id, reason, command,
detail}]`). The installer redacts every line and prints no secret, so its
output may be shown as it is. Write this reader once; steps 2, 4 and 6 run it
on what a pass printed. It judges nothing: it shows the failed steps, every
need, doctor's sign-off sentence and the pass's own `done`.

```bash
cat > ~/.wf-setup-myproject.read.py <<'PY'
import json, sys
lines = [json.loads(line) for line in open(sys.argv[1]) if line.strip()]
result = next((line for line in lines if line.get("type") == "result"), None)
plan = next((line for line in lines if line.get("type") == "plan"), None)
if result is None and plan is not None:  # a --plan run: nothing was done
    for action in plan["actions"]:
        admin = f' (admin: {action.get("command")})' if action.get("admin") else ""
        print(f'WILL     {action["id"]}: {action["does"]}{admin}')
    for item in plan["prerequisites"]:
        if not item["present"]:
            print(f'MISSING  {item["id"]}' + (f': {item["command"]}' if item.get("command") else ""))
    sys.exit(0)
for line in lines:
    if line.get("type") == "step" and line.get("status") == "fail":
        print(f'FAIL     {line["id"]}: {line.get("detail", "")}')
if result is None:
    sys.exit("no result line: the run stopped before its end. Show the user the lines above, then run it again.")
for need in result["needs"]:
    print(f'NEED     {need["id"]} ({need["reason"]})\n         {need.get("detail", "")}'
          f'\n    fix: {need.get("command") or "(none named)"}')
for line in lines:
    if line.get("type") == "step" and line.get("id") == "board.doctor" and line.get("status") in ("ok", "needs"):
        print("SIGN-OFF:", line.get("detail", ""))
if result.get("updates"):
    print(f'UPDATES  {result["updates"]["state"]}: {result["updates"]["detail"]}')
print(f'exit {result["exit"]}, the {result["stage"]} pass, engine {result["version"]}')
print("VERDICT:", "DONE" if result["done"] else "NOT YET")
PY
```

**Who owes a need.** Every need has a `reason`; it says who acts:

| `reason` | Who owes it | What you do |
|---|---|---|
| `board` | you | from the machine pass: the board is left to make (steps 3 and 4). From the board pass: a viewer or a switch the user turns on with `--yes`: give them the command |
| `admin` | the user | an admin step the installer cannot take here because this user may not use `sudo` (a system package, Linux linger, or the Linux updater's files): show its exact command and what it changes; they, or the machine's owner, run it (several: in order), then you run the pass again. The Linux updater's `sudoedit` of an existing `wf.env` is always theirs |
| `sign-in` | the user | an MCP server or plugin to sign in to: the command is theirs to run (step 5). A signed-out AI CLI comes as `doctor.agent_cli` instead. From the machine pass's `updater`: GitHub, which the updater reads the channel from (`gh auth status`) |
| `tool` | the user | a tool the pass could not install or that does not work: its command installs or fixes it, often with admin rights |
| `path` | the user | a new terminal does not find `wf`: the line to add to their shell profile (the installer never edits one) |
| `login-session` | the user | the pass ran as root: run it as their own account, without `sudo`. From the machine pass's `updater` on a Mac reached only over SSH: the updater starts at their next login at the Mac's screen; nothing to run |
| `recipe` | the lane plugin's owner | no installed plugin says how to install the item, or two disagree: report it as theirs; the user may install it by hand with the fix shown |
| `conflict` | the user | something on the machine is in the way (another board's service or port, a newer engine, a `wf` that is not the engine's, too little disk, another account's updater) or, on a host with no internet, the channel's copied file is missing: say what, and never move another board's or account's things |
| `doctor` | depends on the row | a `wf doctor --onboarding` row that is not ok, with doctor's own fix: step 6 lists the known ones |
| `consent` | the user | admin steps wait for one yes: show every action with `admin: true` in that pass's plan and what it changes; on their yes, run the need's command (it carries `--yes <plan id>`) |
| `password` | the user | `sudo` needs their password and this run has no terminal: they run the need's command in their own terminal, where `sudo` asks; then you run the pass again |

## Step 1. Get the installer

The engine installs from one file per release, the same file for every OS and
CPU: `workflow-engine-<version>-install.sh`, with its `.sha256` beside it. It
is a release asset of the engine's private repository, so only a GitHub
account with access to it can download it (the team, for now). Nothing in
this skill downloads it another way.

The look before the interview already showed the machine, the boards on it
and how full the disk is (the disk rule).

**A host with no internet access** (it reaches no GitHub and no PyPI) installs
and updates from files the user copies to it. Read the section "A host with no
internet access" of the adoption guide on a connected machine, and follow it
in place of steps 1a to 1c and step 2's command:

```bash
gh api "repos/gnarlysoft-ai/workflow-engine/contents/docs/adopting-the-engine.md?ref=main" \
  -H "Accept: application/vnd.github.raw"
```

Step 2's one consent, its reader (add `--json` to the section's install command
and send the output to the same file) and its Verify stay. Then tell the user
what the section says it does not cover, the plugins, the AI CLIs' sign-ins and
the board pass's tools: steps 3 to 6 need those, so do not start them until the
user says how that host gets them.

Only `gh` is this skill's to have before the installer runs: the steps below
sign in and download with it. If it is missing, the user installs the GitHub
CLI by its own instructions (https://github.com/cli/cli#installation); that
can need admin rights, so it is theirs to run. `git`, `python3` and `uv` are
the installer's: it installs `uv` itself, and any other that is missing after
the one yes when that takes admin rights, or names it as a need with its fix.

### 1a. GitHub access (user step)

The engine, its shared lanes and its extension store are private GitHub
repositories while the product is in beta. This machine needs a GitHub account
with read access to all three.

Ask the user to run `gh auth login` in their own terminal on this machine
(browser or device code), then:

```bash
. ~/.wf-setup-myproject.env
gh auth status
for r in "$ENGINE_REPO" "$PLUGINS_REPO" "$STORE_REPO"; do gh api "repos/$r" --jq .full_name; done
gh auth setup-git   # plain git can now clone the private extension store
```

**Verify**: three repository names print. **If one is `Not Found`**, the account
has no access: stop and tell the user to ask their Workflow Engine contact to
grant their GitHub account read access to those three repositories. There is
no public download yet, so there is no way past this step without it.

If the interview's needs list waited for this access, read the catalog and
show the list now, as the interview says.

### 1b. Pick the version

With a channel (the one your vendor gave you, in `CHANNEL`):

```bash
. ~/.wf-setup-myproject.env
gh api "repos/$ENGINE_REPO/contents/deploy/channels/$CHANNEL.json?ref=main" \
  -H "Accept: application/vnd.github.raw" --jq .version
```

With none, list the releases and take the newest, the first line (a version
the user named unasked wins):

```bash
. ~/.wf-setup-myproject.env
gh release list --repo "$ENGINE_REPO" --exclude-drafts --exclude-pre-releases --limit 5
```

Set `VERSION=` in the settings file to that version, without the `v`.

**The oldest version this skill installs is 1.4.9.** It is the first release
with every command and setting the steps below use, such as
`wf plugin new --starter`, `wf identity` and `WF_STEP_SKILLS`: on an older one
a step here stops on a command that is not there. Check the version:

```bash
. ~/.wf-setup-myproject.env
echo "$VERSION" | awk -F. '{ ok = $1+0 > 1 || ($1+0 == 1 && ($2+0 > 4 || ($2+0 == 4 && $3+0 >= 9))); word = ok ? "OK" : "TOO OLD"; print word, $0; exit !ok }'
```

If it prints `TOO OLD`, stop here and tell the user why. From a channel: the
vendor has not moved it to 1.4.9 or later yet, so the user asks them to. From
the release list: pick a newer release.

**Verify**: a version such as `1.4.14` prints, and the check prints `OK`. If
the channel is `Not Found`, ask the user which channel their vendor gave them;
never guess, and never use another customer's channel.

### 1c. Download it and check it

```bash
. ~/.wf-setup-myproject.env
mkdir -p "$PKG_DIR" && cd "$PKG_DIR" &&
  gh release download "v$VERSION" --repo "$ENGINE_REPO" --pattern 'workflow-engine-*-install.sh*' --clobber
```

Or on the user's own computer: in a browser signed in to GitHub, open the
release `v<VERSION>` of the engine repository, download
`workflow-engine-<VERSION>-install.sh` and its `.sha256`, and copy both into
`$PKG_DIR` on this machine (for example with `scp`). Either way, check it (the
`.sha256` names the file without a folder, so check from `$PKG_DIR`):

```bash
. ~/.wf-setup-myproject.env
cd "$PKG_DIR" && f="workflow-engine-$VERSION-install.sh.sha256" &&
  if command -v sha256sum >/dev/null 2>&1; then sha256sum -c "$f"; else shasum -a 256 -c "$f"; fi
```

**Verify**: `workflow-engine-<VERSION>-install.sh: OK`. Anything else: do not
run the file; download it again.

## Step 2. The machine pass

**Ask once, here.** This is the installer's one consent (the rules). Tell the
user what the two passes do as this user, with no admin rights, and wait for
a yes that covers both:

- the machine pass, now: the engine with its dashboard under
  `~/.local/share/wf` and `~/.local/bin/wf`, its bundled skills in
  `~/.claude/skills` and `~/.agents/skills`, `uv` when the machine has none,
  and, with a channel, automatic updates. It needs about 2 GB free in the home
  folder and edits no shell profile;
- the board pass, in step 4: every tool, AI CLI, CLI plugin, MCP server and
  skill the board's lanes declare, the board's loop and a writable dashboard
  as this user's services (they keep running after this chat), the board's own
  MCP server added to each AI CLI the lanes run, for this user, and one agent
  run that proves the board;
- no admin rights on this yes: a system package, an apt source, on Linux the
  updater's files and keeping the services running after logout, or Homebrew's
  own installer (it runs `sudo` itself) comes back as one `consent` need, and
  you ask again then, showing each admin command.

Then:

```bash
. ~/.wf-setup-myproject.env
cd "$PKG_DIR" && sh "workflow-engine-$VERSION-install.sh" --json ${CHANNEL:+--channel "$CHANNEL"} > ~/wf-install-myproject.machine.jsonl; echo "exit=$?"
python3 ~/.wf-setup-myproject.read.py ~/wf-install-myproject.machine.jsonl
```

It runs as this user, never with `sudo`, and refuses root. A good machine pass
is **exit 3 with one need, `board`**: the engine works, and the board is left
to make. Any other need: find its reason in the table above, have it done,
then run this block again. Running it again is safe: the same version changes
nothing.

If `python3` is missing, the reader cannot run, and the pass's
`require.python.hook` line says so too. Read the JSON lines as they are (they
carry no secret), do what the needs of the last one ask, and run step 2 again.

**Verify**: the reader's only `NEED` line is `board (board)` (on a Mac reached
over SSH, `updater (login-session)` may stay: it clears at the user's next
login at its screen), and
`wf --version` prints `wf <VERSION>`.

**Updates.** With a channel (the one their vendor gave them, in `CHANNEL`),
the block above passes `--channel` and the pass's last step, `updater`, turns on
automatic updates: on a Mac it loads the updater's agent; on Linux it installs
the updater's files with admin commands, after the one yes (a `consent` need;
`admin` needs, in order, when this user may not use `sudo`). The reader's
`UPDATES` line says where that stands. With no channel it is `off`: the engine
stays at this version, and no new release of the shared lanes installs itself
either, whatever answer 6 said, since the updater does both. Once the board is
made, `wf plugin deliver --mode auto --repo "$REPO_DIR"` installs the lanes'
newest release by hand. Tell the user so. An installer from before this
option exits 2 naming `--channel`: run the block again without
`${CHANNEL:+--channel "$CHANNEL"}` and tell the user the same.

## Step 3. Create the board

With the user's own workflows (`LANES=own`), steps 3b and 3e and the shared
lanes' parts of 3c do not apply: nothing is cloned, step 3c's block writes the
answers file without them and scaffolds a plugin with a starter workflow with `wf plugin init`
instead of `wf plugin new`, and step 3d installs that plugin alone.

### 3a. The repository

The repository is the interview's answer 1. Clone it if it is not on the
machine yet (`gh repo clone <owner>/<name> "$REPO_DIR"`). It must be a git
repository with an `origin` remote, a clean working tree, and a git identity
for this user:

```bash
. ~/.wf-setup-myproject.env
git -C "$REPO_DIR" remote -v && git -C "$REPO_DIR" status --porcelain
git config --global user.name || echo "MISSING: the user sets their name"
git config --global user.email || echo "MISSING: the user sets their email"
```

A missing identity is the user's to set in their own terminal, like a sign-in
(`git config --global user.name "…"`, `git config --global user.email "…"`).
Unless answer 1 named it, read the repository's test command from its own
files (its README, CLAUDE.md or AGENTS.md, its CI config, `package.json`
`scripts.test`, a Makefile; for example `npm test`, `pytest`, `make test`) and
set `TEST_COMMAND=` to it, in double quotes (`TEST_COMMAND="npm test"`). If
none of them names one, leave it empty: the
lanes' test gate then refuses every landing, and step 6 names it as a need.
With the user's own workflows, leave it empty either way: a test is a step of
the workflows they write.

Read the repository's default branch; step 3c writes it into the answers too
(the lanes assume `main` otherwise, and doctor refuses the mismatch):

```bash
. ~/.wf-setup-myproject.env
git -C "$REPO_DIR" remote set-head origin --auto >/dev/null
git -C "$REPO_DIR" symbolic-ref --short refs/remotes/origin/HEAD | sed 's#^origin/##'
```

The board pushes branches to `origin` with this user's git credentials (the
`gh` sign-in), so that account needs write access to the repository. Doctor's
`push_access` row proves it at the board pass's finish (step 6); for a
repository the user cannot push to, use their fork.

### 3b. The shared lanes (wf-toolkit)

With the user's own workflows (`LANES=own`), skip this step.

```bash
. ~/.wf-setup-myproject.env
TAG=$(gh api "repos/$PLUGINS_REPO/git/matching-refs/tags/wf-toolkit-v" --paginate --jq '.[].ref' | sed 's#refs/tags/##' | sort -V | tail -1)
echo "$TAG"
mkdir -p "$PLUGINS_DIR"
git -c advice.detachedHead=false clone -q --depth 1 --branch "$TAG" --filter=blob:none --sparse "https://github.com/$PLUGINS_REPO.git" "$PLUGINS_DIR/.toolkit-src"
git -C "$PLUGINS_DIR/.toolkit-src" sparse-checkout set wf-toolkit
ln -sfn "$PLUGINS_DIR/.toolkit-src/wf-toolkit" "$PLUGINS_DIR/wf-toolkit"
grep '^version' "$PLUGINS_DIR/wf-toolkit/plugin.yaml"
```

`wf plugin new` looks for the toolkit beside the new plugin, which is why it is
linked into `$PLUGINS_DIR`.

### 3c. The answers file, and the project plugin from it

One file holds every answer: `$PLUGINS_DIR/$BOARD.answers.json`, in the
`wf.setup-answers/1` shape. The block below writes it from the interview's
answers in the settings file and the repository's default branch, as the table
under the interview maps them. Two commands read it, each only its own part:
`wf plugin new --answers` its `plugin` section (the toolkit's config keys: each
required key of the toolkit's `config.schema.yaml` needs a one-line value, as
a two-line value breaks assembly), and the board pass the rest (step 4). With
the user's own workflows, the file has no `plugin` section and the block
scaffolds a plugin with a starter workflow with `wf plugin init`, which reads none. The
plugin values that are not answers are generic starters. It never holds a
secret: step 5 writes those. With a profile from another machine (the profile
section after this step), its `toolkit.config.yaml` is the `plugin` section:
pass that file to `wf plugin new --answers` instead, and keep this file's
other sections for the board pass.

**With the web-app starter** (answer 3), the block first has the installed
engine read the starter from the toolkit step 3b cloned (`load_plugin_starter`,
the reader of `wf plugin new --starter`). The `plugin` section then holds the
interview's answers and the starter's blanks only, so the values the starter
fixes stand; the starter's board `settings` go into `settings` beside the
interview's, which win, and the board pass applies them (step 4). Merging and
autopilot stay off whatever answer 6 says: the block writes `WF_AUTO_MERGE`
off, `WF_AUTOPILOT` false and no `autopilot`, so the starter's `false` stands.
`wf plugin new` runs with `--starter web-app` on the starter's lanes, plus
`intake-router` when answer 2 chose a tracker, whose items go through it. An
engine with no `--starter`, or a toolkit release with no
`reference/starters/web-app/`, gives today's path: the block drops the starter
by itself, and from then on say nothing about it.

```bash
set -a; . ~/.wf-setup-myproject.env; set +a   # the answers reach Python as its environment
mkdir -p "$PLUGINS_DIR"   # step 3b made it, unless the user's own workflows skipped that step
BASE=$(git -C "$REPO_DIR" symbolic-ref --short refs/remotes/origin/HEAD | sed 's#^origin/##')
STARTER_INFO=   # the starter's board settings and lanes, as the engine reads them; with none to read, today's path
if [ -n "$STARTER" ]; then
  STARTER_INFO=$("$(head -1 "$(command -v wf)" | cut -c3-)" -c 'import json, sys
from pathlib import Path
from workflow_engine.scaffold import load_plugin_starter
s = load_plugin_starter(sys.argv[1], Path(sys.argv[2]), "wf-toolkit", sys.argv[3])
print(json.dumps({"settings": s.settings, "families": s.families}))' "$BOARD" "$PLUGINS_DIR" "$STARTER" 2>/dev/null) || STARTER=
fi
export STARTER STARTER_INFO
python3 - "$PLUGINS_DIR/$BOARD.answers.json" "$BASE" ~/.wf-setup-myproject.env <<'PY' &&
import glob, json, os, re, shlex, sys
path, base = sys.argv[1], sys.argv[2].strip()
v = {k: os.environ.get(k, "").strip() for k in (
    "BOARD", "LANES", "TEST_COMMAND", "GITHUB_REPOS", "PR_REPOS", "TRACKERS", "JIRA_SITE", "JIRA_EMAIL",
    "JIRA_PROJECT", "QA", "QA_URL", "VIEWERS", "BACKEND", "MODEL", "EFFORT", "THROTTLE",
    "LANES_UPDATE", "AUTOPILOT", "AUTO_START", "AUTO_MERGE", "STARTER", "DEV_COMMAND", "DEV_PORT",
    "CAPTURE_VIEWPORT", "QA_AUTH_METHOD", "QA_AUTH_USER_ENV", "QA_AUTH_PASS_ENV", "QA_AUTH_ENDPOINT",
    "QA_AUTH_STORAGE_STATE")}
lines = open(sys.argv[3]).read().splitlines()  # sourced, `KEY=a b` runs `b` and leaves KEY empty
if lost := [k for k in v if any(line.startswith(f"{k}=") and len(shlex.split(line, comments=True)) > 1
                                for line in lines)]:
    sys.exit(f"{', '.join(lost)} in ~/.wf-setup-myproject.env has a space outside quotes, so the shell dropped it:"
             " put the value in double quotes, run this block again")
if v["LANES"] not in ("shared", "own"):
    sys.exit("LANES in ~/.wf-setup-myproject.env is not one of the values its comment lists")
own = v["LANES"] == "own"  # the user's own workflows: only the week and the viewers have a reader
if own and (unread := [k for k in v if v[k] and k not in ("BOARD", "LANES", "THROTTLE", "VIEWERS")]):
    sys.exit(f"{', '.join(unread)} in ~/.wf-setup-myproject.env answer the shared lanes, which the user's own"
             " workflows do not run: empty them, run this block again")
trackers = {t for t in v["TRACKERS"].split(",") if t} - {"none"}
pr_repos = [r.strip() for r in v["PR_REPOS"].split(",") if r.strip()]  # empty: no pull request is watched
need = ["THROTTLE"] if own else ["GITHUB_REPOS", "TRACKERS", "QA", "BACKEND", "MODEL",
                                 *([] if v["BACKEND"] == "gemini" else ["EFFORT"]), "THROTTLE",
                                 "LANES_UPDATE", "AUTOPILOT", "AUTO_START", "AUTO_MERGE"]
need += ["JIRA_SITE", "JIRA_EMAIL", "JIRA_PROJECT"] if "jira" in trackers else []
need += ["QA_URL"] if v["QA"] == "now" else []
starter = v["STARTER"]  # answer 3's web-app starter; the line above empties it when the engine or toolkit has none
info = json.loads(os.environ.get("STARTER_INFO") or "{}") if starter else {}
methods = {"none": [], "form": ["QA_AUTH_USER_ENV", "QA_AUTH_PASS_ENV"], "dev-endpoint": ["QA_AUTH_ENDPOINT"],
           "session": ["QA_AUTH_STORAGE_STATE"]}  # what each way QA signs in needs, and nothing more
if starter:
    need += ["TEST_COMMAND", "QA_URL", "DEV_COMMAND", "DEV_PORT", "CAPTURE_VIEWPORT", "QA_AUTH_METHOD",
             *methods.get(v["QA_AUTH_METHOD"], [])]
if empty := [k for k in need if not v[k]]:
    sys.exit(f"{', '.join(empty)} empty in ~/.wf-setup-myproject.env: set the interview's answer, run this block again")
checks = [("THROTTLE", v["THROTTLE"].isdigit() and int(v["THROTTLE"]) <= 100)]
if not own:
    checks += [("QA", v["QA"] in ("now", "later", "never")),
               ("EFFORT", v["BACKEND"] == "gemini" or v["EFFORT"] in ("low", "medium", "high", "xhigh", "max")),
               ("TRACKERS", trackers <= {"github", "jira"}),
               ("PR_REPOS", all(len(r.split("/")) == 2 and all(r.split("/")) and " " not in r for r in pr_repos)),
               *((k, v[k] in ("yes", "no")) for k in ("LANES_UPDATE", "AUTOPILOT", "AUTO_START", "AUTO_MERGE"))]
if starter:  # it tests each change before the merge, at the dev server's address; a variable's NAME, never a value
    checks += [("STARTER", starter == "web-app"), ("QA", v["QA"] == "now"), ("QA_AUTH_METHOD", v["QA_AUTH_METHOD"] in methods),
               *((k, re.fullmatch(r"[A-Z][A-Z0-9_]*", v[k]) is not None) for k in methods["form"] if v[k])]
if wrong := [k for k, ok in checks if not ok]:
    sys.exit(f"{', '.join(wrong)} in ~/.wf-setup-myproject.env is not one of the values its comment lists")
yes = {k: v[k] == "yes" for k in ("LANES_UPDATE", "AUTOPILOT", "AUTO_MERGE")}
plugin = {
  "context_gathering_steps": "1. Read the repository README, and CLAUDE.md or AGENTS.md if there is one. 2. Read the files the task names, and the tests next to them.",
  "conventions_skill": "project-conventions",
  "findings_files": "code_findings.json visual_findings.json correctness_findings.json security_findings.json",
  "infra_repos": "(none)",
  "integration_checks": "Check that a change on one side of an interface (an API, shared types, a database schema) is matched on the other side.",
  "target_context_limit": "200000",
  "task_type_taxonomy": "backend | frontend | fullstack | docs | chore",
  "test_command_rule": "use the repository's own documented test command (README, CLAUDE.md, CI config, package.json scripts.test or a Makefile), run from the repository root",
  "rollup_success_action": "transition the parent task to code-approved",
  "td_plan_docs_path": "docs/specs",
  "web_findings_repo": v["BOARD"],
  "backend_default": v["BACKEND"],
  "autopilot": "true" if yes["AUTOPILOT"] else "false",
}
if v["QA"] != "later":  # later: the deferral alone holds QA off (step 3e); undeferring hands it back
    plugin["qa_applicable"] = "true" if v["QA"] == "now" else "false"
# Every required model key: one left blank stops the first install at assembly.
for k in ("model_default", "model_design", "model_minor_develop_reproduce", "model_minor_develop_fix",
          "model_minor_develop_review", "model_minor_develop_refix", "model_feature", "model_feature_fix",
          "model_publish", "model_triage"):
    plugin[k] = v["MODEL"]
for key, value in (("test_gate_command", v["TEST_COMMAND"]), ("base_branch", base),
                   ("qa_base_url_default", v["QA_URL"] if v["QA"] == "now" else "")):
    if value:
        plugin[key] = value
if starter:  # the values it fixes stand: only the interview's answers and its blanks go in, never autopilot
    plugin = {k: x for k, x in plugin.items() if k.startswith("model_") or k in (
        "backend_default", "qa_applicable", "test_gate_command", "base_branch", "qa_base_url_default")}
    plugin.update({"dev_server_command": v["DEV_COMMAND"], "dev_server_port": v["DEV_PORT"],
                   "capture_viewport": v["CAPTURE_VIEWPORT"], "qa_auth_method": v["QA_AUTH_METHOD"],
                   **{k.lower(): v[k] for k in methods[v["QA_AUTH_METHOD"]]}})
# The reference lanes to seed, less any that requires a tracker this board has no extension for
# (meeting-tickets files in Jira): its first install would refuse it. GitHub is on every board.
lanes = []
for f in sorted(glob.glob(os.path.join(os.path.dirname(path), "wf-toolkit", "reference", "workflows", "*.yaml"))):
    needs = set(re.findall(r"\{action: (jira|github)\.\w+, required: true\}", open(f).read()))
    if needs <= trackers | {"github"}:
        lanes.append(os.path.basename(f)[:-len(".yaml")])
if starter and info.get("families") is not None:  # its own lanes, and the router a tracker's items go through
    lanes = [*info["families"], *(["intake-router"] if trackers and "intake-router" not in info["families"] else [])]
github = "github" in trackers  # installed on every board: the lanes call its actions
integrations = {"github": {"enabled": github, "config": {
    "GITHUB_REPOS": v["GITHUB_REPOS"], "GITHUB_INTAKE_ENABLED": github, "GITHUB_INTAKE_LABEL": "ai-ready",
    "GITHUB_CLAIMED_LABEL": "wf-seeded", "GITHUB_REINTAKE_LABEL": "re-intake", "GITHUB_BRANCH_PREFIX": "feat",
    "GITHUB_MAX_SEEDS_PER_TICK": 5, "GITHUB_CLOSE_ON_DONE": True, "GITHUB_ROUTER_WORKFLOW": "intake-router"}}}
if "jira" in trackers:
    integrations["jira"] = {"enabled": True, "config": {
        "JIRA_BASE_URL": v["JIRA_SITE"], "JIRA_EMAIL": v["JIRA_EMAIL"], "JIRA_PROJECT": v["JIRA_PROJECT"],
        "AI_FIX_ROUTER_WORKFLOW": "intake-router"}}
if starter and "intake-router" not in lanes:  # no router lane, and the extension refuses a lane the board lacks
    integrations["github"]["config"].pop("GITHUB_ROUTER_WORKFLOW")
answers = {
  "schema": "wf.setup-answers/1",
  "plugin": plugin,
  "settings": {
    "WF_BUDGET_THROTTLE_PCT": int(v["THROTTLE"]),
    "WF_PLUGIN_DELIVERY": "auto" if yes["LANES_UPDATE"] else "detect",
    "WF_AUTOPILOT": yes["AUTOPILOT"],
    "WF_AUTO_MERGE": "*" if yes["AUTO_MERGE"] else "",
  },
  "integrations": integrations,
}
if v["BACKEND"] != "gemini":  # one level per model family; a new board's own for Opus stays unless Opus was chosen
    claude = ("opus", "sonnet", "haiku", "fable")  # a model naming none of them could run on any
    named = [f for f in claude if f in re.split(r"[^a-z]+", v["MODEL"].lower())] or claude
    chosen = ("codex",) if v["BACKEND"] == "codex" else named
    answers["settings"]["WF_MODEL_EFFORT"] = {"opus": "xhigh", **{f: v["EFFORT"] for f in chosen}}
elif v["EFFORT"]:
    print("Gemini CLI has no effort option: EFFORT is not used")
if v["QA"] != "later":
    answers["settings"]["WF_QA_APPLICABLE"] = v["QA"] == "now"
if pr_repos:  # empty writes nothing: the board watches no pull requests
    answers["settings"]["WF_PR_REPOS"] = ",".join(pr_repos)
if starter:  # its board settings, the interview's own winning; merging and autopilot stay off
    if yes["AUTOPILOT"] or yes["AUTO_MERGE"]:
        print(f"the {starter} starter keeps a person before every merge: merging and autopilot stay off")
    answers["settings"] = {**{k: x for k, x in info.get("settings", {}).items() if k not in ("WF_AUTO_MERGE", "WF_AUTOPILOT")},
                           **answers["settings"], "WF_AUTOPILOT": False, "WF_AUTO_MERGE": ""}
if own:  # no plugin section, extension or lanes setting: nothing on a board without the shared lanes reads them
    answers = {"schema": answers["schema"], "settings": {"WF_BUDGET_THROTTLE_PCT": int(v["THROTTLE"])}}
if v["VIEWERS"]:
    answers["viewers"] = v["VIEWERS"].split()
json.dump(answers, open(path, "w"), indent=2)   # JSON is YAML: both readers take it
print("wrote", path)
if own:
    sys.exit()  # no shared lanes to seed
open(path[:-len(".answers.json")] + ".lanes", "w").write(",".join(lanes))
PY
cd "$PLUGINS_DIR" &&
if [ "$LANES" = own ]; then   # a plugin from the starter workflow, never scaffolded over one already there
  if [ -e "$PLUGINS_DIR/$BOARD" ]; then echo "$PLUGINS_DIR/$BOARD is already there: kept as it is"; false
  else wf plugin init "$BOARD" --output "$PLUGINS_DIR"; fi
elif [ -n "$STARTER" ]; then   # the web-app starter: its lanes, the values it fixes, and its blanks from the answers
  wf plugin new "$BOARD" --plugins-dir "$PLUGINS_DIR" --starter "$STARTER" --families "$(cat "$PLUGINS_DIR/$BOARD.lanes")" --answers "$PLUGINS_DIR/$BOARD.answers.json"
else
  wf plugin new "$BOARD" --plugins-dir "$PLUGINS_DIR" --families "$(cat "$PLUGINS_DIR/$BOARD.lanes")" --answers "$PLUGINS_DIR/$BOARD.answers.json"
fi &&
git -C "$PLUGINS_DIR/$BOARD" init -q -b main && git -C "$PLUGINS_DIR/$BOARD" add -A \
  && git -C "$PLUGINS_DIR/$BOARD" commit -qm "Scaffold $BOARD" &&
wf assemble "$PLUGINS_DIR/$BOARD" --plugins-dir "$PLUGINS_DIR"
```

Each command runs only if the one before it succeeded, so a refused answers
file scaffolds nothing, even when one from an earlier attempt is still there.
When it stops on an empty or a wrong value, the interview's answer is missing
from the settings file: set it there, never a pick of yours, and run the block
again. A plugin already at `$PLUGINS_DIR/$BOARD` stops it too: `wf plugin new`
refuses one, and with the user's own workflows the block keeps it as it is.

With the shared lanes, if `wf assemble` names a missing key, read that key's
description in `$PLUGINS_DIR/wf-toolkit/config.schema.yaml`, add a one-line
value to `$PLUGINS_DIR/$BOARD/toolkit.config.yaml`, commit, and assemble again.

The project plugin is now a git repository at `$PLUGINS_DIR/$BOARD`. It is the
user's: tell them where it is, and offer to add a remote of theirs and push it.
Pushing is their call. With the user's own workflows it holds the starter workflow
`wf plugin init` writes (one agent step on the board's default AI): they replace
it with their own once the board is set up, and step 6 names that as the board's
next need.

**Install trees in task worktrees** (the shared lanes only: with the user's own
workflows, skip to the Verify line). Tasks run in git worktrees, which carry no
untracked files, so a test command that needs installed dependencies fails
there for a reason unrelated to the work. Before step 3d:

1. Find the install trees the test command needs: untracked, ignored folders
   such as `node_modules` (at the root and in each workspace package),
   `vendor` or `Pods`. List them with `git status --ignored --porcelain` or by
   checking each workspace folder; do not guess.
2. If the repository has a lockfile but no install tree yet, the test command
   cannot pass anywhere. Ask before installing (the disk rule applies), then
   run the repository's own install command once in `REPO_DIR`. Run the test
   command there to prove it.
3. Set `worktree_link_paths` in
   `$PLUGINS_DIR/$BOARD/toolkit.config.yaml` to those paths (found, not
   asked: tell the user which), commit, and run
   `wf assemble` again. Write the value as a list in **single** quotes inside
   **double** quotes, for example
   `worktree_link_paths: "['node_modules', 'apps/api/node_modules']"`. The
   lanes paste the value inside a double-quoted string, so a value containing
   double quotes produces a workflow file that does not parse. Never link a
   Python environment that holds an editable install (the key's description
   in `config.schema.yaml` says why).
4. After step 3d, load every `$REPO_DIR/.workflow/workflows/*.yaml` with a YAML
   parser. Treat any `removed (no longer shipped)` line in an install's output
   as a stop: it means a workflow did not assemble.

**The AWS toolkit** (the shared lanes only: with the user's own workflows,
skip to the Verify line). Whether the repository uses AWS is found, not asked:
there is no new interview question. Look in `REPO_DIR` for `cdk.json`;
CloudFormation or SAM templates (`AWSTemplateFormatVersion`, or `AWS::`
resource types); `provider "aws"` in Terraform; `boto3`, `@aws-sdk/*` or
`aws-sdk` in the dependencies; and AWS deploy files such as `buildspec.yml`,
`appspec.yml`, `serverless.yml` or ECS task definitions. When any is there, set
`aws_toolkit: per-task` in `$PLUGINS_DIR/$BOARD/toolkit.config.yaml`, tell the
user which files decided it, commit, and run `wf assemble` again. On a Claude
Code board step 4a then installs the `aws-core` plugin, which brings the
server; on a Codex or Gemini board step 4a names `aws-mcp` as a remaining need
with the `mcp add` line to run. The AWS login check in step 5 follows. If the
user says all of the repository's work is AWS, `every-task` may be used
instead. When nothing is found, leave the key alone: it defaults to `none`.

**Verify**: `Assembly OK … workflows validate.`

### 3d. The board and its plugins

```bash
. ~/.wf-setup-myproject.env
cd "$HOME"
wf init --repo "$REPO_DIR"
if [ "$LANES" = shared ]; then   # the user's own workflows need neither
  wf plugin install "$PLUGINS_DIR/wf-toolkit" --repo "$REPO_DIR"
  wf plugin install 'github@^1' --repo "$REPO_DIR"     # the lanes call its actions; the consumer refuses to install without it
fi
case ",$TRACKERS," in *,jira,*) wf plugin install 'jira@^1' --repo "$REPO_DIR";; esac   # when answer 2 named Jira
wf plugin install "$PLUGINS_DIR/$BOARD" --repo "$REPO_DIR"
wf plugin status --repo "$REPO_DIR" | tail -3
wf workflow check -w "$REPO_DIR/.workflow"
```

The board lives in `$REPO_DIR/.workflow`; the install also writes `.claude/`
and `.agents/`. Keep all three out of git without touching the repository's
tracked files:

```bash
. ~/.wf-setup-myproject.env
for p in .workflow/ .claude/ .agents/; do
  git -C "$REPO_DIR" status --porcelain=v1 | grep -qxF "?? $p" && echo "$p" >> "$REPO_DIR/.git/info/exclude"
done
git -C "$REPO_DIR" status --porcelain
python3 -c 'import json, sys; print(json.load(open(sys.argv[1]))["repo_name"])' "$REPO_DIR/.workflow/workspace.json"
```

**Verify**: `All plugins current.`, every workflow `OK` (with the user's own
workflows, the starter workflow `wf plugin init` wrote),
`git status --porcelain` prints nothing, and the last line prints `$BOARD`.
(If `.claude/` was already tracked and the install changed a file in it, tell
the user which files changed and let them read the diff in
their own terminal: it can hold tokens, so it is never printed here. Never
commit or stash it for them.)

**Skills in board steps.** A new board starts with `WF_STEP_SKILLS=isolated`:
AI steps load only the skills, agents and settings in the checkout (the board's
plugins put theirs there, beside the repository's own), never the user's own.
Tell the user that, and that their own skills and settings no longer reach board
steps. Read the `step_skills` row of
`wf doctor --json -w "$REPO_DIR/.workflow"` for the AI they chose. When it says
that AI has no measured isolated start on this machine (Claude is the only one
measured today), every step would be refused, including the smoke run in step
4a. Do not leave the board that way: unless the user picks an AI with a measured
isolated start instead, set `inherit` yourself, now, before any step runs, and
tell them why (isolated refuses that AI's steps, so a board left on it would
never start a step). Say what it costs: their own skills and settings reach board
steps again. On such a board the `step_skills` row still WARNs while the user
has their own items in the home folder (skills, MCP servers, agents, memory such
as `AGENTS.md` or `GEMINI.md`); its fix lists each item and where that AI keeps
them. Those items are the user's own setup: never move or edit them yourself.
Tell the user the WARN stays until they remove them, and let them choose.

```bash
. ~/.wf-setup-myproject.env
wf settings set WF_STEP_SKILLS inherit -w "$REPO_DIR/.workflow"
```

The installer and the Harness judge a skill or plugin a lane requires by the same
setting. One that is on this machine but not in the checkout comes back as "your
steps don't load it", with its fix. Follow that fix in the order it is written:
the board's plugins first, since a newer version may bring the skill. Copying the
user's own skill into the checkout changes their repository, so ask before you do.

**Effort in board steps.** A new board starts with
`WF_MODEL_EFFORT={"opus": "xhigh"}`, and step 4's board pass writes question 5's
`EFFORT` into it: every run on that model's family starts at that effort unless
its step sets one. Read it back, and set it when it prints `(default)`, which
means nobody chose one:

```bash
. ~/.wf-setup-myproject.env
wf settings get WF_MODEL_EFFORT -w "$REPO_DIR/.workflow"
wf settings set WF_MODEL_EFFORT '{"opus": "xhigh"}' -w "$REPO_DIR/.workflow"   # only when it printed (default)
```

Never change a value that is already there. An engine that answers `not a board
setting` is older than it: skip this. Tell the user what is set, that a higher
level spends more of their plan, that step 4 adds their answer to question 5 for
that model (for every Claude model when they left the model to the CLI), that a
model not named keeps its own level, and that
`wf settings set WF_MODEL_EFFORT '{}'` leaves every AI at its own level. Gemini
CLI has no effort option.

### 3e. What only the installed lanes can name

With the user's own workflows (`LANES=own`), skip this step: both answers it
completes belong to the shared lanes.

Two answers name things the board learns only from the lanes it now has, so
they go into the same answers file now, read with the running engine's own
functions (the rule on reading the engine), never from a name written here:

- QA later (answer 3): `stages_deferred`, every optional stage the installed
  lanes declare. Finished work then reads deferred instead of unverified until
  the user runs `wf stage undefer <stage>`, after which the board's own
  `WF_QA_APPLICABLE` decides again (step 3c writes none for "later").
- Starting new tracker items without an Approve (answer 6):
  `settings.WF_INTAKE_AUTO_APPROVE`, for each chosen tracker whose installed
  extension vouches for its items. A tracker that does not leaves each new
  item waiting for the user's Approve; the block says which, so tell the user.

It also leaves out answer 6's lanes-update choice when the board already has
one of its own: a choice already made stands.

```bash
set -a; . ~/.wf-setup-myproject.env; set +a
"$(head -1 "$(command -v wf)" | cut -c3-)" - "$PLUGINS_DIR/$BOARD.answers.json" "$REPO_DIR/.workflow" <<'PY'
import json, os, sys
from pathlib import Path
from workflow_engine.cycles import optional_stage_names
from workflow_engine.intake_auto_approve import offered
from workflow_engine.loader import load_workflows
from workflow_engine.settings import SOURCE_DEFAULT, resolve_with_source
path, ws = Path(sys.argv[1]), Path(sys.argv[2])
answers = json.loads(path.read_text())
answers.pop("stages_deferred", None)
answers["settings"].pop("WF_INTAKE_AUTO_APPROVE", None)
if resolve_with_source(ws, "WF_PLUGIN_DELIVERY")[1] != SOURCE_DEFAULT:
    answers["settings"].pop("WF_PLUGIN_DELIVERY", None)
    print("lanes updates: the board's own choice stands")
if os.environ.get("QA") == "later":
    stages = list(optional_stage_names(load_workflows(ws / "workflows")))
    print("deferred until the user sets it up:", ", ".join(stages) or "nothing (the lanes declare no optional stage)")
    if stages:
        answers["stages_deferred"] = stages
if os.environ.get("AUTO_START") == "yes":
    chosen = [t for t in os.environ.get("TRACKERS", "").split(",") if t and t != "none"]
    vouched = [t for t in chosen if t in offered(ws)]
    if vouched:
        answers["settings"]["WF_INTAKE_AUTO_APPROVE"] = vouched
    for t in chosen:
        print(t, "items start without an Approve" if t in vouched
              else "does not vouch for its items: each new one waits for the user's Approve")
path.write_text(json.dumps(answers, indent=2) + "\n")
PY
```

**Verify**: it prints what it deferred and how each tracker's new items
start, and exits 0.

### 3f. Audit the project's harness

A project that already has code tells you most of what it needs to run work
end to end: tools, services, secrets, network, devices, accounts, AI tooling
and hooks (its harness). This step finds them on one list before the first
task runs, has the user pick what to set up now, later or not at all, and sets
up the "now" pieces until each one's proof passes. It writes only board files
and the list in your home folder: nothing in the project's repository changes,
and nothing is committed.

**Only for a repository that already has code.** A fresh, empty repository
skips this step and goes on to step 4. This prints the first tracked files
that are not a README, a licence or git's own files; when it prints nothing,
the repository has no code yet:

```bash
. ~/.wf-setup-myproject.env
git -C "$REPO_DIR" ls-files | grep -viE '^(readme|licen[cs]e|copying|changelog)([.][a-z]+)?$|^[.]git(ignore|attributes|modules)$' | head -3
```

**1. Fan out: one sub-agent per area.** Run the six areas below, each as its
own sub-agent with the brief under the table and its area. Run them in
parallel where your agent has a sub-agent tool, and one after another in this
session where it does not: the list comes out the same, only slower.

| Area | Where it looks | Kinds it returns |
|---|---|---|
| 1. AI tooling and the machine | the repository's MCP configs (`.mcp.json` and the like, key names only), its `.claude/`, `.agents/`, `.codex/` and `.gemini/` folders, the AI CLI the lanes run, on `PATH`, the README, and the files that show AWS use (the AWS paragraph under this table) | `mcp`, `skill`, `plugin`, `tool` |
| 2. Build, test and runtimes | lockfiles, `.nvmrc`, `.python-version`, `.tool-versions`, `Makefile`, package scripts, CI files, `.pre-commit-config.yaml`, husky, the lint and test commands | `tool`, `hook` |
| 3. Data and services | compose files, migrations, test config, dev-server scripts, a test-database pool | `service` |
| 4. Secrets and accounts | env templates such as `.env.example` (key names only), the secret names CI files read, code that reads env vars, the trackers, design tool and inboxes the docs name | `secret`, `account` |
| 5. Network and devices | the README and docs, CI files and base URLs: VPN, tunnels, private and staging hosts; `ios/`, `android/`, app and test config: phones, simulators, device hosts | `network`, `device` |
| 6. The lanes | the board's installed lanes: `$REPO_DIR/.workflow/workflows/*.yaml` (`requires.tools`, `env`, `mcp`, `skills`, `plugins`), the step prompts in `$REPO_DIR/.workflow/prompts/`, the project plugin's config keys, the integrations (`wf integration list -w "$REPO_DIR/.workflow"`) and the connections (the names under `connections` in `$REPO_DIR/.workflow/plugins.json`) | any kind |

The lanes area is the authority on what the board needs: it alone sets
`lane_required: true` and fills `needed_by` with the names of the workflows
that need a piece, among them a piece a step prompt names that no `requires`
declares.

Area 1 also lists the AWS toolkit when the repository shows AWS use, by the same
signals as step 3c's AWS paragraph: `cdk.json`; `AWSTemplateFormatVersion` or
`AWS::` in templates; `provider "aws"` in Terraform; `boto3`, `@aws-sdk/` or
`aws-sdk` in the dependencies; an AWS deploy file (`buildspec.yml`,
`appspec.yml`, `serverless.yml`, an ECS task definition). The item is the
`aws-core` plugin (`plugin:aws-core`) on a Claude Code board and the `aws-mcp`
server (`mcp:aws-mcp`) on a Codex or Gemini board, with the files that decided
it as evidence. Only area 1 lists it, and its brief carries the rule (the
AWS bullet), because a sub-agent sees nothing but the brief. On a board with the
lanes' shared toolkit its setup is step 3c's `aws_toolkit: per-task` and `wf assemble`
(step 4a then installs the plugin or names `aws-mcp`), never the plugin install alone,
which leaves the lanes' AWS rules off; only on a board with the user's own workflows
is it the plain install.

The brief each sub-agent gets, with its area and the two paths filled in and
the key-name lister pasted in where the brief says (the next paragraph):

```text
Audit one area of an existing project for the harness it needs to run AI work
end to end. Area: <the area, and where it looks>. Repository: <REPO_DIR>.
Board: <REPO_DIR>/.workflow (installed lanes in workflows/, step prompts in prompts/).
- Look only where your area says. Read files and run read-only checks
  (command -v, a version flag, a listing). Install, start, change and commit nothing.
- Secrets are names only. Never read, print or store a secret's value. Never
  open an env file, a credentials or key file, a keychain or a login store. For
  a file that can hold one (an env template, an MCP config), list its key names
  with the key-name lister below, never its lines and never a filter of your own
  (sed, grep, awk). When the lister refuses a file, read it no other way, and
  make up no item and no name for it: list the file in not_read instead (next
  bullet). The user is asked what such a file holds.
  <the key-name lister: the Python block under the skill's Rules, pasted in whole>
- Return only a JSON object, {"items": [<item>, ...], "not_read": ["<file>:
  <why it was not read>"]}, not_read empty when the lister refused nothing.
  An item is:
  {"id": "<kind>:<slug>", "kind": "<kind>", "name": "<name>",
   "status": "present" | "missing" | "unknown",
   "evidence": ["<file or command>: <what it shows>"],
   "needed_by": [], "lane_required": false,
   "setup": {"who": "ai" | "user" | "admin", "steps": "<what sets it up>",
             "user_steps": [], "admin_steps": []},
   "proof": {"command": "<the command that proves it>", "last": null}}
  kind is one of mcp, skill, plugin, tool, secret, service, network, device,
  account, hook. A plugin is an AI CLI's plugin, never the board's own lanes.
  A secret's name is its env-var name. A slug is the name in lower case,
  letters, digits and - only.
- AWS (area 1 only; it overrides "look only where your area says" for these
  files). Open `cdk.json`, Terraform files, CloudFormation or SAM templates,
  `serverless.yml`, `buildspec.yml`, `appspec.yml`, ECS task definitions and the
  dependency files. If one shows `cdk.json`, `AWSTemplateFormatVersion` or `AWS::`,
  `provider "aws"`, `boto3`, `@aws-sdk/` or `aws-sdk`, or an AWS deploy file, return
  one item, `plugin:aws-core` on a Claude Code board or `mcp:aws-mcp` on a Codex or
  Gemini board, with those files as evidence. Its setup.steps: on a board with the
  lanes' shared toolkit, set `aws_toolkit: per-task` in toolkit.config.yaml and run
  `wf assemble` (step 4a installs the plugin or names `aws-mcp`); on a board with the
  user's own workflows, the plain install. Never the plugin install alone on the
  first.
- Every item names its evidence: the file that shows the project or its lanes
  need the piece, and the check you ran. Something nothing needs is not an
  item, even when it is missing. Mark it missing only when a check you ran
  says so. A need no file backs, or a state
  you could not check, is unknown, never missing.
- Leave needed_by empty and lane_required false, unless your area is the lanes:
  then needed_by names each workflow that needs the piece, and lane_required is
  true.
```

A sub-agent starts with a fresh context and never sees the Rules, so the brief
carries the lister itself: paste the whole Python block under the Rules into
the brief where it says so, unchanged. A brief without it sends each
sub-agent to write a filter of its own, and a filter that does not match
prints the line, a secret included.

**Secrets are names only.** You and the sub-agents never read, print or
store a secret's value, never read a credentials or secret file, and never
take one in the chat: a `secret` item carries its env-var name, and the user
writes the value with step 5's command.

Two items as they sit in a sub-agent's `items`:

```json
[
  {"id": "tool:node", "kind": "tool", "name": "node", "status": "missing",
   "evidence": [".nvmrc: 22", "command -v node: not found"], "needed_by": [], "lane_required": false,
   "setup": {"who": "ai", "steps": "install Node 22 for this user", "user_steps": [], "admin_steps": []},
   "proof": {"command": "command -v node && node --version", "last": null}},
  {"id": "secret:example-api-key", "kind": "secret", "name": "EXAMPLE_API_KEY", "status": "unknown",
   "evidence": [".env.example: EXAMPLE_API_KEY"], "needed_by": [], "lane_required": false,
   "setup": {"who": "user", "steps": "", "user_steps": ["write EXAMPLE_API_KEY with step 5's secret command"], "admin_steps": []},
   "proof": {"command": "the key-name lister lists EXAMPLE_API_KEY in the board env file", "last": null}}
]
```

**2. Merge into one list and record it.** Join the six answers' `items` into
one `{"schema": "wf.harness-audit/1", "items": [...]}` file,
`~/wf-harness-audit-myproject.json`:

- A file in an answer's `not_read` is no item: the record's `secret` name is
  an env-var name, and nobody has read the names in that file. Join the six
  lists, a file once, and keep it for part 3, which asks the user what it
  holds. A file the board's list already has names for (items whose evidence
  reads "<file>: named by the user") is not asked about again: keep those
  items as the list has them, since a re-audit cannot read the file either.
- One item per `id`: join the evidence and `needed_by` of every area that
  found it, without repeats. `lane_required` is true when the lanes area says
  so. A status a check backs beats `unknown`; when two checks disagree, keep
  `missing`.
- A piece the board's list already has keeps the `id` it has there (read the
  list with `wf harness audit --show --json -w "$REPO_DIR/.workflow"`), so
  its pick carries over: a re-audit's sub-agents may spell its slug or name
  another way. A new piece's slug is its name in lower case, every other
  character a `-`.
- One piece, one item: the same tool, server or name found under two slugs is
  one item, named the way the lanes name it, else the way its command is
  spelled. A piece two areas file under different kinds is one item, under
  the kind the areas table gives it (a VPN is `network`). The record refuses
  two MCP server, skill or plugin items naming one piece.
- `needed_by` names only workflows this board has (`ls
  "$REPO_DIR/.workflow/workflows"`), and is empty when no lane needs the piece.
- Drop an item whose evidence shows nothing that needs it. Give each item
  the proof part 4's table names for its kind. Leave `choice` out.

```bash
. ~/.wf-setup-myproject.env
wf harness audit --record ~/wf-harness-audit-myproject.json --json -w "$REPO_DIR/.workflow"; echo "exit=$?"
```

Exit 1 names every problem and writes nothing: correct the list and record it
again. An item recorded with no `choice` keeps the pick the board already has
for it, so running this step again never loses a pick.

**3. Show one table, then one question.** Read the stored list back:

```bash
. ~/.wf-setup-myproject.env
wf harness audit --show --json -w "$REPO_DIR/.workflow"
```

Show the user one table of it, a row per piece: kind, piece, status (present,
missing, can't tell) and needed by. Under it, one line for each file kept from
part 2's `not_read`: "Not read: `<file>` (<why>); the names in it are not
audited yet". Then put one question with the structured question tool, as the
interview's **How to ask** says. It covers the pieces that are missing or
can't tell; a present piece needs nothing. Leave out every piece the stored
list already has picked `not_needed`: someone said so, and a re-audit never
brings it up again (its row reads "not needed"). With nothing left and no
file not read, there is no question: go on to step 4. This is the run's one
question about what the audit found, and it brings up nothing the interview
decided.

A file that was not read is asked about inside this question, never read
another way (the Rules): its text names each such file and asks which variable
names it holds, names only and never a value, in the answer's free text. Each
name the user gives becomes a `secret` item (status `unknown`, evidence
"<file>: named by the user", the proof of any secret), added to the list
before the picks are written, so it takes the answer's pick like any other
piece: `later` under the first and third choices, one more piece of its group
under the second. A file the user gives no names for stays a "Not read" line,
and the outcome you report at step 6 says its names were not audited, so a
task held later for a missing name is no surprise.

- **Set up everything the lanes need now (recommended)**: each piece the lanes
  need (`lane_required`) is picked `now`, every other piece `later`.
- **Pick piece by piece**: one group (kind) at a time, at most four pieces at
  a time, each piece offering set up now, later or not needed (now first for a
  piece the lanes need, later first for the rest).
- **Later**: every piece is picked `later`. It stays on Settings > Harness and
  in `wf doctor`, and a missing MCP server, skill or plugin the lanes need
  holds the tasks that need it, with its fix.

Write each pick into its item as `"choice": {"pick": "now"}` (or `later`,
`not_needed`; the engine stamps who and when) and record the list again with
step 2's command, before setting anything up. A missing MCP server, skill or
plugin the lanes need, picked now or later, then goes into
`WF_HARNESS_REQUIRE`, so `wf harness check` can prove it and tasks that need
it hold with its fix instead of failing mid-step. One a workflow's `requires`
already declares is listed under `skipped` with its reason: the Harness
already holds on it.

**4. Set up the "now" pieces, in dependency order**: tools, then network,
then services and devices, then accounts and secrets, then AI tooling (MCP
servers, skills, plugins), and hooks last, since a hook's proof runs the
project's own commands. For each piece:

1. Say what you will do.
2. Do the part you can do as this user: a per-user install or setting the
   pick covers. Install no system package and make no admin change: an admin
   step is the user's, named with its exact command as step 5 does, and needs
   the installer's one consent (the rules). A tool, MCP server, skill or
   plugin a workflow's `requires` declares is the board pass's: step 4
   installs it, so leave it to step 4.
3. Hand the user only the part that is theirs, as one command: a secret with
   step 5's secret command (`wf_secret NAME FILE`; FILE is the one doctor
   names for a name a workflow declares, else the board env file step 5
   makes, which the loop loads for every AI step), a sign-in with its own
   login command, an admin step.
4. Run its proof and write it into the item: `"proof": {"command": "...",
   "last": {"at": "<UTC time>", "ok": true, "output": "<its first lines>"}}`.
   A piece is recorded `present` only when its proof passed, never because a
   command ran. A failed proof stays `missing`, with the failure in
   `proof.last.output` and `"ok": false`, and the walk moves on to the next
   piece.

| Kind | Proof |
|---|---|
| `mcp`, `skill`, `plugin` | the engine's own: `wf harness check --json -w "$REPO_DIR/.workflow"` reads the piece `ready`; for one no lane needs (it is not in the Harness), the AI CLI's own listing of its MCP servers, skills or plugins |
| `tool` | `command -v <tool>` and its version flag |
| `secret` | the engine's own for a name a workflow's `requires.env` declares: `wf doctor --json -w "$REPO_DIR/.workflow"` has no `required_env` finding whose `subject` is the name; for another name, the key-name lister under the rules lists it in the file it was written to. The output recorded is "set" or "not set", never anything from the file |
| `service` | a probe you write and the user approves before it runs: reset the test database with the project's own command, or one request to the dev server |
| `network` | a reach probe the user approves: one HTTP request (`curl -sS -o /dev/null -w '%{http_code}' <url>`) or one TCP connect |
| `device` | list the devices on the device host, with a command the user approves |
| `account` | the connection's own check (`wf integration verify <name> -w "$REPO_DIR/.workflow"`), or the service CLI's own sign-in status (`gh auth status`) |
| `hook` | run it once in a scratch clone of the repository (`git clone -q "$REPO_DIR" "$(mktemp -d)/repo"`), never in the user's checkout, with a command the user approves; remove the clone afterwards |

When the walk is done, record the list again with step 2's command, every
pick, status and proof in it.

**How the next steps pick up from it.** Step 4's board pass installs what
the lanes declare, as before. Step 5 takes every secret picked now that is
still missing, beside the ones the board pass names. `wf doctor --onboarding`
stays the finish line (step 6): its `harness_audit` rows name each piece
picked now or later that is still missing, with its setup steps, and a piece
in the Harness shows on its `harness` row instead. Once step 6 is done, run
the proof of each piece the board pass set up and record the list again, so
the record says what is present. Run this step again on request (after a big
change to the repository): the record keeps every pick.

**Verify**: `wf harness audit --show -w "$REPO_DIR/.workflow"` lists every
piece with its pick, each piece picked now is either present on a passing
proof or missing with its failure, and the last `--record` exited 0.

## Optional: copy settings from another machine (a profile)

A profile carries a board's setup **without secrets**: the plugin set with
versions and sources, which extensions are on or off, and the non-secret
settings. It never carries `.env`, `.env.integrations`, `board-users.json`,
tasks or pauses.

If the engine has the command (`wf profile --help >/dev/null 2>&1 && echo yes`;
an engine without it exits 2), use it:

```bash
. ~/.wf-setup-myproject.env
wf profile apply <profile-file> --repo "$REPO_DIR"
```

On an engine without it, do the same by hand from files the user copies off
the other machine (`<ws>` is its `.workflow` directory):

| From the other machine | Apply here |
|---|---|
| `wf plugin status --repo <repo>` (versions) | step 3b with `TAG=wf-toolkit-v<version>`; step 3d with `<extension>@<version>` |
| its project plugin's `toolkit.config.yaml` | the `plugin` section of the answers file (step 3c) |
| `<ws>/settings.json` | each key's value in the answers file's `settings` section |
| `<ws>/integration-overrides.json` | each extension's `enabled` in the answers file's `integrations` section |
| each extension's non-secret values: `curl -s localhost:<port>/api/integrations/<name>/config`, its `values` | that extension's `config` in the answers file's `integrations` section |

Never ask for, copy or accept the other machine's `.env`, `.env.integrations`
or `board-users.json`: those hold its secrets. Secrets are re-entered here in
step 5.

## Step 4. The board pass

### 4a. Install what the lanes need, and the board's services

The board pass first applies the answers file through the board's own writers
(its settings, each extension's switch and values, the deferred stages; one
`answers.<section>.<key>` step each), naming as a need what only the user may
do: adding a viewer, turning merging on. Then it reads the lanes this board
now has and installs, as this user, everything they declare: the tools, the
AI CLI each agent step runs, the hook `python3`'s modules, CLI plugins, MCP
servers and skills. Then it installs the board's loop and dashboard as this
user's services (`board.services`), registers the board's own MCP server
(`wf mcp serve -w <workspace>`) at user scope with each AI CLI the lanes run,
each CLI its own way (`board.mcp.<cli>`), so the user's own AI sessions can
read and act on the board, and finishes on `wf doctor --onboarding --smoke`
(`board.doctor`), which spends one agent run. The yes from step 2 covers it.
Show the plan first; it changes nothing:

```bash
. ~/.wf-setup-myproject.env
wf setup install --board "$REPO_DIR/.workflow" --answers "$PLUGINS_DIR/$BOARD.answers.json" --port "$PORT" --json --plan > ~/wf-install-myproject.board.jsonl; echo "exit=$?"
python3 ~/.wf-setup-myproject.read.py ~/wf-install-myproject.board.jsonl
```

Exit 2 with no plan is a refused answers file: the lines name every fault
(never a value), and nothing was written. Correct the answer in the settings
file, run step 3c's block again (it rewrites the file first, then stops at the
plugin that is already there, as expected) and step 3e's, then this one.

Tell the user what it will install (the `MISSING` lines) and which steps are
admin (they come back as needs). The AI CLI it names (`require.tool.<cli>`)
is the one answer 4 chose; any other is a mismatch to report, not a new
question. With the user's own workflows, the starter workflow's agent step names the
board's default AI CLI, so it names that one. If anything there was not in what they said
yes to (the disk rule included), ask before going on. Then run it:

```bash
. ~/.wf-setup-myproject.env
wf setup install --board "$REPO_DIR/.workflow" --answers "$PLUGINS_DIR/$BOARD.answers.json" --port "$PORT" --json > ~/wf-install-myproject.board.jsonl; echo "exit=$?"
python3 ~/.wf-setup-myproject.read.py ~/wf-install-myproject.board.jsonl
```

A first run is seldom done: it names sign-ins and secrets (step 5), admin
steps for the user, and doctor rows. Steps 4b to 6 work through them.

The dashboard it installs is **writable**: it saves settings and answers
checkpoints. The engine's own guidance for a machine
that runs the loop is a read-only dashboard (`WF_DASHBOARD_READONLY=1`), so the
loop is the only writer of task files. The installer has no read-only option,
and the next board pass rewrites the services, which undoes a hand edit of
either. Tell the user; if they want it read-only, put the line
`WF_DASHBOARD_READONLY=1` in the board env file (step 5 makes it), which the
dashboard loads at start, then restart both services as step 5 says.

The board's MCP entry is named `board`, or `board-<board name>` when this
machine already has a `board` entry (another board's, or the user's own). A
re-run leaves a right entry as it is and never touches an entry under any
other name. When both names are taken by other entries, `board.mcp.<cli>` is a
`conflict` need whose command replaces `board-<board name>`: it changes an
entry of the user's, so ask before running it. Doctor's `board_mcp` row proves
the entry: the CLI's own `mcp list` names it, and one `board_info` call through
it answers.

**Verify**: the reader prints a `VERDICT:` line and no `FAIL board.services`
or `FAIL board.mcp.` line, and the dashboard answers:
`curl -s "localhost:$PORT/api/version"`. If `board.services` or a
`board.mcp.<cli>` step waits on an item (`skip`) or names a need, deal with
that need, then run the block again.

### 4b. The trackers

With the user's own workflows (`LANES=own`), skip this step: no tracker
extension is installed.

The board pass wrote each extension's values and switched its poller on or off
from the answers file (answer 2): `integrations.github` always, since the lanes
call its actions, and `integrations.jira` when Jira was chosen. Its
`answers.integrations.*` lines show each one written or already so. Read back
what the GitHub extension holds:

```bash
. ~/.wf-setup-myproject.env
curl -s "localhost:$PORT/api/integrations/github/config" | python3 -c 'import json, sys; print(json.dumps(json.load(sys.stdin)["values"], indent=2))'
```

A poller ships **off**, and `GITHUB_INTAKE_ENABLED: true` alone does not
switch it on: the file's `enabled: true` is what does, through the writer
`wf integration enable github` uses. Its status card
(`.workflow/integrations/github.json`) appears after the loop's next
integration pass (five minutes by default). Run the board pass again (step 6)
after it exists. Until a finished pass has run a poller, or the next one is
overdue, doctor grades it with no card as waiting. Run it again after about five
minutes rather than at the time it names: that time is only when a missing card
becomes a refusal. Jira's API token is a secret: step 5.

If answer 2 chose GitHub issues, check that the three labels exist in each
repository (`gh api 'repos/<owner>/<name>/labels?per_page=100' --jq '.[].name'`;
`gh api` avoids the GraphQL limit that `gh label list` can hit). If any is
missing, ask before creating them: they change a shared repository. Name the
labels and why the poller needs them, offer to create them
(`gh label create <name> -R <owner>/<name>`), and accept "I'll create them
myself".

`GITHUB_ROUTER_WORKFLOW` names the workflow a seeded issue lands in. Without it
(or `GITHUB_WORKFLOW`) the poller reports itself unconfigured on every pass.
`intake-router` is the lane that reconciles an issue and lets a human confirm
the route; `wf workflow check` lists it.

The file carries every required key, including those with a default: the
extension records them as required, and doctor refuses a required key that is
only a default (the board pass names it as a `doctor.required_env` need).
**Verify**: the values above are the file's, and the reader shows no
`FAIL answers.` line.

### 4c. Safe defaults

Live-behaviour switches stay at their safe values unless the user chose
otherwise in the interview, and the answers file wrote them: auto-merge off
unless answer 6 opted in (even then the user runs the command the board pass
names), and testing after merge on only for answer 3's "now" (for "later",
the deferral alone holds it off). The engine's default for the latter is on,
which parks every approved task waiting for a test environment.

The loop dispatches only work someone **armed** (from the dashboard, or
`wf cycle arm`); a new board does nothing until then. That is intended.

A new board starts with `WF_MCP_ALLOW=[]`: AI steps reach only the MCP servers
the board requires, and doctor's `mcp_allow` row lists what they reach and
what is hidden. If a lane's prompts use another server, ask the user before
letting it through, then:

```bash
. ~/.wf-setup-myproject.env
wf settings set WF_MCP_ALLOW '["<server>"]' -w "$REPO_DIR/.workflow"   # names as the agent CLI's MCP list prints them
```

A new board also starts with `WF_STEP_SKILLS=isolated` and
`WF_MODEL_EFFORT={"opus": "xhigh"}` (step 3d reads both and tells the user before
any step runs).

The fallback model is on by default, with nothing written: while a Claude Code
step's own model is at its usage limit, the step runs on the newest Sonnet until
the reset. Codex, Gemini and local-model steps, and Claude on Bedrock, Vertex or
a gateway, get no default and wait. Tell the user that, and that
`wf settings set WF_LIMIT_FALLBACK_MODEL off -w "$REPO_DIR/.workflow"` makes a
capped step wait instead. An engine whose `wf settings get WF_LIMIT_FALLBACK_MODEL`
prints no model is older than this default: there a capped step waits.

Answers entered by a session are on by default too, with nothing written: when
the user answers a task's question in a message or on another screen, a session
they work with can record it with `wf task ruling`, and the task says a session
entered it. The board's own AI steps, chat, routines, hooks and pollers cannot.
Tell the user that, and that
`wf settings set WF_SESSION_RULINGS off -w "$REPO_DIR/.workflow"` turns it off.
An engine whose `wf settings get WF_SESSION_RULINGS` prints `"off" (default)`, or
that knows no such setting, is older than this default: there it is off already.

On Linux the memory floor is on by default, with nothing written: once the memory
available on this machine is under a fifth of it (at most 2048 MB), the board
starts no new work until twice that has been available for 5 minutes. Running
steps go on. On a Mac it is off until a number is set. Tell the user what holds
for their machine, and that
`wf settings set WF_EXEC_MEM_FLOOR_MB <MB> -w "$REPO_DIR/.workflow"` sets another
number and `0` turns it off. `wf settings get WF_EXEC_MEM_FLOOR_MB` prints the
number in force. An engine that prints `"0" (default)` there, with no rule after
`default`, is older than this default: there it is off.

It starts with `WF_CHECKOUT_ENV_ALLOW=[]` too: a hook marked `checkout_code: true`
(it runs the project's own code, a test suite for example) gets no token from the
environment, and on Linux the board's own processes hide theirs from it. The
first half is the engine's default on every board; the hiding needs the list
written, as `wf init` does. A test that fails for want of a variable says which
one and prints the command. If the user says such a hook needs one, a test key
for example, name only that one (`off` instead of a list turns it all off):

```bash
. ~/.wf-setup-myproject.env
wf settings set WF_CHECKOUT_ENV_ALLOW '["<NAME>"]' -w "$REPO_DIR/.workflow"
```

**Verify**: `wf settings get WF_STEP_SKILLS -w "$REPO_DIR/.workflow"` prints
`isolated` (or `inherit` if they chose it). The `step_skills` row of
`wf doctor` is OK when it names no step it would refuse. After `inherit` on an
AI with no measured isolated start, the row still WARNs while the user has
items of their own in the home folder, and its fix names them: that is
expected, see step 3d.

**Verify**: `wf settings get WF_QA_APPLICABLE -w "$REPO_DIR/.workflow"` prints
answer 3's value from `settings.json`, and for "later" no value of the board's:
`wf stage deferrals -w "$REPO_DIR/.workflow"` lists the deferred stage instead.
With the user's own workflows it prints no value of the board's either: answer
3 is not written, and a QA stage is one their workflows declare.

## Step 5. Secrets and sign-ins (user steps)

The board pass named every required key the installed plugins declare that no
reader can see: each is a `doctor.required_env` need in the reader's output
(step 4a), its detail starting with the key's name and its fix naming the
file. For an extension's key, that fix says `set KEY in <ws>/.env`; an
extension's key goes through its config writer instead, which writes
`<ws>/.env.integrations`, read by doctor and the pollers as well. For each
key, decide which kind it is and where it goes:

| Kind | How to tell | Who writes it, where |
|---|---|---|
| An extension setting that is not secret (`GITHUB_REPOS`, labels, switches) | the extension's config schema (`GET /api/integrations/<name>/config`) types it as anything but `secret` | you, in the answers file's `integrations` section (step 3c), which the board pass writes |
| An extension secret | that schema types it `secret` | the user, in the dashboard's Extensions page (a write-only field), through the tunnel in "Reach the dashboard" |
| Any other secret (a token, password or key a workflow declares) | the name ends in `TOKEN`, `SECRET`, `PASSWORD` or `KEY`, or the user says so | the user, with the command below, into the file doctor's fix names |

**The secret command.** Give the user this block to paste into **their own
terminal on this machine** (not into this chat). It reads the value without
echoing it, refuses to overwrite a value already set, and keeps the file 0600:

```bash
wf_secret() {  # usage: wf_secret KEY FILE
  local k="$1" f="$2" v
  case "$k" in ""|*[!A-Za-z0-9_]*) echo "bad key name"; return 1;; esac
  umask 077; touch "$f" && chmod 600 "$f" || return 1
  if grep -q "^$k=" "$f"; then echo "$k is already set in $f; nothing changed"; return 1; fi
  IFS= read -rs -p "Value for $k (not shown): " v; echo
  [ -n "$v" ] || { echo "empty; nothing written"; return 1; }
  case "$v" in *"'"*) echo "contains a single quote; use the dashboard instead"; return 1;; esac
  [ -s "$f" ] && [ -n "$(tail -c1 "$f")" ] && echo >> "$f"
  printf "%s='%s'\n" "$k" "$v" >> "$f"; unset v
  echo "$k written to $f (value not shown)"
}
wf_secret MY_API_KEY "$HOME/code/myproject/.workflow/.env"   # example: KEY and the file doctor named
```

Afterwards you may check that a key is present: list the file's key names with
the block under the rules, which prints names and never a value.

**The board's `GH_TOKEN` goes in the board env file**,
`/etc/workflow-engine/projects/$BOARD.env`, on Linux and macOS alike: never
`.workflow/.env` and never a plist. The loop and the dashboard load it at
start for every key their service does not set, so every AI step they run
gets it, unless the board sets `WF_STEP_ENV=allowlist` (see the next
section). Doctor names this file when a `GH_TOKEN` is missing. Only when the
board needs a token rather than `gh`'s stored login (step 1a):

1. The one admin step. The user runs it in their own terminal, as the user the
   services run as, after `. ~/.wf-setup-myproject.env` sets `BOARD`:
   `sudo install -d -m 0755 /etc/workflow-engine/projects`, then, only if
   `/etc/workflow-engine/projects/$BOARD.env` is not there yet,
   `sudo install -m 0600 -o "$USER" -g "$(id -gn)" /dev/null "/etc/workflow-engine/projects/$BOARD.env"`.
   It makes that directory and an empty file the user owns, mode 600, and
   changes nothing else. No `WF_WORKSPACE` line goes in the file: that line
   makes it declare a system unit, and `wf service install` then refuses this
   board.
2. The user writes the token with the secret command, as themselves:

```bash
. ~/.wf-setup-myproject.env
wf_secret GH_TOKEN "/etc/workflow-engine/projects/$BOARD.env"
```

3. You restart both services so they load it, if the board pass already
   installed them: `wf service uninstall --workspace "$REPO_DIR/.workflow"`,
   then the board pass (step 6) installs and starts them again. The board
   pass alone leaves a running service whose unit did not change as it is, so
   it would not load the file. On Linux the uninstall refuses while the loop
   runs a step and names it: run it again once that step is done.

**A `GH_TOKEN` already in `.workflow/.env`** (an earlier version of this
skill put it there) moves to the board env file. The user does steps 1 and 2
above and deletes the `GH_TOKEN=` line from `.workflow/.env` in their editor;
then you do step 3. A copy left there still wins for the pollers, `wf act`
and connection probes, which lay `.workflow/.env` over the service's
environment. A `wf exec` or `wf run` typed in a shell never reads the board
env file: it gets the shell's environment and `.workflow/.env`.

**Sign-ins.** The user also:

- signs in to each agent CLI the lanes pin, as this user, with that CLI's own
  login command (Claude Code: `claude auth login`, or start `claude` and use
  `/login`); the board pass names a signed-out one as `doctor.agent_cli`;
- signs in to each MCP server or plugin the board pass names as a `sign-in`
  need, with the command it names;
- keeps `gh` signed in (done in step 1a). The loop uses that sign-in; a
  `GH_TOKEN` is needed only if the board pass names one, and then it goes in
  the board env file (above).

**Verify**: each agent CLI's own status command reports signed in (Claude
Code: `claude auth status`). The secret needs are re-checked in step 6.

### A least-privilege GitHub token for AI steps

AI steps run unattended with permission prompts skipped, so they can use
everything the GitHub login they inherit allows. That login is a `GH_TOKEN`
(else `GITHUB_TOKEN`) in the loop's service environment, a token a lane
declares in its `env:`, or else `gh`'s stored login from step 1a. Doctor's
`github_token` row names each one and the scopes it carries beyond what the
lanes need. On a board whose GitHub App owns the board repository, the row
says steps use the App instead and there is nothing to trim here.

A board's token lives in its board env file,
`/etc/workflow-engine/projects/$BOARD.env`, owned by the user the services
run as, mode 600, on Linux and macOS alike (step 5 creates it). Never put it
in a plist or in `.workflow/.env`. `/etc/workflow-engine/wf.env`, on a box
that has one, is the updater's: its `GH_TOKEN` installs the engine.

To keep the token from the lanes that do not need it, a lane whose steps run
`gh` or `git` themselves declares `GH_TOKEN` in its `env:` (or `requires.env`)
and the user runs
`wf settings set WF_STEP_ENV allowlist -w "$REPO_DIR/.workflow"`: AI steps
then get only their lane's keys, their AI sign-in and the engine's own
settings. A step's `wf act` needs no declaration: it reads the board env file
itself, so an action keeps the token while the agent's own env does not hold it.
While the setting is at its default, `warn`, doctor's `step_env`
row names every key it can read from the loop's unit files and the board env
file that no lane declares. It cannot read what the loop's launcher adds (the
ssh agent socket `SSH_AUTH_SOCK`, a user manager's session bus and runtime
dir, a hand-started loop's shell), which `allowlist` also keeps from the
steps, and with no loop unit it warns even when the file is clean. Check a
lane that uses git over ssh or `systemctl --user` before the flip. Once the
setting is `allowlist` the row is OK and names the mode, listing no keys.

What the lanes need:

- **A classic token or `gh`'s login**: `repo`, plus `workflow` when a lane
  edits CI files. `read:org` and `gist` are `gh`'s own minimum and are not
  flagged. Anything else (`admin:org`, `delete_repo`, ...) is extra.
- **A fine-grained token**: only the board's repositories, with Contents,
  Pull requests, Issues, Actions and Workflows set to read and write. It has
  one owner, and `gh` is git's credential helper (step 1a), so use one only
  when the private engine, plugin and extension store repositories from
  step 1a belong to that owner too; otherwise updates fail.

If the row warns about `gh`'s stored login, this is a user step: give them
the command with the scopes doctor named, to run in their own terminal as the
user the loop runs as. It opens a browser sign-in.

```bash
gh auth refresh -h github.com --remove-scopes admin:org   # example: the scopes doctor named
```

If the row warns about a `GH_TOKEN` or `GITHUB_TOKEN`, the user makes a new
token without those scopes and swaps it in for the old one in the board env
file: they delete the old line in their editor and write the new one with
step 5's secret command, then you restart both services as step 5 says. Run
doctor again afterwards; the row reads OK once only the needed scopes are
left.

### A GitHub App for the board

Offer this when the board's repositories are on github.com. Skip it, saying
so plainly, on GitHub Enterprise Server (`wf github-app link` says the board
has no github.com repository) or when the user is not an admin of the
repositories' owner (they cannot register an App). If the command refuses for
another reason (a failed `gh` lookup, several owners), its JSON `reason` and
`fix` say what to do; that is not a skip.

Say in plain words what it changes: the board gets its own GitHub API budget
(5,000 requests an hour, growing with repositories and users) instead of
sharing the person's; pull requests and commits made by AI steps show as the
App, not the person; and `gh` calls that need a user, such as `gh api user`,
do not work as the App. If they decline, move on.

1. After `. ~/.wf-setup-myproject.env`, run
   `wf github-app link --json -w "$REPO_DIR/.workflow"`. Give the user its `url`
   (never build the link by hand). It is pre-filled: name, private, no
   webhook, and the permissions the lanes need (metadata read; contents,
   pull requests, issues, actions and workflows write; checks and statuses
   read). If a lane declares a permission beyond those, name it and have the
   user add it on the form. App names are unique across GitHub: if it
   refuses the pre-filled name, the user changes it on the form.
2. The user registers the App, notes its numeric App ID, installs it on only
   the repositories in `repos`, and downloads the private key.
3. The key goes on the board's machine without being shown, outside any
   repository, mode 0600, owned by the user the services run as. On a remote
   box the user first copies the downloaded `.pem` there from their own
   terminal (for example `scp`), never through the chat. Then, after
   `. ~/.wf-setup-myproject.env`, they run
   `sudo install -d -m 0755 /etc/workflow-engine/projects` and
   `sudo install -m 0600 -o "$USER" -g "$(id -gn)" <the.pem> "/etc/workflow-engine/projects/$BOARD.pem"`,
   and delete every downloaded copy. Never read the key, and never take it
   through the chat.
4. Write `WF_GITHUB_APP_ID=<id>`, `WF_GITHUB_APP_KEY_FILE=/etc/workflow-engine/projects/<BOARD>.pem`
   and `WF_GITHUB_APP_OWNER=<owner>` (`owner` from the link) as lines in the
   board env file `/etc/workflow-engine/projects/$BOARD.env`; none is a
   secret. If the file is not there yet, the user makes it with step 5's admin
   step (the `sudo install -m 0600 ... /dev/null` line) first. Then restart
   both services as step 5 says. `wf loop`, `wf dashboard` and `wf act` load
   that file; a `wf exec` or `wf run` typed in a shell does not, so it still
   runs as the person.
5. Finish only on proof: `wf doctor --onboarding` reads the same file. Its
   `github_app` rows must all be OK, and one must read "App <id> is installed
   on <owner> (installation <n>)" with the App's quota beside the person's.
   A single row saying "not configured" means the keys were not found: that
   is not a pass. Otherwise name the failing row and its fix.

### Optional: sign the board's MCP servers in as the board

Offer this when the lanes use an HTTP MCP server that signs in (OAuth), and
the team wants AI steps to act as the board, not as the person whose login is
on this machine. Skip it, saying so, when no step reaches such a server.

1. Run `wf doctor -w "$REPO_DIR/.workflow"` and read the `mcp_signin` rows:
   one per MCP server a step can reach, saying whose sign-in it uses. A row
   that warns "a person's own login" on a server a lane requires or
   `WF_MCP_ALLOW` lists is the one to fix. A local command (stdio) server is
   not something the board signs in.
2. Ask whether the service offers machine clients (OAuth client credentials).
   If it does, that is the better choice, since no person's account is
   involved: the user (or an admin of the service) makes a client for the
   board there. Then the user runs, in their own terminal on the board
   machine, as the OS user the board runs as:
   `wf identity login <server> --url <its https address> --client-id <id> --machine-client -w "$REPO_DIR/.workflow"`.
   It asks for the client's secret at a hidden prompt.
3. Otherwise the user signs in once in a browser as a service account made
   for the board in their identity provider, never their own:
   `wf identity login <server> --url <its https address> -w "$REPO_DIR/.workflow"`.
   On a machine with a browser it opens the link and takes the answer itself;
   on a headless machine, or with `--no-browser`, they open the link anywhere
   and paste the address the last page ends on at a hidden prompt.
4. The person runs these commands, not you: never run `wf identity login`
   yourself, and never ask for a secret, a token or the pasted address in the
   chat.
5. Finish only on proof: run `wf doctor -w "$REPO_DIR/.workflow"` again. It is
   done only when that server's `mcp_signin` row reads OK and says "the
   board's own sign-in". Otherwise name the row and its fix. A row that warns
   that a lane's gemini steps cannot take it means those steps run without
   the board's sign-in: say so, and offer to run them on claude or codex.

`wf identity logout <server> -w "$REPO_DIR/.workflow"` revokes the sign-in at
the service when the service offers that, and signs the board out either way.
Steps on the board's fleet workers use the same sign-in through the board:
never sign the server in on a worker.

### Optional: an AWS role for the board

Offer this when the board runs on an EC2 machine and its steps or hooks call
AWS; then no process the board starts uses anyone's own AWS login, and no key is stored.
The user runs, in their own terminal, `wf settings set WF_AWS_ROLE instance -w "$REPO_DIR/.workflow"` (this machine's instance role) or `wf settings set WF_AWS_ROLE <role ARN> -w "$REPO_DIR/.workflow"` (a role whose trust policy admits that instance role); with it set, leave `aws_mcp_profiles` blank.
Finish only when `wf doctor -w "$REPO_DIR/.workflow"` has an `aws_identity` row that reads OK and names the role; otherwise name the row and its fix.
Steps on the board's fleet workers start from the worker machine's own instance role: with a role ARN they assume that role from it, so each worker machine needs an instance role that the role trusts; with `instance` they act as that worker machine's own role, which is not the board's, so a board with workers on other machines should use a role ARN.

### The sandbox for sandboxed steps (Linux)

Only when an installed workflow has a step with `sandbox: workspace`. Such a
step needs `bubblewrap` and `socat`, and on Ubuntu 24.04 and later also an
AppArmor profile that lets that one program make user namespaces: without it
every sandboxed step is refused.

1. Run `wf doctor -w "$REPO_DIR/.workflow"` and read the `sandbox_ready` row.
   It starts the sandbox for real, with the tools on the loop's own PATH. No
   row has two causes. Either no installed step is sandboxed on this board, so
   there is nothing to do; or `wf settings get WF_STEPS_ON_WORKERS -w
   "$REPO_DIR/.workflow"` says `only`: the board then starts no step itself, so
   doctor stays silent even with sandboxed steps, and each worker machine needs
   `bubblewrap`, `socat` and the profile itself. A worker that cannot start the
   sandbox refuses the step with the reason and the same fix; run that fix on
   the worker, not on the board.
2. A warning ends with its exact fix. It needs `sudo`, so show the user the
   command as printed and what it does (it writes one profile,
   `/etc/apparmor.d/wf-bwrap`, for the one file it names, and loads it); they
   run it in their own terminal. If the row says the program is not owned by
   root, say so, and offer the system's own `bubblewrap` package first.
3. Run `wf doctor` again. It is done only when the row is OK.

Never turn the restriction itself off: that lifts it for every program on the
machine. Claude Code's own error suggests a `sysctl` that does exactly that, so
do not pass that advice on. Do not use Ubuntu's `bwrap-userns-restrict` profile
either: under it the sandbox starts and the commands inside it fail.

### Sandboxing every AI step by default

`wf settings set WF_SANDBOX workspace -w "$REPO_DIR/.workflow"` runs each AI step
sandboxed unless its workflow says `sandbox: off`; read-only steps are not
affected. It changes what every step can do (no user or project skills, no MCP
server outside `WF_MCP_ALLOW`, no board folder inside the step's checkout), so
turn it on only with the user's yes. Then run `wf doctor` and read each
`sandbox_ready` row: it names the steps whose AI cannot run sandboxed on this
machine, which stop until they are routed to another AI or declare
`sandbox: off`, each host the allowed list leaves out, and each credential a
sandboxed step's shell would still hold, with the command for each. Ask the user
which hosts a credential is for; never guess one. Undo with
`wf settings set WF_SANDBOX off`.

### Requiring the sandbox on every AI step

Offer this when the user wants no AI step to run with full access to the
machine. By default a step runs sandboxed only when its workflow says so.

Two values, and the user picks one:

- `require`: each AI step must be sandboxed (`sandbox: workspace`) or read-only
  (`tool_policy: read-only`). The board chat, routines and monitors always run
  read-only, so nothing changes for them.
- `require-all`: for a user whose security rules do not accept read-only in
  place of a sandbox. Each AI step must be sandboxed, read-only or not (a step
  may have both keys), and the board chat, routines and monitors run inside the
  sandbox too.

Say what the sandbox is before they pick. Claude Code's sandbox covers the shell
commands an AI runs; its own file tools are held by permission rules. A
read-only run has no shell, so what the sandbox adds there is that it cannot
read credentials or the board's secret files, and that it does not start where
the sandbox cannot. The Harness's test call and the AI sign-in check are under
neither value: their prompts are fixed and they are given no board work.

1. Run `wf doctor -w "$REPO_DIR/.workflow"` and read the `sandbox_policy` row.
   It names every installed step `require` would refuse, each whose AI cannot
   run sandboxed on this machine (today only Claude Code can) included,
   then what `require-all` would refuse more, the board chat, routines and
   monitors included when their AI cannot run sandboxed here.
2. Show the user that list before anything is turned on: each step on it stops
   running until it is changed. A step gets `sandbox: workspace` in the plugin
   that ships it, never in the installed copy; what a sandboxed step can and
   cannot do is in the workflow-engine-author skill
   (`reference/workflow-yaml.md`, "`sandbox`").
3. With the user's yes, run
   `wf settings set WF_SANDBOX_POLICY require -w "$REPO_DIR/.workflow"`, with
   `require-all` in place of `require` if they picked it. It applies from the
   next step that starts, on the board and on its workers. A refused task waits
   where it is, with the reason on the loop's card, and uses no retry.
4. Run `wf doctor` again. It is done only when the row is OK. Otherwise name
   each step it lists as a remaining need. `allow` turns the rule off.

### AWS logins for the AWS toolkit

Only when step 3c turned the AWS toolkit on. Its docs and skills need no AWS
login. Live AWS calls through its server sign only with the profiles named in
`aws_mcp_profiles` in `toolkit.config.yaml`, which the lanes export to agent
steps as `AWS_MCP_PROXY_PROFILES`. Read-only is IAM's job, not the skill's: the
profiles must be roles that cannot write. Never name a person's own profile.

**First, ask whether the board has an AWS role**: run
`wf settings get WF_AWS_ROLE -w "$REPO_DIR/.workflow"`. When `WF_AWS_ROLE` is
set (see "Optional: an AWS role for the board"), skip the rest of this part: the
server signs as the board's role, and the board's AWS config holds no other
profile, so a name in `aws_mcp_profiles` stops the server in every step. The
login `aws sts get-caller-identity` finds as the user is theirs, not the
board's, so it is no remaining need. Leave `aws_mcp_profiles` and
`AWS_MCP_PROXY_PROFILES` blank. If either already names profiles, tell the user
to clear them: empty `aws_mcp_profiles` in `$PLUGINS_DIR/$BOARD/toolkit.config.yaml`
and do step 1 below, then remove the `AWS_MCP_PROXY_PROFILES` line from the
board env file in their editor and restart both services as step 2 says.

Never read a credential file and never print a secret, here or anywhere. As
the user the board runs as, run `aws sts get-caller-identity`. It prints an
account and an ARN, and no secret. Without the AWS CLI, list only the names of
the `AWS_*` variables in the loop's environment, and whether `~/.aws` exists.

- **A login is found and `aws_mcp_profiles` is blank**: a remaining need. Its
  fix: name the board's read-only profiles in `aws_mcp_profiles`.
- **Profiles are named** (space-separated, in `aws_mcp_profiles` in
  `$PLUGINS_DIR/$BOARD/toolkit.config.yaml`):
  1. Commit, then `wf assemble` and `wf plugin install "$PLUGINS_DIR/$BOARD" --repo "$REPO_DIR"`
     again, so the installed lanes carry the names.
  2. The same names go in the board env file,
     `/etc/workflow-engine/projects/$BOARD.env` (step 5's `GH_TOKEN` part
     makes it), as one line: `AWS_MCP_PROXY_PROFILES="<name> <name>"`. It is
     not a secret, so the user adds the line in their editor. Then restart
     both services as that part's step 3 says
     (`wf service uninstall --workspace "$REPO_DIR/.workflow"`, then the board
     pass). The lanes pin only their own steps, but the server loads in every
     AI step on the board; with the line there, every step and the Harness
     test call sign with these names.
  3. Prove each one resolves with `aws sts get-caller-identity --profile <name>`.
     Then prove a write is denied: get the role's ARN with
     `aws iam get-role --role-name <role name from the assumed-role ARN> --query Role.Arn --output text`,
     then run `aws iam simulate-principal-policy` on it for a few write
     actions (`s3:PutObject`, `ec2:RunInstances`, `iam:CreateUser`). If the
     user has no permission to simulate, say "could not prove". Never say
     "passed" for a write you did not see denied.

With the names in the board env file, the Harness test call (Claude Code
boards only) carries them too, so a wrong name shows there as a server that
does not start. This check is still what proves each name resolves and that a
write is denied.

The server installs per OS user on every CLI (Claude Code's plugin,
`codex mcp add`, `gemini mcp add -s user`). A person's own sessions of that
CLI on that user load it too, and sign with whatever their shell has. Tell the
user.

## Step 6. Run the board pass until it is done

Run the board pass again, the same block as step 4a, after each round of
fixes:

```bash
. ~/.wf-setup-myproject.env
wf setup install --board "$REPO_DIR/.workflow" --answers "$PLUGINS_DIR/$BOARD.answers.json" --port "$PORT" --json > ~/wf-install-myproject.board.jsonl; echo "exit=$?"
python3 ~/.wf-setup-myproject.read.py ~/wf-install-myproject.board.jsonl
```

Show the user every `NEED` and `FAIL` line, and quote the `SIGN-OFF` line as it
is. The pass is done only on **exit 0**, where the reader says `VERDICT: DONE`:
the board pass sets `done` itself, only when doctor's own `signoff.green` is
true (no refusal, the `smoke` row OK, no poller still waiting) and no need is
left. You grade nothing: read `done` and the `needs`, never the rows' words.
Exit 1 is a failed step that a re-run fixes; exit 3 is a need a person owes.

Each run with `--smoke` spends one agent run. While you fix other needs you may
add `--no-smoke` to the command: it re-checks without an agent run, and such a
run is never done. The run you report as the finish must be without it.

**You are done only when** the board pass exits 0, **or** every remaining need
is listed with its fix and who owes it (the table under the settings file).
Known ones:

- `doctor.agent_cli` sends one real model call (one short prompt) to each
  backend and model the workflows run on, so it spends a little of the user's
  AI budget: say so before the first onboarding doctor run (each run sends
  them again). It refuses until the user has signed in to the agent CLI as
  this user (step 5).
- With the user's own workflows, the plugin starts with the starter workflow
  `wf plugin init` writes, so `doctor.workflows_installed` passes. What the
  board's own workflows do is the user's decision, and writing them is the next
  step: the `workflow-engine-author`
  skill ("Without the shared lanes") writes and proves it in
  `$PLUGINS_DIR/$BOARD`, `wf plugin install "$PLUGINS_DIR/$BOARD" --repo "$REPO_DIR"`
  installs it, and then the board pass runs again.
- A `doctor.integration_coverage` need that says waiting is not done, although
  doctor only warns: no finished pass has run that poller yet.
  Run the board pass again after about five minutes; only a run with no
  waiting need finishes. `doctor.loop_heartbeat` right after the services
  started is the same: run it again a minute later.
- With `PR_REPOS` empty (answer 2 watched no pull requests), the board's
  Review comments and Red CI fixer checks say they watch no pull requests
  because `WF_PR_REPOS` is empty. That is the user's choice, not a fault, and a
  `doctor.failed_checks` warning that says only this is no need: in the sign-off,
  name both checks as off by choice, never as failing. `wf settings set WF_PR_REPOS owner/name -w "$REPO_DIR/.workflow"`
  turns them on later.
- `doctor.push_access` refuses when the `gh` account cannot push to `origin`
  (step 3a). That is the user's to grant; the board cannot publish without it.
- `doctor.base_branch` refuses when `base_branch` in the project plugin's
  `toolkit.config.yaml` differs from the repository's default branch: set it,
  commit, then `wf assemble` and `wf plugin install "$PLUGINS_DIR/$BOARD" --repo "$REPO_DIR"`
  again. It warns when the repository has no `origin/HEAD`
  (`git -C "$REPO_DIR" remote set-head origin --auto`).
- `doctor.ai_account` refuses on a board with a chosen AI account
  (`WF_AI_ACCOUNTS`) while some steps keep this computer's own sign-in and
  nobody said whose it is. Ask the user which account this computer is signed
  in to, never guess, then run the fix it names
  (`wf ai-account own <id> -w "$REPO_DIR/.workflow"`).
- A `doctor.oninit_preflight` need that says a lane's on_init hooks were "not
  measured" means the lane has on_init hooks and marks none of them
  `preflight: true`. wf-toolkit's lanes mark theirs, so update an older copy;
  in the user's own workflow, mark the hook that only checks. Doctor only
  warns, but the sign-off does not claim dispatch.
- A `doctor.oninit_preflight` refusal quotes the lane's own pre-flight (for
  example a dirty checkout or stashes). Fix the condition it names, then run
  the board pass again.
- `doctor.smoke` refuses when the hello-world step did not finish on the
  board's AI; its detail names why (usually the same sign-in or model problem
  `doctor.agent_cli` names). It warns, measuring nothing, when the run was
  declined (low disk or memory) or did not finish in time: run it again.
- A plugin's onboarding probe (`doctor.<plugin>.<probe>`) is graded like a
  hook and carries the plugin's own fix. One that says it runs only with
  `--smoke` spends real runs; the board pass without `--no-smoke` runs it.
- An `admin` need (a system package, or `board.linger`: lingering is off, so
  the services stop at logout and do not start at boot, and this user may not
  use `sudo`) is for the user or the machine's owner to run in their own
  terminal, then run the board pass again.
- A `recipe` need is the lane plugin owner's: no installed plugin says how to
  install that item. Report it with its fix; the user may install it by hand.
- A `conflict` need on `board.services` names what is in the way (another
  board's service, or a port in use): set the next free `PORT` in the settings
  file, never move the other board's.
- `answers.viewers.<name>` is the user's: `wf user add` prints that person's
  key once, to hand over privately, so the installer does not run it.
- `answers.settings.WF_AUTO_MERGE` comes only when answer 6 chose merging: the
  user runs the `wf settings set … --yes` it names; the installer never says
  yes for them.
- Phone and other-device access (answer 7) is not a line the pass prints:
  the installer does not set up the tailnet. Once the pass is done, set it up
  with the tailnet path of "Reach the dashboard from your other devices".
- No test command (step 3a found none) is not a line either: the lanes' test
  gate refuses every landing until the user names the command and you set
  `test_gate_command` in `$PLUGINS_DIR/$BOARD/toolkit.config.yaml`, commit,
  `wf assemble` and `wf plugin install "$PLUGINS_DIR/$BOARD" --repo "$REPO_DIR"`.

**Then say what it means**, in one sentence: a task can run end to end on this
board (armed, dispatched by the loop, worked by the agent CLI, published), or
it cannot yet and what stops it. The needs and doctor's sign-off are the
evidence for that sentence; a list of healthy mechanisms is not the sentence.
No task has run at this point, so say that as well: the first task the user
arms is the proof.

Once the pass has exited 0, two offers are left, in this order: "Optional:
Design my dashboard", then "Optional: Write down what the repository protects".

### How long to keep the session records

The pass may end with a `doctor.session_records` need: nothing sets how long
Claude Code keeps its session records, so it deletes them after 30 days. Ask the
person once, here: it is not a ninth interview question. Say both sides: kept
longer, the records still show what an agent did and read; kept longer, they
also hold sensitive text longer. Offer:

- *Keep them*: 3650 days (recommended on a client's machine)
- *Claude's own 30 days*, written down on purpose
- *Their own number* of days, a whole number of 1 or more

Write only after their answer, and only `cleanupPeriodDays`, into the settings
file the need's fix names (the loop user's own), keeping everything else in it.
A file that does not parse you leave as it is, and tell them. A
`session_records` need that says it could not tell is that case: name the file
it names.

## Optional: Design my dashboard

Offer this only after step 6 has signed the board off (exit 0): a person
judges a dashboard best on their own real data, and a board that runs has
some.

Give the user the board's own read-only page first, whatever they answer next:
`http://127.0.0.1:$PORT/my` on this machine (from another device, the address
they use there, with `/my`). It shows the default page until they choose
their own. The full dashboard's header has no link to `/my` yet, so they
bookmark it.

Then offer it in one sentence: "Do you want a page of your own at `/my`, made
for how you work? I build two or three on your board's data and you pick
one." On a yes, follow the `design-my-dashboard` skill: it has its own few
questions and finishes on `wf doctor`'s `custom_dashboard` row. On a no, they
can still say "design my dashboard" at any time.

Whatever they answer, go on to "Optional: Write down what the repository
protects" next (after a yes, once that skill has finished).

## Optional: Write down what the repository protects

This too is only for a board step 6 signed off, and only when the user's
repository has code and no `SECURITY.md` at its root, on disk or on its
default branch. If it has one, say nothing.

Offer it in one question: "Do you want a two-page `SECURITY.md` that says what
this repository protects and who it trusts, drawn from your code, for you to
read before anything is committed: yes or no?" On a board with the shared
lanes, add that their security review reads the file once it is merged.

**Only on a yes**, write the file on a new branch cut from the default branch,
in a git worktree of its own: the board works from the user's checkout, so that
one stays on its branch. Use these four headings, word for word:

- `## What we protect`: the data, keys and rights that matter here.
- `## Who we trust, and who we do not`: each kind of person, program and input,
  and what it may do.
- `## The walls, and the gaps we accept`: each wall with the file or test that
  proves it, and only the gaps the repository already says it accepts.
- `## What to report, and what not to`: what a reviewer should raise, and what
  is already known.

**Check every sentence against the code** before it goes in, and keep the file
to two pages. No secret, and no real host, account or customer name. If you
find a weakness nobody has fixed, tell the user here and never write it into
the file.

**Show the user the file** and say where it is. It is theirs to decide on:
never commit it, push it or open a pull request for it unless they say so.

**On a no, or no answer,** write nothing. They can have it at any time by
saying "write down what this repository protects".

## Optional: a model on this computer (Ollama)

Claude Code can run a board's steps on a model on this machine instead of an
Anthropic account. The board keeps the `claude` CLI; only where it sends its
requests changes.

1. Install Ollama (https://ollama.com/download) and download a model that can
   use tools: `wf agent models --backend claude-local` lists the suggested ones.
2. Give the model room: set Ollama's context length to 64k
   (`OLLAMA_CONTEXT_LENGTH=64000`, then restart Ollama).
3. Point the board at it:
   `wf settings set WF_LOCAL_MODEL <model> -w <ws>` (the address defaults to
   Ollama's own; set `WF_LOCAL_MODEL_URL` only for another server).
4. Route steps to it: Settings > AI models > Claude Code > Running on: This
   computer, or `wf settings set WF_MODEL_OVERRIDES '{"*": {"backend": "claude-local"}}' -w <ws>`.
5. Prove it now: `wf agent probe --backend claude-local -w <ws>` (it runs in
   this shell). Once the board pass has started the loop (step 4), prove it
   where steps run: `wf agent check --backend claude-local --wait -w <ws>`, then
   `wf doctor --onboarding -w <ws>` — every `local_model` row must be ✓.

A lane that has not run on this computer yet still runs, with a warning
before each step until that step has finished here once.

## Optional: Run AI steps as a separate OS user

Only when the user asks for it, and only after step 6 has signed the board
off. By default an AI step runs as the board's own OS user, so it can read
whatever that user can: the board's tokens, its settings, the other tasks.
Here every step runs instead on a fleet worker on this same machine, started
as a second OS user that shares no file with the board.

Tell the user first what changes: the board chat, checkpoint discussion,
routines and `wf eval` stop working while it is on, since each runs an AI as
the board's user. It also needs the board's own GitHub App ("A GitHub App for
the board"), which makes a short-lived push key per task, and repositories
whose `origin` is an https github.com address. With no push key, no task goes
to a worker.

`wf-agent` below is the second user; the name is the user's choice. You run
the fenced blocks. The user runs the commands written in a line of text, in
their own terminal after `. ~/.wf-setup-myproject.env`: they need `sudo`, or
print a key or a code that must not reach this chat. On Linux:

1. **Make the user**: `sudo useradd --create-home --shell /bin/bash wf-agent`.
   Then check it, and that the board's folders are closed to it:

   ```bash
   . ~/.wf-setup-myproject.env
   id wf-agent
   stat -c '%a %n' "$HOME" "$REPO_DIR"
   ```

   `id` must show its own group and no other. Never add this user to
   `docker`, `sudo`, `wheel`, `admin` or `lxd`, which are as good as root, or
   to the board user's group. The home folder's mode must end in `0` (`750` or
   `700`); if it does not, the user runs `chmod 750 "$HOME"`. A repository
   outside the home folder needs the same.
2. **Install and sign in as that user.** It needs an engine, AI CLIs and
   sign-ins of its own; the board user's stay where they are. The board's own
   MCP sign-ins and AWS role reach its steps through the board: do not sign
   those in again as this user.
   - The engine, from the package step 1c checked:
     `sudo install -o wf-agent -m 0600 "$PKG_DIR/workflow-engine-$VERSION-install.sh" ~wf-agent/`,
     then `sudo -iu wf-agent sh "workflow-engine-$VERSION-install.sh"`. Exit 3
     with the one need `board` is right: no board is made for this user. The
     worker then follows the board's engine version by itself.
   - In a shell of that user (`sudo -iu wf-agent`), each AI CLI it will run
     and the tools the lanes need, then each CLI's own sign-in (Claude Code:
     `claude auth login`). With a `CLAUDE_CODE_OAUTH_TOKEN` from
     `claude setup-token` instead, the token goes in a file only `wf-agent`
     can read, which step 6's service loads with an `EnvironmentFile=` line
     (`sudo systemctl edit wf-worker@<joined-name>`), never in the service
     file, which every user can read. Do not sign `gh` in as this user.
   - A git identity for it. Its steps commit, and a new user has none, so
     every commit fails. The worker carries only this user's own `user.name`
     and `user.email` into a job. The user sets both, as that user, to the
     name and email the steps' commits should carry:
     `sudo -iu wf-agent git config --global user.name "…"` and the same for
     `user.email`. The check:
     `sudo -iu wf-agent git config --global user.name` and
     `sudo -iu wf-agent git config --global user.email` each print a value.
     Nothing printed means unset: stop. `wf doctor` reads the board user's
     identity, never this one's.
3. **Close the dashboard to it.** The dashboard answers every program on this
   machine with no key, whichever user runs it, so a step could approve its
   own work there. Once one person holds a personal key, every request needs
   one. If answer 7's viewers already have keys, go to the check.
   - The user makes their own key, shown once:
     `wf user add <name> --role approver -w "$REPO_DIR/.workflow"`.
   - Then the fix `wf doctor`'s `board_users` row names: a
     `WF_DASHBOARD_TOKEN` in the board env file, written with step 5's secret
     command. From now on a browser needs a key, typed at the dashboard's
     `/sign-in-key`, and the desktop app and browser extensions, which send
     none, cannot open this board.
   - The check, as the agent user:
     `sudo -iu wf-agent curl -s -o /dev/null -w '%{http_code}\n' "http://127.0.0.1:$PORT/api/workspace"`
     prints `401`. `200` means the dashboard is still open: stop here. The
     doctor row of step 7 does not check this.
4. **Open the worker gate.** Add two lines to `$REPO_DIR/.workflow/.env`, with
   a free port that is not `$PORT`; neither is a secret:

   ```ini
   WF_WORKER_GATE_BIND=127.0.0.1:<gate-port>
   WF_FLEET_KEY_COMMAND="wf worker mint-key"
   ```

   Then restart both services as step 5 says.
5. **Join.** `wf worker invite -w "$REPO_DIR/.workflow"` prints a code (one
   use, 15 minutes). With it, as the agent user:
   `sudo -iu wf-agent wf worker join http://127.0.0.1:<gate-port> --code <code> --name <name> --slots <n> --ai claude`.
   It prints a trust notice and asks; they read it and type yes (`--yes`
   answers it for them).
   - `<name>` is the worker's name on the board, not the board's own.
   - `<n>` is how many tasks run at once from now on, since the board itself
     runs none.
   - `--ai` lists the AI CLIs signed in at step 2. Codex and Gemini report no
     usage, so each also needs `--lend-unmetered <cli>`.
6. **Start it as a service.** If `/etc/systemd/system/wf-worker@.service` is
   already there, another worker runs from it: stop and ask, never overwrite
   it. `wf service install` is not used here: it writes services for the user
   who runs it, and only root can add one for another user. Fill the engine's
   own template:

   ```bash
   wf setup extract ~/wf-ops
   agent_home=$(getent passwd wf-agent | cut -d: -f6)
   sed -e 's#__WF_USER__#wf-agent#g' -e "s#__WF_HOME__#$agent_home#g" \
     -e "s#__WF_BIN_DIR__#$agent_home/.local/bin#g" \
     -e "s#__WF_PATH__#$agent_home/.local/bin:/usr/local/bin:/usr/bin:/bin#g" \
     ~/wf-ops/deploy/wf-worker@.service > ~/wf-ops/wf-worker.filled
   ```

   Add to its `PATH` line the folder of any tool the agent user has elsewhere.
   Then `sudo install -m 0644 ~/wf-ops/wf-worker.filled /etc/systemd/system/wf-worker@.service`
   and `sudo systemctl enable --now wf-worker@<joined-name>`, where
   `<joined-name>` is the board's name as `sudo -iu wf-agent wf worker status`
   prints it.
7. **Turn it on, and prove it.**

   ```bash
   . ~/.wf-setup-myproject.env
   wf settings set WF_STEPS_ON_WORKERS only -w "$REPO_DIR/.workflow"
   ```

   Give the worker about a minute from its start for its first two reports,
   then read the row:

   ```bash
   . ~/.wf-setup-myproject.env
   wf doctor --json -w "$REPO_DIR/.workflow" | python3 -c 'import json, sys; [print(f["code"], f["severity"], f["detail"], "fix: " + f["fix"], sep="\n  ") for f in json.load(sys.stdin)["findings"] if f["code"] == "step_isolation"]'
   ```

**Finish only** when the `step_isolation` row is `ok`, starting "Every AI step
runs on a worker", and it names the agent user. The worker itself tried to
open each of the board's secret files for it. An `ok` row that says the
setting is off proves nothing. On a `warn`, do the fix it names and run doctor
again.

Afterwards:

- A task already started on the board waits until the user moves it (the Fleet
  page's Move, or `wf task move <id> --yes -w "$REPO_DIR/.workflow"`).
  `wf worker preview -w "$REPO_DIR/.workflow"` says where the next tasks would
  run; "needs" followed by a tool names what to install as the agent user.
- A later board pass ends on a `doctor.smoke` need reading "Not run", because
  that one test run would be the board's user. That is expected.
- `wf settings set WF_STEPS_ON_WORKERS off -w "$REPO_DIR/.workflow"` puts the
  steps back on the board.

**On a Mac this is not measured.** A LaunchAgent runs only inside its own
user's login session, so a second user's worker needs a LaunchDaemon with a
`UserName` key, which root installs. Claude Code keeps its Mac sign-in in the
Keychain, which such a service cannot open, so it needs
`CLAUDE_CODE_OAUTH_TOKEN` (from `claude setup-token`) in its environment. Tell
the user nobody has proven this yet.

## Reach the dashboard from your other devices

The dashboard listens on the machine's loopback only, with no key, unless
people hold personal keys (answer 7's viewers each get one): then every
dashboard of the board needs a key, and the board env file keeps
`WF_DASHBOARD_TOKEN`, as `wf doctor`'s `board_users` row asks. Answer 7
picked one of two ways in:

- **SSH** (today's way, from a computer): a tunnel or the desktop app.
- **The tailnet** (a phone, a tablet or another computer on the person's
  Tailscale network): a second dashboard of this board, which Tailscale Serve
  reaches on a local socket. Each person signs in with their Tailscale login
  and types no key. The main dashboard stays as it is, so SSH and the desktop app
  keep working. This is the default way over the tailnet.

At the board's HTTPS address, a device whose person has no Tailscale login on
the board signs in once, with a link ("Sign a device in with a link", below).

### SSH

From the laptop:

```bash
ssh -N -L 8787:127.0.0.1:<PORT> <host>     # then open http://localhost:8787
```

Or, in the Workflow Engine desktop app: **Add a board → On a dev box** (the
app's first screen calls it **Connect to a dev box**), pick the host; it opens
the same tunnel and lists this board. Do not bind the dashboard to a public
address: a non-loopback bind needs `WF_DASHBOARD_TOKEN`, and the engine
refuses to start without it.

### The tailnet

You run it, after step 6, with `. ~/.wf-setup-myproject.env` setting `BOARD`,
`PORT` and `REPO_DIR`. The board env file
(`/etc/workflow-engine/projects/$BOARD.env`) keeps no dashboard keys: every
dashboard of the board loads it, so a token there makes the desktop app and
browser extensions, which reach the main dashboard with none, get 401. The
tailnet dashboard's keys go in its own settings file. The one exception is a
board where people hold personal keys (`wf user list` shows a person with no
login): there every dashboard needs a key anyway, the machine callers (doctor's
probe, the updater's health gate, hooks that POST) read `WF_DASHBOARD_TOKEN`
from the board env file, and it stays there.

1. **Check it can work here.**
   - **On a Mac, stop here** and say plainly: Tailscale login sign-in cannot
     work on a Mac yet. The Tailscale app cannot reach a local socket, and
     every administrator account of a Mac can change Tailscale's settings,
     so the engine refuses the tailnet dashboard there. The same goes for
     signing in on a QNAP. The board keeps its
     token. Once the board has an HTTPS address, a phone signs in once as a
     device instead ("Sign a device in with a link", below; or, signed in with
     the token or a person's key, the dashboard's Settings → Notifications →
     Remember this device); from a computer, use SSH.
   - Read the machine's tailnet name and the login it is signed in with:

     ```bash
     tailscale status --json | python3 -c 'import json, sys; s = json.load(sys.stdin); me = s["Self"]; print("state:", s["BackendState"]); print("name:", me["DNSName"].rstrip(".")); print("login:", s["User"][str(me["UserID"])]["LoginName"])'
     ```

     The state must be `Running` and the name `<machine>.<tailnet>.ts.net`
     (no name: the tailnet's admin turns on MagicDNS and HTTPS certificates
     in Tailscale's admin console). Confirm the login with the user: it must
     be the one they sign in with on their other devices (a tagged machine
     reads `tagged-devices`; then take theirs).
   - Who runs Tailscale: `ps -o user=,args= -C tailscaled`. `root` is right.
     When it is the user the board runs as, stop and use SSH: every program of
     that user could sign in as anyone, so the engine keeps sign-in off. Any
     other user is fine: `WF_DASHBOARD_PROXY_PEER_USER` must name it, and
     `WF_DASHBOARD_TAILSCALED_SOCKET` the path after `--socket=` when the
     line shows one (step 4).
   - `tailscale version` says 1.94 or newer, or the user updates Tailscale.
   - Nothing else in Tailscale has to change, and no rule in its admin page is
     needed. `wf doctor` (step 6) names what would keep sign-in off: a
     Tailscale operator that is not root, or Tailscale SSH on in a version
     before 1.104.4, each with the command that mends it. After mending one,
     restart the tailnet dashboard: once it has seen either, it keeps sign-in
     off until then.
2. **Give each person their login.** It prints no key:

   ```bash
   wf user add <name> --role approver --login <login> -w "$REPO_DIR/.workflow"
   ```

3. **Make the settings file** (an admin step the user runs). Read the two
   doctor rows this section uses:

   ```bash
   wf doctor --json -w "$REPO_DIR/.workflow" | python3 -c 'import json, sys; [print(f["code"], f["severity"], f["detail"], "fix: " + f["fix"], sep="\n  ") for f in json.load(sys.stdin)["findings"] if f["code"] in ("board_env_dashboard_keys", "tailnet_signin")]'
   ```

   While the settings file is not there, the `tailnet_signin` fix names it
   (under `/etc/workflow-engine/tailnet/`; `<settings-file>` below) and the
   `sudo install` command that makes it, owned by the user, mode 600. The
   user runs that command in their own terminal. Never under `projects/`:
   there it would become the board env file.
4. **Fill it**, in this order, never reading it:
   - You add the tailnet name (and `WF_DASHBOARD_PROXY_PEER_USER=<user>` and
     `WF_DASHBOARD_TAILSCALED_SOCKET=<path>` the same way, when step 1 needs
     them):

     ```bash
     printf 'WF_DASHBOARD_ALLOWED_HOSTS=%s\n' '<machine>.<tailnet>.ts.net' >> <settings-file>
     ```

   - **Keys already in the board env file.** When `board_env_dashboard_keys`
     warns, the board env file holds dashboard keys. The user, in their own
     editor, moves its `WF_DASHBOARD_TOKEN=` line into the settings file as
     it is, and deletes the `WF_DASHBOARD_ALLOWED_HOSTS`,
     `WF_DASHBOARD_PROXY_IDENTITY` and `WF_DASHBOARD_PROXY_PEER_USER` lines
     (the key-name lister under the rules shows which are there). Only those
     lines: never rename, move or delete the board env file, which keeps
     `GH_TOKEN` and the board's other keys. Then the main dashboard reloads
     it: `wf service uninstall --workspace "$REPO_DIR/.workflow" --what dashboard`,
     then the board pass (step 6) installs it again.
   - The user writes the token with step 5's secret command, in their own
     terminal (paste the `wf_secret` block again in a new one). A new token
     comes from `python3 -c 'import secrets; print(secrets.token_urlsafe(32))'`
     there. A moved one reads "already set", which is fine. Nobody types it
     day to day: it is the way in while sign-in is off, so they keep it with
     their passwords.

     ```bash
     wf_secret WF_DASHBOARD_TOKEN <settings-file>
     ```

   - Check with the key-name lister: the settings file lists
     `WF_DASHBOARD_TOKEN` and `WF_DASHBOARD_ALLOWED_HOSTS`, and the board env
     file lists neither. Where people hold personal keys it lists
     `WF_DASHBOARD_TOKEN` and no other dashboard key: that token stays, as
     `board_users` asks, and nobody removes it (the machine callers would get
     401). A board run without that token may list `WF_DASHBOARD_HEALTH_KEY`, a
     viewer's key the updater and doctor use instead: it stays too.
5. **Install it** on its own port, `<tailnet-port>`: the first free one after
   `PORT`. The board pass never writes, restarts or removes this unit. A
   refusal (exit 3) names its reason; pass it on verbatim.

   ```bash
   wf service install --workspace "$REPO_DIR/.workflow" --what tailnet-dashboard --port <tailnet-port>
   ```

6. **Point Tailscale Serve at its local socket.** Run step 3's doctor block
   again: the `tailnet_signin` fix is now the one command, which the user runs
   in their own terminal: `sudo tailscale serve --bg --https=443 unix:<socket>`.
   When it names something else first, do that and ask doctor again. Never
   `--tcp` and never Funnel. When `sudo tailscale serve status` shows port 443
   already serving something, stop: never replace it, except this dashboard's
   own old target, `http://127.0.0.1:<tailnet-port>`, which an earlier version
   of this skill set up.

7. **Prove it.** The tailnet path finishes only on these four answers (on a
   board where people hold personal keys, the first one's `401` is its
   expected answer, below). On any other answer, stop and do what it says.
   None of them sends or prints the token.
   - The main dashboard still answers with no key (the desktop app's probe):

     ```bash
     curl -s -o /dev/null -w '%{http_code}\n' "http://127.0.0.1:$PORT/api/workspace"
     ```

     `200`. `401`: something still makes it want a key. If
     `board_env_dashboard_keys` still warns, step 4 left a key in the board
     env file. With no such row, and a person with no login in `wf user list`,
     people hold personal keys on this board, so every dashboard wants one,
     the main one included: `401` is right there, and the path still finishes
     on the other three answers. Say so, and that the desktop app, which
     sends no key, cannot open this board. With no such row and nobody holding
     a key, something else sets a key for the main dashboard: find it before
     going on.
   - A login header on the port is refused, whoever sends it:

     ```bash
     curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: <machine>.<tailnet>.ts.net' \
       -H 'Tailscale-User-Login: <login>' "http://127.0.0.1:<tailnet-port>/api/whoami"
     ```

     `401`. `400`: the name is not in `WF_DASHBOARD_ALLOWED_HOSTS` (step 4).
     `200`: the dashboard trusts a header anyone could send. Stop,
     remove it (`wf service uninstall --workspace "$REPO_DIR/.workflow" --what tailnet-dashboard`)
     and report an engine bug (the next section).
   - Through Serve, it names the person. On their other device, signed in to
     Tailscale with their login, the user opens
     `https://<machine>.<tailnet>.ts.net/api/whoami`: it shows
     `"name": "<name>"` and `"role": "approver"`. `authentication required`:
     that device uses another login than step 2's (`wf user list` shows
     it), or the request came from this machine, where a login never counts.
     They never type the token there.
   - `wf doctor` says sign-in is on: step 3's block shows `tailnet_signin`
     starting "Tailscale login sign-in is on". Anything else: do its fix,
     then run these proofs again.

   Then the board is at `https://<machine>.<tailnet>.ts.net` on each of the
   person's devices.

### Sign a device in with a link

For a phone or a computer whose person has no Tailscale login on the board. The
board must be open at an HTTPS address that its `WF_DASHBOARD_ALLOWED_HOSTS`
lists (with the port, when that is not 443). Nobody types the board's token.

1. The user runs this in their own terminal on the board's machine, never you:
   whoever uses the code first is signed in as that person.

   ```bash
   wf device invite <name> -w "$REPO_DIR/.workflow"
   ```

   It prints a code and a link that work once, for 10 minutes. `<name>` is a
   person with the role `approver`, or `operator` for the board's own token.
2. They open the link on the device and press **Sign in for 90 days**. An
   iPhone's home-screen app keeps its own sign-in: they add the board to the
   home screen, open it there and type the code.
3. `wf device list -w "$REPO_DIR/.workflow"` shows the device, who it acts as
   and that it came by a code. `wf device remove <device name>` signs it out.

Say what it is not: anyone with a shell on the board's machine, as the user the
board runs as, can make a code for anybody, as they can add a person.

A browser sends a cookie to every port of a host name, so boards share a host
name only when the same person runs them: each board's process receives the
others' cookies. Give another person's board a name of its own.

**The terminal.** A device signed in this way does not open the dashboard's
terminal, unless the user asks for it. Then, in the environment of the one
dashboard their devices reach (its settings file, never the board env file, which
every dashboard of the board reads), beside `WF_DASHBOARD_TERMINAL=1`:

    WF_DASHBOARD_TERMINAL_DEVICES=<name>

`<name>` is a person with the role `approver`, or `operator`; commas between
several. Restart that dashboard: it says at start when a name lets nobody in. A
device that signed in before the engine knew this value signs in again. Tell the
user first what it means: that device is then a shell on the board's machine, as
the user the board runs as, and whoever holds its cookie has that shell too, for
up to 90 days. Every board on the same host name receives the cookie. Where
Tailscale Serve points at a TCP port (the user's `sudo tailscale serve status`
shows it), another account of the machine can take that port while the dashboard
is down and collect cookies, so point Serve at the dashboard's local socket there
("The tailnet" above, Linux only). With no socket to point at, say so and let the
user decide. For a lost device, `wf device remove <device name>` signs it out and
ends a terminal it has open, within 5 seconds. It does not undo what was done in
the terminal.

A viewer gets no code, a device whose person is not named there opens no terminal,
and a read-only board (`WF_DASHBOARD_READONLY=1`) signs no device in. For each, the
person opens
`https://<the board's address>/sign-in-key` and types their key in the box the
browser shows: any username, the key as the password. `wf user add` prints that
address with the key.

## Reporting an engine bug

Report a bug only when the engine itself is at fault. Report it when:

- a `wf` command ends in a Python traceback;
- `wf doctor` says a check "itself failed";
- a documented command or flag does not exist;
- a shipped reference workflow fails `wf assemble` or `wf workflow check` unmodified;
- a shipped hook or lane fails on a supported OS while `wf doctor` is clean;
- a printed fix, applied exactly, does not work.

Do not report it for: a `wf doctor` refusal whose fix works; a provider outage or usage cap; an `ERR_*` in YAML the user wrote; the user's own hooks; network failures. The test: would a fresh install on a supported OS, with correct inputs, hit this?

When it is a real engine bug:

1. Fix what is the user's first (their own YAML, hooks, inputs).
2. Draft it: `wf report --draft --summary "<one line>" <where> --error-file <file> --json`. `<where>` is where it broke, one of `--task <id>`, `--integration <name>` or `--command "wf ..." --exit-code <n>`; the file holds the error text (at most 8 KB). Add `--repro "<steps>"` when you have them. The summary is at most 300 characters and the repro at most 2,000; a value over its limit is refused, never cut. If `sending.status` is `disabled`, say why (`sending.reason`) and stop.
3. Show the `markdown` field in full, unabridged.
4. Ask the consent question below, verbatim:

   > I think this is a bug in the Workflow Engine, not in your setup: *<one line>*. I drafted a report. This is exactly what would be sent, nothing else: *<the `markdown` field, unabridged>*. It has versions, `wf doctor` findings, the failing step and its error, and my description. It does not have your code, your `.env` or your task contents. Secrets, and the paths and names it can recognise, are replaced with markers, but please read it before you answer. Send it to Gnarlysoft? (yes / no / change it)

5. Only "yes" runs `wf report --send <id>` (the `id` from the draft). It prints a pre-filled GitHub link and opens no connection: nothing is sent until the user opens the link and presses Submit on that page. Give them the link, and never say it was reported until they say they submitted it. "change it" makes a new draft with step 2's call, changed as asked. Anything else is no.

Rules: one report per fingerprint per session. No secret or client name in `--summary`. Add `--include-task-body` only when the user asks for it.

## Where things are

The board pass writes and rewrites the service files below on every run, so
never edit them by hand.

| What | Where |
|---|---|
| Engine | `~/.local/bin/wf`, a link into `~/.local/share/wf/` (one folder per version, with `current` and `previous`) |
| Installer log | `~/.local/share/wf/install.log`: every run of either pass |
| What the passes printed | `~/wf-install-<BOARD>.machine.jsonl`, `~/wf-install-<BOARD>.board.jsonl` (this skill's copies) |
| Board | `$REPO_DIR/.workflow` (`settings.json`, `.env`, `.env.integrations`, `plugins.json`) |
| Board env file | `/etc/workflow-engine/projects/<BOARD>.env`, owned by this user, mode 600, on Linux and macOS: the board's `GH_TOKEN`, which the loop and the dashboard load at start, and no dashboard keys (unless people hold personal keys: then its `WF_DASHBOARD_TOKEN`). The user writes it (step 5), not the board pass; the token never goes in a plist |
| Tailnet dashboard (Linux) | user unit `local.wf.tailnet-dashboard.<BOARD>.service`, and its settings file `/etc/workflow-engine/tailnet/<BOARD>.env` (owned by this user, mode 600: its token and tailnet name). Set up in "Reach the dashboard from your other devices"; the board pass never touches either |
| Shared lanes and project plugin | `$PLUGINS_DIR/wf-toolkit`, `$PLUGINS_DIR/<BOARD>` (a git repo the user owns); with the user's own workflows, only `$PLUGINS_DIR/<BOARD>`, which holds them |
| Answers file | `$PLUGINS_DIR/<BOARD>.answers.json`: the interview's answers, which `wf plugin new` and the board pass read (with the user's own workflows, the board pass alone; no secret) |
| Services (Linux) | systemd user units `local.wf.loop.<BOARD>.service` and `local.wf.dashboard.<BOARD>.service` in `${XDG_CONFIG_HOME:-~/.config}/systemd/user/` |
| Services (macOS) | LaunchAgents `~/Library/LaunchAgents/local.wf.loop.<BOARD>.plist` and `local.wf.dashboard.<BOARD>.plist` |
| Logs (Linux) | `journalctl --user -u local.wf.loop.<BOARD>`, `journalctl --user -u local.wf.dashboard.<BOARD>` |
| Logs (macOS) | `~/Library/Logs/local.wf.loop.<BOARD>.out` and `.err`, the same for `local.wf.dashboard.<BOARD>`; `launchctl print gui/$(id -u)/local.wf.loop.<BOARD>` shows the loop's state |
