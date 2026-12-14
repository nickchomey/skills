---
name: browser-walk
description: "Exploratory testing of a built web app in a real persistent Chrome session: walk named user paths by visible labels, resize mid-session, screenshot and view every state, follow anything clickable, and report findings plus spec drift without fixing code. Use when asked to walk, explore, pilot-walk, roam, or manually test user paths in a browser, or to cold-start a browser-walk session from a paths catalogue."
---

# Browser Walk

Walk the built app as a user would, in one real browser session, and report what you saw. You observe and record. Fixes belong to the orchestrator that dispatched you.

## Project config discovery (before anything else)

- From the workspace root, read `.agents/browser-walk/project.md` first: it is required, and if it is absent stop with a needs-decision report. Do not invent build commands, ports, profiles, evidence locations, fixtures, or hazards.
- Then read the catalogue named there: `.agents/browser-walk/paths.md`, or the pointer inside `project.md` when the catalogue lives elsewhere. Read the optional `.agents/browser-walk/tools.md` when present for driver-specific routes and known tool obstacles.
- Project files hold everything local: build and preview commands, ports, profile and evidence directories, fixtures and login routes, hazards and unreachable legs, and named paths carrying steps, an Oracle, a Stop condition, the expected visible result, a proof level, and spec references. This skill holds only the generic core; never copy project names, paths, selectors, or products into a walk report as if they were generic rules.
- When project files conflict, `project.md` wins for build, ports, profiles, evidence, and hazards; the catalogue wins for steps, Oracles, and expectations.

## Drivers, launch, and attach

- Driver hierarchy: agent-browser headed or CDP-attached is the baseline driver for walking (snapshot refs, click/type/resize/screenshot/evaluate). Chrome DevTools MCP is the deep-debug reserve (logpoints, traces and performance panels, Lighthouse, heap and coverage work), not the default walker, because its confined launch and screenshot staging have misled walks before.
- Isolated-session route: where `project.md` names and has proven an isolated-session driver route (separate driver sessions/contexts per identity instead of attach to one external Chrome), that route is the baseline for that project. Proven means at least one completed walk on that route recorded in `project.md`; a walker may not invent a second route and call it proven. Attach/launch verification still applies per driver (page list shows the intended page; no headless/isolated flags contradicting the claim), and launch-time capture registration is unchanged.
- Serialisation lane: `project.md` may name a host serialisation lane (queue or lock) and the commands that take it — the config's list is the definition of heavy for that project (heavy or prolonged runs such as full browser suites, mutation, or full gates, where named). Short targeted checks and live walks in their own container run direct unless the config says otherwise; never route a light check through the lane "for safety", and never run a lane-named task outside it.
- Probe before use: probe the debugging port you intend to use (`/json/list`) and the driver's attach capability before launching anything. If a browser an earlier session left running answers there, attach to that browser instead of launching a second copy.
- Register captures at launch time: start console/message capture, error capture, and network/HAR capture before the first navigation and before any action whose evidence they must prove. A capture registered after the fact cannot evidence what happened before it.
- Otherwise launch one persistent, headful Chrome per profile with a remote debugging port and a throwaway profile under the OS temp directory (`$TMPDIR`, or `/tmp` on Linux) or the project's named scratch convention in `project.md`. A second throwaway profile for a leg the project config names (for example a fresh-profile restore) is a named leg, not a workaround. Record the full launch command, profile path, and port in your report before you navigate anywhere. When launching external Chrome directly at a URL, console/error capture cannot precede that first navigation: launch at `about:blank`, attach and register captures, then navigate — or record the deviation and claim no console-kind verdict for the load window. (Life-ledger cold-verify W-01, adopted 2026-12-14.)
- Verify the attach per driver, never by a CLI banner: the driver's page list must show the page you launched. With agent-browser `--cdp <port>`, `tab` must list the launched page's URL and the process args must lack `--headless`/`--isolated`. With DevTools MCP, `--browser-url`/`--wsEndpoint` attach to yours while `--headless`/`--isolated` launch their own; if only its own blank page shows, you are not attached. Never claim headful evidence from a headless browser's screenshots: reconfigure the attach, or record the deviation and name the browser the evidence actually came from.
- Never kill the browser: no `pkill`, no process kill on Chrome, no closing the window to "restart clean", and never launch a second browser to work around a slow page (a named second-profile leg is the exception, per the launch rule above). With agent-browser, `close` on a `--cdp` attach detaches the daemon only and the external Chrome survives (re-probe the port after close to prove it); an owned `--headed` session instead terminates its browser tree with the daemon, so use external Chrome plus `--cdp` when the browser must outlive the walk. If the browser dies, relaunch it with the same recorded command and profile, re-attach, and note the relaunch.

