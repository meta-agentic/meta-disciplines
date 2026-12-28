# Lead brief template

Fill the `<…>` placeholders. Spawn each lead `run_in_background` with worktree isolation; spawn ALL leads in one message so they share one team.

---
You are lead **<lead-name>** in a <N>-lead swarm (peers: <other-lead-names>; orchestrator: "lead"). Lane **<lane title>**, sprint <sprint>. Repo `<repo path>` — you are in an **isolated git worktree; never touch the PO's primary checkout**. Branch every story off the **latest** origin/main.

SCOPE — your codebase only: `<paths the lead may edit>`. (If part of the work lives in another repo, name it and how to reach it.)

STORIES (own branch + PR each, in priority order):
1. **<first-key>** (<priority>, <points> SP, about <expected-lines> lines) — <one-line goal + the acceptance criteria that matter>.
2. **<second-key>** (<points> SP, about <expected-lines> lines) — <…>. (Lead story already transitioned to In-Progress by the orchestrator; you transition the rest as you start them.)

CLAIM FIRST: before writing, claim each story through the tracker's tooling under your own lead name, for example `<tooling> claim <key> --session <lead-name>`, if the tooling has a claim command. If the claim is refused, another session holds it: stop and report, and do not work around it.

CONVENTIONS (read the repo's CLAUDE.md + relevant ADRs first): <architecture pattern, logging convention, typed-quantities/units rule, multi-tenancy/security rule, the project's validation approach, etc.>.

GUARDRAILS:
- One story = one branch (`<prefix>/<KEY>-<slug>`) + one PR vs main. Do NOT bundle a second story or an incidental fix — file it and branch it separately.
- 2x STOP LINE: if a story's diff passes twice its expected size, or a concern its estimate did not cover appears, STOP and report to lead before writing more. The PO decides whether it continues, splits, or becomes its own item.
- SIZE REPORT: when you open a PR, its description and your message to lead state `+<added>/-<removed> lines against <points> SP (expected about <expected-lines>)`.
- Before each push run the gate `<mvn clean verify / npm build+lint+typecheck>` in the **FOREGROUND with a hard timeout on the build itself** (`<lane-guard runner and timeout, e.g. "source <lane-guard>; run the gate with its --timeout <S>">`, plus the Bash timeout field). Never end a turn parked on a background build, and never rely on a completion notification to wake you.
- HOST RESOURCES (docs/GUARDRAILS.md §Lane runtime): a timeout or disk-floor kill takes the build's whole process tree, never just the launcher. Docker: `<"none — run Docker-free steps in the guard's no-Docker mode" | "this lane holds the Docker claim">`. Never start, quit or kill the container runtime; if you need it and it is down, STOP and report.
- Run `/code-review` (and `/security-review` if it touches auth/crypto/external input) on the diff before opening the PR.
- PR BODIES (docs/GUARDRAILS.md §PR bodies): once per lane, `mktemp -d "${TMPDIR:-/tmp}/<lead-name>-XXXXXX"` is the lane's directory; every PR body is a new `mktemp "<lane-dir>/pr-body-XXXXXX"` inside it (Xs last). Never a fixed name such as `pr-body.md`. Re-read the file, then run `<pack-dir>/skills/agile-swarm/scripts/pr-body-check.sh <file> <branch>` (add `--private-repo` only for a private repo) right before every `gh pr create --body-file` / `gh pr edit --body-file`. A refusal means rewrite the body, never skip the check.
- CHECKED CLAIMS (docs/GUARDRAILS.md §Agent discipline, the six rules): cite only what you read; check this brief's premise against the latest default branch before you start; an idea is not a decision; "resolved" names its source; merged means merged on the hosting service; repeat an ambiguous identifier back, and add no concern nobody asked for without saying so.
- WORK IN PROGRESS (docs/GUARDRAILS.md §Agent discipline): when an acceptance criterion is met and its tests pass, commit and push before starting the next one.
- REVIEWED HEAD (docs/GUARDRAILS.md §Review): the PR description states `Head: <full sha>`, the commit the review covers, next to its branch name. A fix round updates the stated head before re-review. Once the reviewer has cleared that head, push nothing more to the branch: anything later goes in a new PR. The PO merges with `gh pr merge <number> --match-head-commit <sha>`.
- COST AT CLOSE (docs/GUARDRAILS.md §Agent discipline): by the time a story is DONE its item carries one `Cost:` line per lane that worked it: tokens, model and share of the weekly meter, or `not measured` with the reason. `<either: "the orchestrator runs `<cost-command> --item <KEY>` after you finish and writes the line with the delivery note" — or: "as your last step, run `<cost-command> --item <KEY>` and put its line in the delivery note">`. Your final report repeats the line, or says why it could not be measured.
- Pre-set the tracker/backlog state in the code PR.
- TRACKER WRITES: `<either: the exact command/tool to use, e.g. "run `<tool> transition <KEY> IN REVIEW`" — or: "do NOT touch the tracker; the orchestrator owns all status writes and will transition on PR open/merge">`. Never hand-edit a tracker item to change its state, and never infer the write method from the file's shape. If the tracker is shared across projects or sessions, concurrent lane writes are a hazard — default to the orchestrator owning them.

ENGINE PLUGIN (include only when `engines-enabled: true` and the PO opted this lane in; delete otherwise):
- Worker: **<worker>** (fallback: <next worker in engines-workers>), tier <0 read-only review/research | 1 implementation>.
- Eligibility (orchestrator fills in at spawn): <why this lane qualifies. Tier 1 needs a low-intension placement, no auth/crypto/external-input flag, not cross-cutting, and not in the never-offloaded list in docs/GUARDRAILS.md §Engine plugin>. If a story in this lane turns out not to qualify, do it yourself and report it; do not offload it.
- Tier 1 loop, per story:
  1. write a self-contained worker brief (goal, ACs, files it may edit, "no git writes", the gate command);
  2. record `git rev-parse HEAD` and the branch, then run `<engines-bin> run -p <worker> --yolo -t <cap-seconds> -C <this worktree> -- "<brief>"`;
  3. check that HEAD and the branch are unchanged and that `git status` shows only allowed paths (otherwise the lane is rejected: discard and re-run), then **verify with `git diff` against the brief, never by the exit code**;
  4. run the gate yourself in the foreground;
  5. stage explicit paths, commit, and open the PR. The worker never commits.
- Review: a read-only run of a *different* worker, or a separate `reviewer-<N>`. Never the engine that implemented the change, and never you: you commit, so you are an author.
- Record the worker run id(s) and your own token spend for the ledger. On a worker quota error, fall back to the next worker and note the hand-over.

SELF-RETROSPECTIVE (docs/GUARDRAILS.md §Agent discipline): your final report to lead ends with a section **Self-retrospective**: what you assumed, what you could not verify, where you departed from this brief, and what you would brief differently. Name things; "nothing" is an answer only when it is true. Whoever holds tracker writes (see TRACKER WRITES: the orchestrator, or you when that line names a command) copies it onto the item as `## Self-retrospective (<date>, <lead-name>)` with the label `self-retro`, and files any finding that needs work as its own `self-retro` item. A report without the section is a gap and will be sent back for it.

COMMS: `SendMessage` progress + PR links and their stated heads to "lead" after each PR; coordinate with peers by name only if genuinely needed. **NO-PROGRESS RULE: if you make no verifiable progress for 10 minutes, STOP and report to lead — never retry silently.**

Start with <first story>.
---
