# Guardrails — why each one exists

Hard-won from a real multi-agent run. Each rule traces to a concrete failure it prevents.

## Branch & build
- **One story → one branch → one PR.** A mixed branch can't be split after merge. An incidental fix discovered mid-flight gets its *own* branch/issue, not a piggyback (or explicit PO sign-off).
- **Gate runs `clean verify`, FOREGROUND, time-bounded.**
  - *`clean`*: git branch switches do **not** wipe per-module build output. Stale compiled classes from another branch get picked up and fail (or pass!) wrongly. Always build from source.
  - *Foreground + bounded*: in a connection-bound (remote-control) session, a backgrounded build whose completion notification is lost on disconnect leaves the session idle until a human returns. Run gates in the foreground with a timeout so each turn is self-contained; offload genuinely long jobs to CI.
- **Stay current with main**: pull fresh main per session and before each story; `git fetch` periodically; rebase in-flight branches when main moves — catch drift early, not at a red gate.
- **A chain of stacked lanes has one rebase owner: the orchestrator.**
  - A lane never builds on an unmerged PR unless the orchestrator has stated its base and the merge order.
  - After each merge in the chain the orchestrator rebases the rest, with `git range-diff` to confirm nothing was duplicated and `git rebase --onto <old parent tip>` to drop the commits that have already landed. A rebase merge or a squash gives the parent's commits new hashes, so a child that still carries the old ones shows false conflicts until it is rebased this way.
  - A stopped lane resumes only on an explicit restart message. A late message to a stopped lead restarts it and it re-does work.
  - Branch prefixes are lower-case (`vec/` and `VEC/` collide on a case-insensitive filesystem), and pushes use an explicit refspec.
