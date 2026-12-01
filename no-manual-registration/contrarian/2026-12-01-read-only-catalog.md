# Contrarian: no-manual-registration (2026-12-01)

**Verdict: BUILD**

Reviewed by the same agent that wrote the spec, so independence is limited.

## Necessity

**The case for not building it:** one maintainer, local only, an in-memory database. A
runtime registration is gone at the next restart, and not registering is free.

**Why it fails:** the goal is that entities cannot get in that way, and registration is
open to more than the person at the UI: API calls, MCP agents and template runs
(`plugins/catalog-backend/src/actions/createRegisterCatalogEntitiesAction.ts:72-80`,
`plugins/scaffolder-backend/src/scaffolder/actions/builtin/catalog/register.ts:102`).
Habit does not stop those.

**Existing mechanism:** `catalog.readonly`
(`plugins/catalog-backend/src/service/createRouter.ts:115-116`, `:608-611`). The app has
not turned it on, and the plan's core is turning it on. Nothing already in effect covers
the goal.

## Simplest path

The cheapest solution to the goal alone is one line, `catalog.readonly: true`, and a test.

| Spec adds | Delta over the one line | Required by the goal? |
| --- | --- | --- |
| Remove the catalog-import dependency | no page or button that always fails | No, but the one line alone leaves a broken page |
| Disable the unregister menu item | one config line | No. Tidiness |
| MCP action filter | agents are not offered tools that fail; no extra enforcement | No. Tidiness |
| Declare the repository's component, fix its owner | one real entity | No. Owner's request |
| Bind the backend to `127.0.0.1` | closes network access to guest sign-in | No. A separate, existing exposure (SR-1) |
| Playwright tests | catch a regression | Yes: the target's `AGENTS.md` requires a failing test per behavior change |

Each addition is configuration or a removed dependency. Cutting the two tidiness items
would save a few lines of config and their assertions, which is not enough to send the
plan back.

## New subsystems

None. No new service, store, protocol, API surface, code module or trust class. The plan
removes one dependency and changes configuration, one descriptor field and tests.

## Reviewer objection

> "The target's `AGENTS.md` says one change per PR. Why do the loopback binding and the
> repository's catalog entry ride along with making the catalog read-only?"

Second:

> "You are shipping a template you know fails after creating a GitHub repository. Why
> keep it declared?"

Neither changes the verdict. The first can be answered by splitting the work into separate
pull requests at implementation time. The second is the owner's recorded choice and is
listed in the spec as a known limitation.

## Follow-up

The owner chose one pull request, now stated in the spec under Implementation Decisions.
