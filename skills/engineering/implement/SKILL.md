---
name: implement
description: Implement a ticket or spec item by following the project's own working rules. Use when a supervising session dispatches implementation work, or when the user asks you to implement a ticket or spec.
---

Implement the work described by the user in the spec or tickets.

Do not reopen the plan. If the ticket is ambiguous or contradicts the code, report the conflict instead of redesigning the work.

If the user passes a ticket reference, fetch it from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Read the project's agent instructions first. Follow their verification tiers and report contract instead of a fixed suite or a fixed report shape.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Work in one logical unit. When the work is done, leave the working copy in the state the project expects: a jj revision with a full description, a git commit on the current branch, or whatever its instructions name. Do not merge, land or publish the work yourself unless the project says to.

Before an edit, confirm `@` is the revision that should hold it. If `@` is a merge, a docs child, or another revision that must stay pure, run `jj new -m "<intent>"` first: a test or gate run does not move `@`, so an earlier merge is still the working copy when the next edit starts.

## Pre-flight before handoff

Do this in the implementer session before the internal review loop and before `retro`. The supervisor repeats the acceptance read from the diff, so hand them a map they can disprove rather than a list of claims.

### Acceptance-to-proof map

Quote each acceptance line from the ticket. Against each line, name the check that would fail if that line were false — the owning unit file, the exact browser block, a fast audit, or a read of the diff — and mark whether the proof is on the final head. Confirm every ticked line has a proof there. A clause deferred to another gate stays unchecked; a ticked line without a proof is not done.

### Negative-path checklist

Apply this to the diff, not only to the paths you wrote:

- For each new branch, exercise the other failure mode: a function that returns false must also be checked when it throws; a lookup by id as well as by card key; a record from another owner; a moved or missing first stage; a reference cycle.
- For each new set of ids, test an unselected member and a cross-owner member.
- For each rollback, make the operation throw, not just return false.
- For each new wire or persisted value, check the reader as well as the writer.

Record the paths you exercised and the result in the ticket evidence. If one cannot be exercised, say so in the report instead of ticking the line.

### Fast audits

Run these in the edit loop; they are per-edit and per-revision commands, not gates. Use the owning check files the ticket and the spec index name; do not infer the suite from the diff.