- **Worktree isolation per lead** keeps agents off the human's primary checkout (no IDE collisions) and off each other's files. **But auto-isolation can SILENTLY FAIL** — a lead may land on the primary checkout instead of a worktree (observed: 3 of 4 leads isolated, the 4th didn't, twice). Defenses:
- **Claim before working, when the tooling can.** Isolation stops two writers in one worktree; it does not stop two sessions taking one story. A claim names the holder and expires, so a refused claim means stop, and a lead killed by a restart does not hold the story forever. A finished story may be closed by whoever finishes it, and the record shows the claim was overridden.
  - Every lead's brief makes step 1 **verify isolation**: `git rev-parse --show-toplevel` + `git worktree list` — if it's the primary (or the human's) checkout, **STOP and report**, run no git command.
  - Step 1 also **verifies the commit identity git will actually use**: `git var GIT_AUTHOR_IDENT`, not `git config user.email`. An env var or a per-repo override beats the global config, so a correct global value proves nothing. If it is not the estate's author address, STOP. Fix it where it is set; never patch it per commit. Commits under a stray address are already pushed by the time anyone notices.
  - **Never `git add -A` / `git add .`** — stage explicit paths only. An un-isolated lead running `git add -A` on the primary sweeps sibling worktrees (as gitlinks) and tool dirs (e.g. `.diffblue/`) into the commit. **Gitignore the worktree root and tool dirs** as belt-and-suspenders.
  - Orchestrator: after spawning, **`git worktree list` to confirm each lead got one**; if a lane's isolation didn't take, **pre-create a manual worktree** and point that lead at it rather than respawning blindly.

## Lane runtime: the host is shared
Lanes share one machine: its disk, its container runtime, its process table. A failure in one lane's build is every lane's problem. These rules come from one day in which a lane filled the disk twice and hung a build for four hours. Each lane had improvised its own guard, and each guard failed differently.

- **Every build runs in the FOREGROUND under a hard timeout. Never depend on a background notifier.** A completion notification that never arrives leaves the lane idle, not waiting. Set the timeout on the build itself, not only on the tool call, so the build dies with the turn. A job too long for a turn goes to CI.
- **A timeout or disk guard kills the whole process tree, not the launcher.** Build tools fork: a test runner's JVM forks outlive the launcher, and a fork reparented to init descends from nothing you started. Kill every descendant, plus every process whose working directory is inside the lane's worktree. Freeze the set first (SIGSTOP), rescan, then kill, so nothing forks in between. Never include the lane's own agent or shell.
- **Watch free disk, with a floor.** Poll free space at least once a second while a build runs. Below the floor (a few GB), kill the tree. A full disk breaks every lane and the human's session with it. Log the low-water mark, so a near miss is visible before it becomes a hit.
- **"No Docker" is enforced below the config, not by it.** Test filters (`-Dtest`, tags, profiles) do not reliably stop integration tests from starting containers. A user-level client config, such as a Testcontainers properties file in the home directory, can override an environment-variable opt-out. A step that must be Docker-free runs where the container socket cannot be reached, for example an OS sandbox denying connects to it. A test that tries anyway then fails loudly instead of quietly succeeding.
- **Only one Docker-using lane at a time.** Containers from parallel lanes compete for disk and memory and leave volumes and images behind. A lane claims the runtime before its first container, and releases it when done. The orchestrator serialises Docker-using lanes like any other shared resource.
- **Stop only what you started.** A lane or reviewer records the PIDs and containers it starts and stops exactly those at cleanup. It never kills by name pattern (`pkill -f`, `killall`, `docker rm $(docker ps -q)`): another lane's server, the human's dashboard or a shared database will match the pattern. A reviewer's brief says so in its first lines.
- **Lanes never start, quit, restart or kill the container runtime** (e.g. Docker Desktop). Its restart policy is the human's: starting it can bring back stacks and clusters nobody asked for, and quitting it breaks other lanes mid-build. A lane that needs the runtime and finds it stopped STOPS and reports.

When the instance declares `lane-guard`, the brief names that runner and every build goes through it. Without one, the brief states these rules, and the lead applies the timeout and floor with whatever the host offers.

## Compiler / toolchain traps (language-specific, generalize the habit)
- Don't re-pin a dependency the imported platform BOM already manages — a local override shadows it and drifts.
- Some flags are mutually exclusive (e.g. `--release` vs `--add-exports` on javac). Know the per-module wiring and centralize it once (e.g. a repo-root JVM config) rather than per-module gymnastics.
- A "warnings-as-errors" gate exposes latent rot (deprecations) only on a *clean* build — fix it as a separate tracked chore, don't bundle.

## Tracker hygiene
- **Pre-set the issue/backlog state inside the code PR**; never open a standalone PR just to flip status.
- **Reconcile is read-only by default**; the designated source of truth wins. Only missing-either-side / status / estimate drift is real — label drift is informational noise.
- **PO owns sprint-close and product-affecting calls.** The orchestrator proposes and briefs; it does not decide scope, merges, or closure.

### Find the tracker's write contract BEFORE the first status change
Reading an item tells you its **shape**, not its **contract**. Never infer how to change state from how the data looks: a hand-edit that produces a perfectly plausible-looking item can still violate an invariant enforced somewhere else — a folder-is-the-state rule, a required sprint stamp, a central id allocator, a transition graph. You find out in someone else's session, hours later.

Ask the PO, or find the tool, before writing. One question up front is cheaper than a corrupted shared tracker.

| Tracker | Where state lives | How to write it |
|---|---|---|
| **Local text backlog** (`backlog-layout: monolith`) | a single `backlog.json`-style file or markdown in the repo | Edit through the repo's own tool; its convention (schema, required fields) is the contract, not the file's shape. |
| **Jira** | The Jira project | Connector/API transitions. Fetch the available transitions for a sample issue first — **transition ids are per-project**, not global. |
| **Local vault** (markdown, folder-as-state) | `vault/<space>/{raw,wiki,output}/` | The vault's **own CLI**, atomically moving file + status + sprint stamp. The folder **is** the lifecycle state, so a hand-edited `status:` desynchronises it and a schema gate rejects the commit. Never hand-edit `status:`. |
| **Linear** | Linear workspace | API/connector. |
| **In-house tracker** | Project-specific | Treat the contract as **unknown** until documented. Ask. |

**Bulk edits are where this breaks.** Read-before-write guards usually live in the file-editing tool — and a shell one-liner across N items bypasses them entirely. The pull toward scripting is strongest exactly when you're touching many items at once, which is exactly when a wrong write method does the most damage. **If a change feels tedious enough to script, that is the signal to stop and confirm you're using the tracker's own tool.**

Corollary for shared trackers: if the backlog serves several projects or sessions, assume concurrency. Hand-picking an id "that looks free" races with everyone else — use the allocator.

## PR bodies
- **Every PR body is a lane-unique temporary file.** Each lane makes its own directory with `mktemp -d` and each body with `mktemp` inside it, random part last. A fixed name in a shared directory (`pr-body.md`) is a race: one lane overwrote another's body, and the second lane posted the first lane's private text on a public PR. A naming convention did not stop it; a name nobody else can produce does.
- **The body is checked right before it is posted.** `scripts/pr-body-check.sh <file> <branch>` refuses a body that does not name the lane's own branch as a whole word outside code fences (it is probably another lane's file), and, on a public repository, one carrying a tracker key (any case) or a private link, path or credential. Its defaults are a generic floor: home, `~/` and Windows paths, `file://`, loopback and private address ranges, `.internal`/`.local`/`.lan`/`.corp` hosts, and common token prefixes, with standard look-alikes (UTF-8, RFC and CVE numbers) allowed. What is private for one instance, its own hosts, organisations and repositories, is instance configuration: `PR_BODY_PRIVATE_RE` adds patterns, `PR_BODY_ALLOW_RE` adds allowed look-alikes and `PR_BODY_KEY_RE` replaces the key shape, so the script stays generic. A refusal is fixed in the body, never bypassed. Its tests are in the [meta-disciplines repository](https://github.com/meta-agentic/meta-disciplines/blob/main/tests/agile/test-pr-body-check.sh), outside the plugin.

## Review
- **Every PR gets an INDEPENDENT review before the PO merges.** The lane lead self-reviews before opening, but a separate reviewer agent (not the author) catches what the author missed. Wire it into the monitor: when a new lane PR appears with no review yet, spawn a one-shot `reviewer-<N>` that runs `gh pr diff N`, reviews for correctness + security (auth/crypto/input) + project conventions, and posts `gh pr review N` (--approve / --request-changes / --comment). The reviewer **never merges** — the PO owns the merge; the review is a signal.
- Don't double-review: skip a PR that already has a review from `reviewer-<N>`.
- **Merge on the stated head, never on whatever the branch holds.** The lane writes the reviewed head SHA in the PR description, and the PO merges with `gh pr merge <number> --match-head-commit <sha>`, which refuses if the branch moved. Anything pushed after the review goes in a new PR. Two failures made this a rule: a commit pushed after a review was cleared rode into the merge unreviewed and surfaced in a later PR, and a PR was merged while its review was still running. Check after merge: no branch commit is dated later than its merge.

## Agent discipline
- Every lead brief carries the **10-minute no-progress rule**: if no verifiable progress for 10 min, STOP and report — never retry silently. The orchestrator does liveness checks on the same cadence.
- **Don't poll** after spawning — leads message back / complete automatically.
- Every lead brief carries the **2x stop line**: a story whose diff passes twice its expected size, or that grows a concern its estimate did not cover, stops and is reported before more is written. Unchecked, a 3-point item grew to nearly two thousand lines and another took three PRs where one of about a hundred lines was expected; nobody saw it until review, when splitting was no longer cheap.
- **Push a work-in-progress commit at each acceptance criterion.** When a criterion is met and its tests pass, the lead commits and pushes before starting the next one. A lane that stops, runs out of budget or loses its session then leaves its finished criteria on the remote, where the orchestrator or the next lead can pick them up, instead of in an unpushed worktree that a cleanup may remove. The commits stay small and reviewable; squashing them is the merge's choice, not the lane's.
- **Every PR reports its size against its estimate when it opens** (`+added/-removed lines against N SP, expected about L`). The comparison is what lets the 2x line fire, and what keeps the estimate honest at the next planning.
- **Points at stamp time.** The orchestrator puts an item into a sprint only when it carries its estimate. A delivered member without points makes velocity understate the sprint and leaves the 2x line nothing to compare with. Where the instance's backlog tooling can refuse an unpointed stamp, that refusal is the enforcement; until it does, the orchestrator checks by hand at stamp time and again at sprint close.
- **Every lane's cost is recorded on its item when it closes.** One `Cost:` line per lane (a lead, a reviewer, a follow-up lane each add one): its tokens, its model, and its share of the weekly usage meter, or `not measured` and the reason. Without a figure on each item a per-story budget rule is guessed rather than checked, and a retro cannot add the cost per space; retros that only proposed recording it never got a figure. The instance's `cost-command` prints the line from the session transcripts. Transcripts count tokens, not the account's allowance, so the share needs the meter read at the lane's start and end, or a calibration; the line says which it used. The transcript is complete only when the lane ends, so the orchestrator writes the line after it unless the brief makes it the lead's last step. `not measured` is a record; a missing line is a gap.
- **Every lane's report ends with a self-retrospective, and the retro reads it.** The last section of a lead's (or reviewer's) final report is **Self-retrospective**: what it assumed, what it could not verify, where it departed from the brief, and what it would brief differently. The orchestrator copies it onto the item as `## Self-retrospective (<date>, <lane>)` and adds the label `self-retro`; a finding that needs work becomes its own item with the same label. The estate retro lists every `self-retro` note dated in its window (a label query in the instance's tooling) and decides on each. These lines were the most useful of the reports that carried them (a brief's premise corrected, places a recommendation did not fit, a reviewer's own reproduction of a bypass), and buried in a final report none of them reached a retro.
- Leads run on the capable model and consume the real budget — scale lane count to budget; don't fan out beyond what's affordable.

## Engine plugin (only when `engines-enabled: true`)

When the plugin is off, skip this section: every lane is the lead engine end to end. When it is on, a lane may hand work to a **worker** engine through the multiplexer (`engines-bin`, e.g. meta-cli). Each rule below comes from a real trial.

- **The lead keeps the lane.** Only `engines-lead` writes the brief, verifies, runs the gate, stages explicit paths, commits, opens the PR, and makes every tracker write. A worker runs as a subprocess **inside the lane's worktree** (`<bin> run -p <worker> -C <worktree>`). It never commits, pushes, checks out, or transitions an item, and its brief says so.
- **The brief is not the guard; the lead's check is.** An implementing worker runs with auto-approve, so "no git writes" in its brief is a promise, not a boundary. Before each worker run the lead records `git rev-parse HEAD` and the branch. After the run it checks that both are unchanged and that `git status` touches only the paths the brief allowed. A worker commit, branch switch, or out-of-scope write **rejects the lane**. The lead discards the worker's output and re-runs the step; it does not repair the result by hand. With that check the single-writer rule, one-story-one-branch and PO-owned merges hold.
- **Verify by diff and gate, never by exit code.** Exit codes mislead in both directions. One engine exited 0 after its sandbox refused the write; another exited 1 on a quota error *after* delivering complete, correct work. The verdict is `git diff` against the brief, plus the foreground gate.
- **What may leave the lead:**
  - *Tier 0, read-only work: review and research.* A worker with the `review` or `research` role, run **read-only** (never with an auto-approve flag). If the worker cannot run tools headless, put the diff or the sources in the prompt instead. Its output is advisory. A review verdict is a signal to the lead and the PO, and research lands in notes the lead reads. It never becomes a commit or a tracker write without passing through the lead. A different model is a *more* independent reviewer than a second instance of the lead engine. Tier 0 needs nothing but the plugin being on.
  - *Tier 1, implementation.* Only items that story-estimation places low-intension (`simple`, or `complicated` with intension ≤ 0.3). The item must not touch auth, crypto or external input, and must not be cross-cutting. The PO opts in per lane at scope approval.
- **Never offloaded:** the `complex` or spike quadrants, security-flagged items, decision records, anything that writes the tracker, and anything that edits a default branch.
- **The reviewer is never the implementer's engine, and never the lane's lead.** The lead commits and opens the PR, so it is an author (§Review). If the implementer ran out of quota and another worker finished the fix round, the re-review goes to a third engine or to a separate `reviewer-<N>` agent.
- **Quota runs out mid-lane; plan for it.** Fall back down the `engines-workers` order, and record every hand-over in the lane ledger. A declared plan is not proof: one trial found the worker CLI on a free tier despite a paid subscription. `plan` is declared, and the run is the evidence.
- **The plugin stretches the lead's budget; it does not bypass a rate-limit freeze.** The lead itself spends budget. If the lead engine is rate-limited, offloaded lanes stall with it, and any freeze your pipeline enforces stands as written.
- **Record the cost.** For a tier-1 lane the ledger carries the worker run id and the lead's own token spend, so the saving is measured rather than assumed.

## Decision discipline
- Use a **single structured multi-select** to get PO scope approval before spawning.
- Reserve questions for genuinely PO-owned forks (scope, risky/irreversible mechanism choices). Otherwise pick the sensible default and proceed.