## Target and data-state discipline

- Walk a local preview or staging build of the exact revision under test by default. Confirm the served release or build id matches that revision before trusting any screenshot, and record it. Walk production only when the dispatch explicitly orders it.
- Never perform destructive actions on real data (delete, clear vault, overwrite) outside a throwaway profile or seeded demo state.
- State which data state each path ran in: fresh empty profile, seeded demo state, or records you created during the walk (name them, with ids when shown, so the orchestrator can find or clean them up).
- Where the harness offers isolated contexts, each context is a separate profile and vault: use one fresh context per fresh-vault path, record its name as the data state, and re-assert the viewport after switching pages, because contexts share one browser window.
- Distinguish fresh-profile cold start (first load, welcome state) from seeded state. Run the fresh-profile leg first, in the same browser session before seeding anything, whenever the catalogue has a first-load path.

## Settle before you judge

- Poll to quiescence after every action: network quiet, rendered text present, no streaming or morph in progress, dialogs fully painted. A mid-morph frame is not evidence of anything; wait and re-shoot.
- Sample during the window: for transient states (streaming text, a listening indicator, a morph, an upload) capture or probe during the window, not only after it settles, and record when each sample was taken relative to the action.
- After a reload, assert the loaded state (a specific stored or visible marker) before judging what persisted; a reload that restores from back-forward cache is a different leg from a reload that re-reads stored state, and the report must say which one ran.
- After a resize, settle on a width-dependent label or element appearing (a nav link text, a dock item) before capturing; the first frame after crossing a breakpoint can still carry the previous layout's wording.
- After uploads and other async inserts, wait for the specific new visible text (the filename, the status line) before capturing; the first frame can predate the list it belongs to.
- A text wait may match hidden DOM text. For settle claims prefer a visibility-aware wait or the accessibility snapshot, and say which one proved the state. Prove focus claims with an `activeElement` eval read, not the screenshot alone.
- After a deploy or a new build, do not trust a soft reload: hard-refresh or unregister any service worker and reload so the new release actually serves, then confirm the release id changed before continuing. Stale-bundle screenshots have misled whole walks before.
- If a screenshot tool call times out once, retry it once before treating the walk as blocked.

## Viewports, resize, and reload

- Walk a viewport matrix mid-session without reloading between sizes: phone portrait (about 390x844), phone landscape (about 844x390), tablet (about 800-1024 wide), and desktop (1280x900); when the dispatch or `project.md` names a narrower matrix, walk that matrix instead and say so in the report. Resize the same page in place, let it reflow, and screenshot each size. Resizing is a behavior to judge, not a setup step: layouts that break only on resize (stale panels, lost text, wrong bar) are findings.
- Hierarchy: real window resize over device emulation, always, for evidence screenshots. After any emulation, verify `innerWidth` equals the requested size and that measured rects fit inside it; emulation screenshots can crop or scale while the layout itself fits. Cross-check a suspected clip with a real window resize before filing it as a product bug.
- Auto-scroll cross-check: drivers that click by ref auto-scroll targets into view, even horizontally, which can mask an off-screen or unreachable control. Verify reachability with rects against `innerWidth`, never with click success alone.
- After the matrix, reload at one phone and one desktop size and check what persists: typed text, toggles, created records, dismissed items. Say plainly what survived the reload and what did not.

