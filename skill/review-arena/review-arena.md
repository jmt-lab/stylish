---
type: Skill
name: review-arena
description: Run a team code review where several coding agents (craft, kiro-cli, codex, claude) launched through the hc CLI each review the same code with the argosy MCP review tools, then cross-verify each other's findings until a consensus list of unique, verified defects remains. Use when asked to review a diff, commit, area of code, or GitHub PR with a team of agents, or to get a consensus or second-opinion review.
---

# Review arena

You are the organizer and a reviewer. Launch one each of kiro-cli, codex and claude in hc
terminals, give everyone the same pinned snapshot, collect their findings, add your own, run a
verification round where every finding is checked by agents other than its reporter, and report
the consensus list of unique findings.

The output is findings, not code. Nobody edits the code under review.

## Rules (write these into the brief)

1. **Verified defects only.** A finding needs a concrete failure scenario: the input or sequence
   of events, what goes wrong, and why it matters. "Could be cleaner" is not a finding unless an
   argosy styleguide rule says so, and then the rule URI must be cited.
2. **Priority**: P0 (data loss, security, crash on a normal path), P1 (wrong behavior on a
   realistic path), P2 (edge-case bug, missing error handling, real maintainability hazard),
   P3 (minor or rule-only). The title starts with the priority: `[P1] Release the lock on error`.
3. **One finding per root cause.** If two symptoms share a cause, report one finding that lists
   both. Do not split a finding to inflate your count.
4. **In scope only.** The path and lines must fall inside the snapshot's changed hunks
   (argosy `report_finding` enforces this). Pre-existing problems outside the diff go in a
   separate "outside scope" note, not in the findings.
5. **Evidence beats opinion.** When you confirm or refute, give evidence: the code path you
   traced (`file:line`), a test you ran in your scratch worktree, or a doc or rule. A vote with no
   evidence counts as UNSURE.
6. **Read-only.** Do not edit the shared checkout. Experiments and repro tests go in your own
   scratch worktree and are never part of a finding's fix unless asked.
7. **The findings file is the source of truth**, not hc messages. Messages can arrive late and out
   of order, so the organizer always rereads the file.

## Setup

1. **Pin the target.** Resolve what the user gave to an exact commit range:
   - Local changes: commit them to a scratch branch or use `base=HEAD` (untracked files are
     excluded by argosy, so `git add -N` new files first).
   - Commit or range: `git rev-parse` both ends.
   - GitHub PR: `gh pr view <n> --repo <o/r> --json baseRefOid,headRefOid,url,title,body`, then
     `git fetch origin pull/<n>/head` and use `<baseRefOid>...<headRefOid>`. Read the PR body
     and existing review comments so nobody re-reports what is already raised.
   - Area of code (no diff): argosy `base: "empty"` plus `paths`.
2. **One shared checkout** at the head commit: `git worktree add --detach arena/src <head>`.
   Every agent passes this path as `cwd` to the argosy tools. Argosy state is keyed by project
   path, so separate worktrees could see different styleguide rules.
3. **Scratch worktrees** for repro tests, one per agent: `arena/scratch/<name>`. If tests only run
   on another machine (for example Linux-only code on macOS), set them up there instead
   (`hc machine ls`, then `hc exec --on <machine> --timeout 600 ...`, each with its own
   `CARGO_TARGET_DIR`), and write `arena/repro.sh <name> <test-filter>` so agents can run a
   targeted test remotely in one command. Check that it works **before** launching anyone.
   Check the baseline too: a test or lint that already fails before the change is not a finding.
4. **Check argosy in every harness.** Each agent needs the argosy MCP server with
   `start_review`, `review_diff`, `report_finding`, `review_findings` and `search_rules`.
   Confirm with each harness's MCP listing (for example `claude mcp list`, `codex mcp list`, the
   kiro agent config) before launching. If one lacks it, tell it to review with `git diff` and
   plain file reads instead, and say so in the report.
5. **Write `arena/BRIEF.md`**: the target (PR URL or range, base and head SHAs), the shared
   checkout path and the exact `start_review` arguments (same `base`/`commit`/`paths` for
   everyone), the scratch paths and `repro.sh`, the rules above word for word, the team's names,
   your terminal address (find it in `hc ls`), and the file formats below.

### File formats

Each agent writes `arena/findings/<name>.json`, rewriting the whole file each time:

```json
[{"id": "<name>-1", "priority": "P1", "title": "[P1] ...", "path": "src/x.rs",
  "line_start": 40, "line_end": 52, "body": "failure scenario, why it matters",
  "fix": "how to fix", "rule_uris": [], "evidence": "how you know"}]
```

Votes go in `arena/votes/<name>.json`:
`[{"finding": "F3", "vote": "CONFIRM|REFUTE|UNSURE", "priority": "P2", "evidence": "..."}]`

Messages to the organizer: `hc send <organizer> "DONE <name>: <N> findings"` and
`hc send <organizer> "VOTED <name>"`. Nothing else is needed; the organizer reads the files.

## Launch

