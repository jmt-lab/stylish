---
type: Skill
name: simplify-arena
description: Run a team challenge where several coding agents (craft, kiro-cli, codex, claude) launched through the hc CLI compete and collaborate to rewrite a function in fewer lines, while the result must stay readable. Use when asked to shorten, golf, or minimize a function with a team of agents.
---

# Simplification arena

You are the organizer and a competitor. Launch one each of kiro-cli, codex and claude in hc
terminals, give each an isolated worktree, let everyone share tricks over hc, judge entries against
the rules below, and report the winner with its final code.

## Rules (write these into the brief)

1. **Score**: lines of the target function, from its `fn` line through its closing `}`, counted
   after the project's formatter (for Rust, `cargo fmt` with the repo's config). Helper functions,
   constants or types added for the rewrite count toward the total. Comments count.
2. **Behavior is preserved**: the same Ok/None/Err outcome (or return value, or exception) for
   every input the original handles, and the existing tests pass unchanged. Error wording may be
   shortened, but every failure must stay a failure, and strings the tests check must still appear.
3. **Lint clean**: the project's linter passes with warnings denied (for Rust,
   `cargo clippy --all-targets -- -D warnings`).
4. **Readable — required, judged by the organizer.** An entry that fails any of these is rejected,
   however short it is:
   - Names say what things are. No one-letter names except conventional closure parameters
     (`|a, b|`, `|r|`) and short-lived loop indices. Keep the original parameter names.
   - No import aliases added only to shorten lines (`use x::LONG_CONSTANT as U`,
     `ResultExt as R`, `IntoIterator as I`).
   - No formatter dodges: no `#[rustfmt::skip]` (or the language equivalent), no brace-delimited
     macro calls used to stop the formatter from splitting them, no new macros.
   - No calls written in an odd form only to dodge line splitting, such as
     `Option::map(x, f)` or `R::whatever_context(...)` used in place of the normal method chain.
   - No packing unrelated values into one tuple to save a statement, such as
     `let (id, mut v) = ...map(|id| (id, vec![...]))`.
   - Error messages keep enough context to debug, such as the section or field name.
   - The function keeps a short comment where the logic is not obvious.
   - A teammate who has never seen the code can follow it top to bottom without decoding tricks.
   Fine and encouraged: better algorithms, better standard library calls (such as `subslice_range`
   or `is_sorted_by`), dropping redundant steps, small named closures, and `let … else`.
5. Only the target function and its imports may change. Do not edit tests or other functions.

The winner is the shortest entry that passes every rule. If two entries tie, the more readable one
wins. Report a golf-only version separately if one exists, but it cannot win.

## Setup

1. Find the function and count the baseline: format, then count its lines (the awk command in
   step 4 does this).
2. Create one worktree per competitor so builds never collide:
   ```sh
   mkdir -p arena
   for n in craft kiro codex claude; do git -C <repo> worktree add -q --detach "$PWD/arena/$n" HEAD; done
   ```
3. Check that tests and lint actually run locally **before** launching anyone. If they cannot
   (for example, Linux-only code on macOS), set up worktrees on a machine where they do run
   (`hc machine ls`, then `hc exec --on <machine> "git worktree add ..."`), one per competitor,
   each with its own `CARGO_TARGET_DIR`.
4. Write `arena/check.sh <name>`, a single command that every competitor uses to validate. It
   formats the entry, prints `LINES: N`, copies the file to the test machine if needed, and runs
   tests and lint. Always pass `--timeout 600` to `hc exec`: the default is 60 seconds, which cuts
   off cold builds and lint without an error. Line counting:
   ```sh
   awk '/^fn <name></{p=1} p{n++} p&&/^}$/{print n; exit}' <file>
   ```
5. Write `arena/BRIEF.md`: the target file and function, the baseline count, the rules above
   (including the readability section word for word), the `check.sh` command, the team's names and
   your terminal address (find it in `hc ls`), and the DONE format:
   `hc send <organizer> "DONE <name>: <N> lines"`.

## Launch

Use full paths if a binary is not on hc's PATH (`which codex claude kiro-cli`). Each agent works
only in its own worktree, so running without approval prompts is acceptable:

```sh
P='Read /abs/path/arena/BRIEF.md and do the challenge. Your name is NAME, your worktree is /abs/path/arena/NAME. The organizer is terminal <tN> (hc send <tN> ...).'
hc run --bg --name kiro   --cwd arena/kiro   kiro-cli chat --trust-all-tools "${P//NAME/kiro}"
hc run --bg --name codex  --cwd arena/codex  codex --dangerously-bypass-approvals-and-sandbox "${P//NAME/codex}"
hc run --bg --name claude --cwd arena/claude claude --dangerously-skip-permissions "${P//NAME/claude}"
```

kiro-cli shows two start-up prompts: workspace trust (press `enter`), then the trust-all-tools
warning. Answer it once with `hc keys kiro down enter` ("Yes, I accept"), not "don't ask again".
Run `hc read <name> | tail` after about 10 seconds to confirm each agent is working.

## Running the round

- Compete yourself in `arena/craft`. Iterate with `check.sh craft` and read the formatted output to
  see which lines the formatter split.
- Check progress with `hc read <name> | tail` and the awk count on each worktree.
- When anyone sets a new best, broadcast the trick to all teammates with `hc send`. This is a team
  effort, so sharing ideas beats hoarding them.
- **Judge every claimed best yourself** before you announce it. Read the diff (`git diff` in the
  worktree, including imports), run `check.sh <name>`, and check it against the readability rules.
  Reject a breach right away with the rule and a fix, and ask the agent to resubmit.
- Announce a final round with a deadline. Once it ends, tell everyone the challenge is closed.
- hc can deliver messages long after they were sent. Check each one against the current standings
  before acting on it, and do not reply to old progress notes.
- A "blocked (permission)" notice from hc can be a false alarm. Read the screen before pressing any
  keys.

## Golf tricks that usually stay readable

- Use a better standard library call instead of hand-written code (`subslice_range` for pointer
  arithmetic, `is_sorted_by` for checking neighbors with `windows(2)`).
- Use one tuple comparison instead of several `&&` checks: `(n.name(), n.n_type(e)) == (name, ty)`.
- Name a long condition in a `let`, so the assert or ensure macro stays on one line.
- Merge steps that repeat the same lookup. Remove sorting or checks that a structure already
  guarantees.

Know rustfmt's defaults when targeting Rust: `max_width` 100, `chain_width` 60,
`fn_call_width` 60, `single_line_let_else_max_width` 50, `struct_lit_width` 18.

## Report

Finish with:
1. A standings table: agent, lines, the trick that agent contributed, and any rejected entries with
   the rule they broke.
2. The winning function in full, with any changed imports, its line count against the baseline,
   and confirmation that tests, lint and the readability check pass.
3. Error messages that were shortened or merged, and any other change in behavior.
4. What is still running (terminals, worktrees on each machine), with an offer to clean up:
   `hc kill <names>` and `git worktree remove`.
