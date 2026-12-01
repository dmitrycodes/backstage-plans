# Security review: no-manual-registration (2026-12-01)

**Verdict:** PASS
**Gate:** ground-truth, contrarian and then /to-website may run.
**Clones:** backstage/backstage@6b4aecb (tag v1.57.0), dmitrycodes/backstage@1a1bf22

## Summary

The plan narrows what the running app accepts and adds no component, credential or
dependency. Read-only mode does what the spec relies on it for. No critical or high
finding. One medium, pre-existing exposure is fixed in the spec. One low is accepted.

## Trust boundaries

| Boundary | Crosses | Assets | Control | Verified |
| --- | --- | --- | --- | --- |
| Browser, API client or MCP agent → catalog backend | location create, update, delete | catalog contents | `catalog.readonly` refuses all three; dry-run create is exempt | `plugins/catalog-backend/src/service/createRouter.ts:608-611`, `:751`, `:779` |
| Dry-run create → store | caller-supplied location | catalog contents | returns after processing, no store write | `plugins/catalog-backend/src/service/DefaultLocationService.ts:75-77`, `:131-166`, `:168-211` |
| Dry-run create → location type | `type` field | backend's local files | only `url` is allowed by default | `plugins/catalog-backend/src/service/CatalogBuilder.ts:191`, `DefaultLocationService.ts:68-74` |
| MCP agent → register action | tool call | catalog contents | action filter hides it; the action itself goes through the catalog API, which is read-only | `packages/backend-defaults/src/alpha/entrypoints/actions/DefaultActionsService.ts:91`, `:162-180`; `plugins/mcp-actions-backend/src/services/McpService.ts:271-294`; `plugins/catalog-backend/src/actions/createRegisterCatalogEntitiesAction.ts:72-80`; `packages/catalog-client/src/CatalogClient.ts:592-600` |
| Network → backend port 7007 | any request | GitHub token, template runs | none before this plan: no host set, so all interfaces; the spec now binds `127.0.0.1` | `packages/backend-defaults/src/entrypoints/rootHttpRouter/http/config.ts:21`, `:63`; `http/createHttpServer.ts:45-46`; target `app-config.yaml:108-111` |
| Anyone who reaches the app → guest identity | sign-in | everything the allow-all policy permits | guest works only in development unless explicitly allowed | `plugins/auth-backend-module-guest-provider/src/resolvers.ts:31-33` |

The app's installed catalog backend is a later patch release (4.0.6) than the clone
(4.0.3). The installed route handlers were read during grilling and gate the same routes.

## Findings

### SR-1 medium — Backend reachable from the network with passwordless sign-in

- **Where:** Implementation Decisions, which did not address `backend.listen`.
- **Threat:** with `yarn start` running, someone on the same network signs in as guest. They
  can run the example template, creating GitHub repositories with the maintainer's token,
  or use a dry-run registration or location analysis (`createRouter.ts:830`) to read catalog
  files the token can see. Read-only mode stops neither. This exists today and the plan did
  not widen it.
- **Fix:** `backend.listen.host: 127.0.0.1`, with an acceptance criterion and a test.
- **Status:** fixed in spec

### SR-2 low — A failed template run invites retries that leave repositories behind

- **Where:** Further Notes, "Known limitation: the example template fails."
- **Threat:** the run reports failure after publishing. A person, or an agent using the MCP
  `execute-template` action, retries under another name and leaves more repositories.
- **Fix:** a warning in the known limitation.
- **Status:** accepted by dmitrycodes: "ignore number two"

## Not applicable

- **Credentials and secrets:** none added; the existing `${GITHUB_TOKEN}` reference is unchanged.
- **Tenant isolation:** one maintainer, one local instance.
- **Network egress:** no new outbound connection.
- **Supply chain:** a dependency is removed and none added.
- **Data handling:** no personal or customer data; the new entity is the repository's own descriptor.
- **Audit and detection:** local single-user app; refused location calls are not a signal anyone would act on.
- **Failure behaviour:** the controls are static config in the backend; the e2e tests catch a regression.

## Notes for ground-truth

- Whether the frontend, the backend's own calls to `localhost` and the Playwright server
  check all work with the backend bound to `127.0.0.1` is UNVERIFIED. It was not run.
- Whether `http://[::1]:7007` is reachable before the change, which the new test relies on,
  is UNVERIFIED.