Use full paths if a binary is not on hc's PATH (`which codex claude kiro-cli`). Agents only write
under `arena/findings`, `arena/votes` and their own scratch worktree.

```sh
P='Read /abs/path/arena/BRIEF.md and do the review. Your name is NAME. The organizer is terminal <tN> (hc send <tN> ...).'
hc run --bg --name kiro   --cwd arena/src kiro-cli chat --trust-all-tools "${P//NAME/kiro}"
hc run --bg --name codex  --cwd arena/src codex --dangerously-bypass-approvals-and-sandbox "${P//NAME/codex}"
hc run --bg --name claude --cwd arena/src claude --dangerously-skip-permissions "${P//NAME/claude}"
```

Start-up prompts: kiro shows workspace trust (`enter`), then the trust-all-tools warning, which you
answer with `hc keys kiro down enter` ("Yes, I accept"). codex asks to trust the folder (`enter`).
claude asks to trust the folder with "No, exit" preselected (`hc keys claude down enter`).
Run `hc read <name> | tail` after about 10 seconds to confirm each agent is working.

## Round 1: independent review

- Review yourself while they work, **without reading their files yet**, so your review stays
  independent. If the harness has a review subagent (for example craft's `review` tool, or a
  reviewer `task`), run it on the same scope and treat its output as one more reviewer, then
  check its findings like anyone else's. Otherwise run `start_review` yourself and work through
  `review_diff` file by file, with `search_rules` for the code each hunk touches.
- Write your own findings to `arena/findings/organizer.json` (plus `reviewer.json` for the
  subagent) in the same format.
- Agents may share leads over hc ("look at the error path in X"), but each finding is reported by
  whoever writes it up with evidence.
- Set a deadline. When it passes, tell everyone round 1 is closed and stop reading new edits.

## Merge

Read every `findings/*.json` and build `arena/LEDGER.md`: one row per unique root cause, with an
ID (`F1`, `F2`, ...), the reporters, the best title, priority, location and failure scenario.

- Same root cause = same defect, even if the reported lines or wording differ. Different root
  causes in the same lines stay separate.
- Merge evidence from all reporters into the row. Keep each reporter's original id so credit is
  traceable.
- Drop out-of-scope items into an "outside scope" section, and drop anything the PR or its
  existing comments already raise.

## Round 2: cross-verification

- Every finding is checked by **at least two agents other than its reporter, always including you
  as organizer**. Assign the rest round-robin so the work is spread evenly. Your own and the
  review subagent's findings go to the other agents, so verification runs both ways.
- Send each agent its list of ledger IDs and point it at `LEDGER.md`. Agents vote in
  `votes/<name>.json` with evidence per Rule 5.
- Verify yourself: trace the code path, and run a targeted repro (`repro.sh`) whenever the claim
  is about runtime behavior and a test can show it. A reproduced failure settles a dispute.

## Consensus

For each ledger finding:

- **Confirmed**: you confirm and at least one other verifier confirms, and no REFUTE with concrete
  evidence remains unanswered.
- **Disputed**: a REFUTE with evidence. Send the refutation to the reporter for one rebuttal, then
  decide yourself on the evidence (a repro wins over argument). Report the result as confirmed or
  rejected and note the dispute.
- **Rejected**: you refute with evidence, or every verifier refutes or is UNSURE and nobody can
  show the failure.
- **Priority**: the median of reporter and verifier priorities; you break ties with a sentence of
  justification.

Record every confirmed finding in your own argosy session with `report_finding` (it validates path
and line range against the snapshot), then `review_findings` to audit the final set. If the user
wants CI or PR output, export with `review_findings` `format: "sarif"` or `"rdjsonl"`.
Do not post to the PR unless the user asks; if they do, post one review with inline comments via
`gh api` or `gh pr review`, never one comment per finding without being asked.

## Running the rounds

- Check progress with `hc read <name> | tail` and by reading the agent's files, not by trusting
  messages. hc can deliver messages long after they were sent and in the wrong order; check every
  message against the files and do not reply to stale ones. Once a round closes, do not let late
  messages reopen it.
- A "blocked (permission)" or "hit an error" notice from hc can be a false alarm or long stale.
  Read the screen (`hc get <t>` shows status) before pressing keys. If a model is throttled, send
  one "please continue" and move on; a reviewer that never finishes is noted in the report.
- `hc exec --on <machine>` defaults to a 60-second timeout; always pass `--timeout 600` for builds.

## Report

Finish with:

1. **Consensus findings**, ordered by priority: ID, priority, title, `file:line`, failure
   scenario, fix, reporters and verifiers, and whether it was disputed. Point out findings found by
   only one reviewer, since those are what a team review adds.
2. **Rejected findings**: title, reporter, and the evidence that rejected them.
3. **Outside-scope notes** worth a follow-up issue.
4. **Scoreboard**: per agent, findings reported, confirmed, rejected, and votes cast. This is for
   calibration, not ranking.
5. What is still running (terminals, worktrees on each machine), with an offer to clean up:
   `hc kill <t>` once per terminal (it takes one address), `hc rm <t>`, and `git worktree remove`.