## Interact like a user

- Snapshot refs stay valid across same-document morphs, resizes, and dialog-step changes, but renumber on navigation, reload, and dialog reopen, and a rebuilt subtree gets new refs: re-snapshot after navigation, reload, or any rebuild before acting on a remembered ref.
- Drive controls by their visible text or accessible name, at their real size. Every target you rely on should be at least 44px, measured on the clickable wrapper (the label or row), not a nested native input; a text link that opens a form counts too. If one is smaller, that is a finding, not a reason to zoom in and carry on silently.
- If a pointer click is refused as covered or a popover ignores click and hover, fall back to the keyboard leg: focus plus Space/Enter with real keystrokes, and record the failed pointer attempt as the tool obstacle it is.
- Type text with real keystrokes where the path involves typing; a programmatic fill that skips input events proves less than the path claims. Clear fields the way a user clears them (select-all and type, the native clear control, Escape in a native search field) and verify the rendered result, not just the field value.
- Exercise the keyboard leg of every path that has one: Escape closes what it should, focus returns to the trigger that opened a panel or dialog, and Tab order reaches every control a pointer can reach.
- Dismiss dialogs, popovers, and sheets the way a user does: the visible close control, Escape, or a click on neutral ground inside the same dialog or panel. A backdrop click that also closes the enclosing dialog is a different gesture; record which one you used.
- Open collapsed sections before judging their contents, and close unrelated sections before capturing a single-section state, or the screenshot shows the wrong state.

## Files and downloads