- Per edit: `mise run test:changed` (affected tests for the current revision, no file arguments) or `mise run test:related <source>` / `mise run test:file <test files>`; `SELFTEST_QUIET=1 mise run test:self <selftest file>` for one `scripts/**/*.selftest.mjs` file; `mise run fmt` before the audits, because formatting can change source text that guards read literally, such as the generated i18n anchor; `mise run check-spec-index`; `mise run test:self app/scripts/build/test-unit-chain-parity.selftest.mjs` for unit-chain parity; `mise run check-script-modes`; `mise run tsc` when any `.ts`/`.tsx` file changes, including browser specs; `mise run check-i18n` only on copy; for one owning browser block, the project's named browser runner (the ticket or the project instructions name it; never invent a wrapper task) — in STFBN, a solo spec through the heavy lane in the shape of `mise-tasks/test/rtc-browser.sh`: `ELECTRON_RUN_AS_NODE=1 /opt/OpenChamber/openchamber /opt/OpenChamber/resources/app.asar.unpacked/node_modules/@openchamber/web/build/bin/heavy.cjs run "<label>" -- pnpm exec playwright test --project=chromium <spec> --grep "<title>"`, run directly without a second queueing when already inside a heavy claim.
- Revision-ready gate, run ONCE before the first reviewer dispatch: the owning unit file(s) via `test:file`, `check-spec-index`, unit-chain parity, and the exact browser block(s) in one heavy-lane Playwright call (the `heavy.cjs run` shape above, or the project's named solo-browser task where one exists). When a fast node-contract check asserts the same behavior as a browser block, use it for the red proof and reserve the single Chromium call for the sealed green head; keep the browser red proof when the behavior exists only in the DOM. A new check's per-check mutation proof comes from one `mise run stryker-shard <shard> --force` in this worktree; only the all-shard `test-mutation` is owner-gated. For a UI change, also open the built page in the browser tool at 390 px and 1280 px, take screenshots and inspect them before reporting; record the visual observation in ticket Comments. Take screenshots only after the last product-code edit; if review fixes change CSS or layout, retake both sizes and rewrite the visual note before re-anchoring reviewers. Named Playwright assertions can pass while the rendered layout is visibly wrong. For a ticket touching a user-visible flow, the project's walk rule governs over the screenshot pass: run the path's codifying spec first and report its state before walking (spec-red/live-green and spec-green/live-broken are both findings), then walk the touched path in a real browser with Agent Browser as the baseline walk driver and first escalation surface, with Chrome DevTools MCP as the deep-debug reserve, labelling each step pass, fail, simulated, unreachable, or not-run and never reporting a journey green overall; if the spec no longer drives the real actions, update the spec in the same ticket. Playwright spec runs claim the heavy lane; a live Agent Browser walk in your own workspace container is not a heavy-lane spec run. Do not rerun the gate after every edit.
- An edit batch is one coherent step — the changes implementing one acceptance criterion, one seam, or one round of review fixes. Seal it with `jj new` or record the commit id as a boundary. Run checks at the end of the batch, not after each individual file edit; a half-finished batch or a superseded edit proves nothing.
- At the end of each edit batch: use `test:file` for the owning unit file and `test:self <one file>` for the selftest you are changing, plus the few-second audits (spec index, both Knip checks, lint, format, script modes, and boundary/rev-dep/integration-sites when their trigger applies). Never run full `check:selftests` or `test-unit` in the edit loop; they belong to the wave/phase gates.
- Do not run `verify`, `test-mutation`, `verify-matrix`, other engines, `deploy-demo` or `journey-live` — those are owner-gated and take minutes.

### Batched tickets

Splitting every ticket into its own session repeats the build, the full check battery and a review loop per ticket, even when the tickets touch the same files. One session may own two or three tickets that edit the same source files, or where one lands on code the other just changed, so that shared setup runs once. A shared spec file or a small shared renderer is not enough: a spec file is a container every nearby ticket shares, so tickets that share only a test file stay parallel sessions and each names its own blocks; the targeted lock serialises their browser runs anyway. Keep a ticket that needs a new harness or test-only seam out of a UI batch, because that work dominates the clock and blocks its batch mates. Implement a batch sequentially, one sealed `jj new` revision per ticket, each with its own red-then-green proof. Run one shared `build-fresh` and one targeted heavy-lane Playwright call naming every ticket's blocks, one revision-ready gate for the batch, one Standards plus Spec loop over the combined diff with a per-ticket acceptance-to-proof map, and one report with an evidence section per ticket. Land the batch as one merge; a ticket that turns out hard is spun back out on its own revision rather than holding the batch.

Fix a red fast audit inside the revision; do not defer it to the wave. For a `scripts/**` leaf, name the project's temp-mirror mutation task and use a red-then-green local mutant instead of a full shard. Read the final diff with `jj diff --git --color=never` before the scope audit; plain `jj diff --color=never` emits ANSI side-by-side output. Read the final diff against the ticket scope before reporting: claimed files, marker leaks, the ticket's Status line, acceptance boxes and evidence counts.

## Internal review loop

For tickets that need independent context, run this loop before `retro`:

- Create at most two review sub-agents using the Standards and Spec briefs from the `code-review` skill, one per axis. Create each once, with fresh context, following that skill's brief requirements in full: the full diff command and commit list for both axes, the standards-source files plus the complete Fowler smell baseline pasted into the Standards brief, and the spec path or fetched contents for the Spec brief. Do not pass your reasoning, a summary of what you already checked, or your conclusions.
- Send a follow-up to those same two sessions with the new head on every iteration; do not create a new reviewer pair each round. Pass the reviewer's `sessionID` on the follow-up and compare the returned id with the original: a fresh prompt with the full brief silently starts a new session, loses the first-round context and can re-flag a finding already closed. The sessions hold the earlier findings and verify closure.
- Tier by what needs independent context: a small mechanical ticket uses neither reviewer; a standard ticket uses the Spec reviewer alone unless the diff crosses files you did not open; cross-cutting work uses both axes, with the effort variant the `code-review` skill scales to the difficulty.
- Record the findings and their closure in the ticket evidence.

`retro` runs only after this loop closes, so its process notes include what the internal review caught.

## Report

End with the report the project's instructions require. When they ask for process notes, call the Skill tool with "retro" on your own session, after the internal loop closes, and make its output the process-notes section. Do not compress it.

The supervisor's independent review at landing stays theirs: do not treat your internal loop as that review or call `code-review` as the final authority. Use its briefs only inside the loop above, and check every acceptance criterion against its proving test before reporting.