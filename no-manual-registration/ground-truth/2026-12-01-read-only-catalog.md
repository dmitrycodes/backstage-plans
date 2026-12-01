# Ground truth: no-manual-registration (2026-12-01)

**Spec:** `no-manual-registration/SPEC.md`
**Clones:** backstage/backstage@6b4aecb (tag v1.57.0) as `backstage`,
dmitrycodes/backstage@1a1bf22 as `app`

## Summary

**NOT-FOUND: 0. MISMATCH: 1** (C17). One omission (G1). One claim UNCERTAIN (C18).

## Method

Claims were checked in one pass by the main agent, not by one subagent per claim.

Claims marked *run* were also exercised on a throwaway copy of the local checkout
(`1a1bf22`, installed packages) with the planned changes applied, on ports 7107 and 3100,
without `GITHUB_TOKEN`. "Before" behavior was read, with read requests only, from the
unchanged app already running on ports 7007 and 3000. The copy was deleted afterwards. The
planned Playwright tests were not written, and the definition-of-done commands (AC15) were
not run.

Paths without a prefix are in the `backstage` clone.

## Claims

| ID | Verdict | Claim | Spec section | Evidence |
| --- | --- | --- | --- | --- |
| C1 | VERIFIED, run | Read-only refuses location create (except dry run), update, delete with 403 | Implementation Decisions; AC1-3 | `plugins/catalog-backend/src/service/createRouter.ts:608-611`, `:751`, `:779`; AC1-3 each returned 403 |
| C2 | VERIFIED | It does not gate entity delete or refresh | Implementation Decisions | `createRouter.ts:122`, `:395` have no read-only check |
| C3 | VERIFIED | The template publishes, then fails at `catalog:register`, and skips the notification | Further Notes | `app:examples/template/template.yaml:52-71`; `plugins/scaffolder-backend/src/scaffolder/actions/builtin/catalog/register.ts:102-111` rethrows. Not run: needs GitHub |
| C4 | VERIFIED, run | The app discovers features from its dependencies, so removing the dependency removes the page | Implementation Decisions; AC7 | `packages/cli-module-build/src/lib/bundler/packageDetection.ts:68`; `/catalog-import` showed the 404 page |
| C5 | VERIFIED, run | The scaffolder hides its register button when the route is absent | Implementation Decisions; AC8 | `plugins/scaffolder/src/routes.ts:22-26`; `RegisterExistingButton.tsx:48`; title at `translation.ts:350`; button gone |
| C6 | VERIFIED, run | Removing the dependency and updating the lockfile leaves `yarn install --immutable` passing | AC6 | succeeded; no other package depended on the plugin |
| C7 | VERIFIED | `catalog.import` config only serves the removed plugin | Implementation Decisions | only readers: `plugins/catalog-import/src/components/helpers.ts:38`, `:45`, `src/api/CatalogImportClient.ts:240` |
| C8 | VERIFIED, run | `entity-context-menu-item:catalog/unregister-entity: false` removes the menu item | Implementation Decisions; AC9 | `plugins/catalog/src/alpha/contextMenuItems.tsx:105-107`; menu went from three items to "Inspect entity", "Copy entity URL" |
| C9 | VERIFIED, run | Entity page URL is `/catalog/default/component/backstage`, although the index is moved to `/` | AC9 | `plugins/catalog/src/alpha/pages.tsx:198` |
| C10 | VERIFIED, run | `backend.actions.filter.exclude` with those ids hides both actions | Implementation Decisions; AC10 | `packages/backend-defaults/src/alpha/entrypoints/actions/DefaultActionsService.ts:162-180`; `actionsRegistry/DefaultActionsRegistryService.ts:265` |
| C11 | VERIFIED, run | MCP endpoint, tool names, and a not-found error for an excluded tool | AC10-11 | `plugins/mcp-actions-backend/src/services/McpService.ts:391`; `src/plugin.ts:116`; `tools/call` returned `isError` with `Action "catalog.register-entity" not found` |
| C12 | VERIFIED, run | The file location loads the component; owner `guests` resolves to `group:default/guests`; examples still load | Implementation Decisions; AC4-5 | AC4 and AC5 matched exactly |
| C13 | VERIFIED, run | Guest token from `/api/auth/guest/refresh` as `backstageIdentity.token` | Acceptance Criteria | `plugins/auth-node/src/proxy/createProxyRouteHandlers.ts:74` |
| C14 | VERIFIED, run | `listen.host: 127.0.0.1` leaves the app working and closes `[::1]` and the LAN address | Implementation Decisions; AC12 | `lsof` showed only `127.0.0.1:7107`; `[::1]` and LAN refused; browser sign-in and Node `fetch` to `localhost` worked. Before: both `[::1]` and LAN returned 200 |
| C15 | VERIFIED | The production start command loads `app-config.yaml` first; production config sets its own listen and locations | Out of Scope | `app:packages/backend/Dockerfile:60`; `app:app-config.production.yaml:14` |
| C16 | VERIFIED | The database is in memory | Problem Statement | `app:app-config.yaml:123-124` |
| C17 | **MISMATCH**, run | "To add a source later, add a declared location and **restart the backend**" | Further Notes | No restart is needed under `yarn start`: `plugins/catalog-backend/src/providers/ConfigLocationEntityProvider.ts:44-50` subscribes to config changes, and a location added to the running copy appeared within seconds |
| C18 | UNCERTAIN | A request to `[::1]:7007` is a test that fails before the change **on CI** | AC13 | true on this machine; the CI runner was not checked |
| C19 | VERIFIED | CI starts both servers and picks up `packages/app/e2e-tests/`; the existing test signs in as guest and checks the sidebar; the server check still works on IPv4 only | Testing Decisions | `app:playwright.config.ts`; `packages/e2e-test-utils/src/playwright/generateProjects.ts:37-43`; `app:packages/app/e2e-tests/app.test.ts`; installed Playwright 1.65.1 `isPortUsed` tries `127.0.0.1` and `::1` |

No version-currency claims: the spec pins no versions.

## Gap

- **G1:** before the change, "Register Existing Component" is also a **sidebar item**, not
  only a button on `/create`. It disappeared with the plugin on the copy. The spec and AC8
  cover only the button.

## Security review follow-up

Both items the security review left UNVERIFIED are covered by C14, except the CI runner
(C18).

## Fixes applied

Chosen by the owner and applied to the spec:

- **C17:** fixed. The spec now says no restart is needed under `yarn start`.
- **G1:** added. The implementation decision and AC8 cover the sidebar item.
- **C18:** caveat. AC13 asks the implementer to confirm the test fails in CI without the
  `host` setting, and to say so in the pull request if CI cannot show it.