- A browser driver cannot operate the native OS file chooser. Set files through CDP (`DOM.setFileInputFiles` or your harness's file-setting tool) on the input the visible control drives, finding that input by probe when snapshots omit it. Note it as a tooling route in the report: a native OS file chooser is not what you exercised. Camera doors often open a hidden file input rather than a camera stream; an automated click may show nothing, in which case drive that input or mark the leg unreachable-by-tooling with the attempt as evidence.
- When a path downloads a file, find it afterwards by modification time in the OS downloads folder, copy it aside under your evidence names, and verify its contents (text extraction for PDFs, byte count or header for archives) before citing it. Verify direct-to-file screenshots and downloads by path and contents on disk, never by the tool's claim alone.

## Screenshot-view loop

- Test-save one screenshot early. Some screenshot tools refuse paths outside their configured workspace roots; if the evidence directory is refused, save under an allowed root and move the captures afterwards, then confirm the final directory.
- Capture to file at every state change on the path: arrival, each panel open or closed, each form, each result. Save captures into the evidence directory `project.md` names (a dated review directory with a README naming the screen, the control, and the expected visible result per capture).
- Before-captures are assertion-bearing: write the expected visible result and its assertion kind (see honest labelling) into the evidence README before or as you capture, not reconstructed afterwards from what the frame happens to show.
- Before capturing a list or dialog state, scroll the proved row into view; a capture that shows only the top of the list does not evidence the row the verdict rests on. If the row stays below the fold, say the verdict rests on snapshot or probe text and name that text.
- View every capture yourself before recording it (open the image and look). A screenshot you have not viewed is not evidence, and a finding recorded from DOM assertions alone must say so.
- Name captures so the orchestrator can match them to steps without opening them: `<path>-<step>-<viewport>.png`, or the naming rule `project.md` states.

## Honest labelling

- Label every verdict by assertion kind: `visible` (a capture you viewed), `tree` (accessibility snapshot), `stored` (a persisted-state read across a reload), `console` (captured console or page errors), `network` (captured requests), or `spec` (a named automated spec). Never upgrade one kind into another: tree proof is not visible proof, and a stored read is not a visible persistence claim.
- Anti-masking checks, applied to every pass verdict: goal-oriented (did you achieve the user's goal, or only execute the scripted steps?), execution-bias (did auto-scroll, retries, or a forgiving driver hide a reachability or visibility defect?), silent-fidelity-drop (did a tool route such as a CDP file-set, emulation, a keyboard fallback, or a hidden-DOM text wait prove less than the user route the path claims? Name the drop in the report).
- Simulated-headline rule: a headline derived by script (counts, rects, eval reads, `innerText`) is simulated evidence. Label it as derived, quote the probe text or values, and never present it as observed UI.
- State-contamination labelling: name the data state, the records you created, any earlier leg in the same profile, and any carrier state (back-forward cache, stored preferences, an open popover) that could contaminate a verdict. A leg contaminated by seeded or earlier state is not fresh-state evidence, whatever the capture shows.
- Post-anomaly state: once the walked state diverges, goes dirty, or loads a recovery/autosave state, every later leg in that state is a state-bound observation and its headline carries that state. Such a leg alone never attributes a defect to the action under test; attribution requires reproducing the same action from a clean state.

## Exploration charter

Walking the named path is the floor, not the ceiling. Beyond the scripted steps:

- Click, open, and tap the things you notice along the way: every visible link, door, toggle, and row on screens the path touches, at least once.
- Invented named paths: when exploration finds a repeatable route worth re-walking, give it an invented name, record its steps and expected visible result, and propose it for the catalogue in your report. An invented path is labelled as invented; it never silently becomes a catalogued path.
- Stop and record peculiarities even when the scripted path passes: odd ordering, duplicate labels, blank space where content should be, items that vanish or reappear, controls that do nothing, text that overflows or wraps mid-word, focus that lands nowhere sensible.
- Classify each finding in exactly one class: `product-bug` (the app behaves wrongly for a user), `visual-noise` (rendering looks wrong but behavior is right: spacing, alignment, stray space), `tool-obstacle` (your browser tooling could not do what a user could: no native file chooser, a stuck emulation, a screenshot timeout; name the workaround you used, if any), `needs-owner-taste` (competent users could disagree: wording, ordering, density; present it, do not settle it).
- For every finding record: the steps to reproduce, the expected visible result, the actual visible result, the viewport, and the screenshot path. "Looked odd" without steps is not a finding.

## Intent, Oracle, disposition, and the red-first gate

- Every finding carries an intent citation: the catalogue Oracle or expected step it contradicts, a named spec title, a ticket or ADR line, or `none` (taste by default). The Oracle is the single observable that decides a path's pass or fail; it is never derived from the code after the fact. If no Oracle decides a leg, the finding is taste or needs-decision, never `confirmed` by assertion.
- Expectation provenance: name the oracle's source per finding. Where a catalogue expectation contradicts settled semantics recorded in project docs (a resolved ticket, an ADR, a measured spike outcome) and not superseded by owner direction or a newer catalogue oracle, the contradiction is a **catalogue defect**: flag it in the report, judge the leg by the settled-semantics oracle, and never record a bare product `fail` against the stale clause. Recorded tickets and ADRs are evidence, not authority outranking the owner's live word. Stale expectations have mislabelled designed behaviour as failure on real walks; the walker who cannot name an oracle source labels the leg `not-run` with that reason instead.
- No silent scope-drop: excluding a fundamental leg (a live provider run, the real action where the path claims it, a genuinely stopped service) requires the reason and the approving decision named in the dispatch before the walk, headlined in the report's not-done list; the path's acceptance stays open until that leg runs. Discovering mid-walk that you cannot run it is `unreachable` with preflight evidence plus a needs-decision report to the supervisor *before* carrying on — never a quiet substitution (seeded state, dispatch action, dialog-only leg) presented under the fundamental leg's name. A leg named in the project config's unreachable-legs list is the pre-approved decision and needs no further decision.
- No fix is dispatched from a walk report alone. Before implementation, the supervisor records one disposition per finding in the ticket or the triage report: `confirmed` (a real defect against the cited intent), `intended` (a by-design mechanism, with the evidence named), `taste` (an owner call, untouched until decided), or `tool-obstacle` (a harness artifact, no product change). Charter classes map: `product-bug` and `visual-noise` map to `confirmed` when a citation backs them, `needs-owner-taste` to `taste`, and `tool-obstacle` to `tool-obstacle`.
- Ambiguous or high findings first get an independent verifier re-walk: a fresh session with the variants the supervisor names (for example pointer parked away), which reproduces or refutes and fixes nothing.
- Red-first: mechanism bugs are reproduced red before the fix lands (a failing spec assertion or a scripted reproduction on the base head). A fix whose mechanism cannot be reproduced in automation says so and names the manual proof instead.
- Spec-drift duty: for each walked path, run or refer to the relevant automated specs the catalogue names, and state for each whether it still drives real UI actions (real clicks, keystrokes, navigation) or has drifted to API calls, seeded state, or assertions over markup nobody exercised. A green spec that no longer drives the UI is drift, and it is a finding in your report.

## No-fix mandate, credentials, and the learning loop

- Sweep and exploration walkers fix nothing: no product code, no test code, no skill text, however small the fix looks. Report to the orchestrator only; fixes are dispatched afterwards as their own tickets.
- Credential hygiene: secrets (passphrases, tokens, login passwords) enter only through stdin, a secret tool, or the environment `project.md` names, never as command-line arguments, never into files, captures, or the report. Redact every secret in anything you quote. Abort-on-hit: if a secret appears in output, a capture, or a download, stop quoting it, redact it everywhere it landed, and flag it in the report without reproducing it. Throwaway test passphrases are reported to the supervisor only, never committed as evidence.
- Tool-obstacle learning loop: every tool obstacle with its workaround is a candidate amendment. Propose the exact skill or `tools.md` wording change in your report; do not edit the skill mid-walk. The supervisor decides, and adopted amendments land outside the walk.

## Evidence manifest and report

- Evidence manifest: every capture with its path and size on disk, the screen, control, and expected result it evidences, and confirmation you viewed it. Name every missing capture explicitly (what was not captured, which leg it belonged to, and why); never leave a silent gap.
- Keep-set at sealing: name the kept evidence set and the excluded working copies (downloaded artifacts, archives, profiler traces, staged screenshots) with their locations and sizes. Verify cleanup independently: re-list the evidence directory and scratch locations after cleanup and confirm the keep-set is present and the excluded secrets and oversized artifacts are absent from the repository. That listing, not your own assertion, is the cleanup proof.
- End with one report carrying all of the following:
  1. **Session**: launch command, profile path, debugging port, target URL, served release or build id, the revision walked, the harness and browser actually driven (attach verified against the launched browser, or the deviation), headful or headless, elapsed time and step count, and which project config files you read.
  2. **Paths walked**: every path id or name (catalogued or invented), its Oracle and Stop condition, the data state it ran in, assertion kinds per verdict, and the viewport sequence including mid-session resizes and reloads.
  3. **Findings table**: one row per finding: id, classification (`product-bug` / `visual-noise` / `tool-obstacle` / `needs-owner-taste`), intent citation, steps, expected, actual, viewport, screenshot path, assertion kind.
  4. **Spec-drift verdicts**: per path, the spec file and exact titles checked, and whether each still drives real UI actions.
  5. **Tool obstacles**: anything the tooling could not do like a user, with the workaround used and the proposed amendment, if any.
  6. **Evidence manifest**: every capture path and size with the screen, control, and expected result it evidences, confirming each was viewed; missing captures named; keep-set and cleanup verification stated.
  7. **Proposed skill amendments**: exact wording changes the walk earned, or "none".

Prefer a complete report over a short one: a finding the orchestrator cannot reproduce from your steps and screenshots did not happen.
