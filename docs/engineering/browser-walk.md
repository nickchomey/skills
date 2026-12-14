## What it does

`browser-walk` is exploratory testing of a built web app in a real persistent Chrome session. It tells the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) to walk named user paths by their visible labels, resize mid-session without reloading, screenshot every state, view every capture, and follow anything clickable along the way.

It never fixes what it finds. A walk finding is reported with the intent it contradicts and waits for a supervisor disposition before any fix is dispatched, so the evidence stays separate from the repair.

## When to reach for it

Type `/browser-walk`, or the agent reaches for it automatically when a task asks for a manual, pilot, or exploratory walk of user paths in a real browser.

| Your situation | Reach for |
| --- | --- |
| A built app needs a human-like walk of its named paths before handoff or landing | `browser-walk` |
| Something is broken and the mechanism needs diagnosis | [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs) |
| A design or state question needs throwaway code to settle it | [prototype](https://aihero.dev/skills-prototype) |

## Prerequisites

A built or staged version of the app to walk, a real Chrome the agent can drive headfully, and the consuming repo's local config at `.agents/browser-walk/project.md`, which holds the build and preview routes, profiles, evidence location, and hazards. Without that file the walk stops with a needs-decision report rather than inventing them.

## Walk, judged by its Oracle

The skill's leading word is **walk**: one persistent browser session, driven the way a user drives it, at real sizes, through collapsible sections and dialogs, with the keyboard leg exercised wherever a path has one. Resizing mid-session is behaviour to judge, not setup, because layouts that break only on resize are findings no single-size pass sees.

Every named path carries an **Oracle**, the single observable that decides its pass or fail, plus a Stop condition naming the first observation that ends the walk. Findings cite the Oracle or intent they contradict, carry an assertion kind (visible, tree, stored, console, network, or spec) so a snapshot read never masquerades as a viewed screenshot, and are classified exactly once as a product bug, visual noise, tool obstacle, or owner taste. That labelling is what keeps a green walk honest when the driver auto-scrolled, emulated, or set a file through CDP instead of the route a user would take.

## Common questions

**Will the walk fix the bugs it finds?**

No. Sweep and exploration walkers fix nothing, in product code, test code, or skill text. The report goes to the supervisor, dispositions are recorded there, and fixes are dispatched afterwards as their own work.

**What happens when a repo has no browser-walk config?**

The walk stops and reports needs-decision. Build commands, ports, profiles, fixtures, and evidence locations are project facts, and a skill that invents them produces evidence against the wrong target.

## It's working if

- The report opens with the launch command, profile path, debugging port, and served release, and names the browser actually driven.
- Every capture path in the report is one the walker opened and viewed, and every missing capture is named with its reason.
- Each finding carries its classification, its Oracle or intent citation, the viewport, and the screenshot that evidences it.
- The repository diff after the walk shows no fix-shaped changes: the walk observed and recorded only.

## Where it fits

A reach-for-it-anytime standalone: it runs beside a ticket that touched a catalogued flow, or as a periodic pre-landing sweep, entirely off the main flow's chain. Its closest neighbours are [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs), because the walk's deep-debug reserve hands mechanism questions to that discipline instead of settling them from captures, and [prototype](https://aihero.dev/skills-prototype), because where a prototype builds throwaway code to answer a question you have to see, a walk drives the real built app and reports what a user would meet. The full map lives in [ask-matt](https://aihero.dev/skills-ask-matt).
