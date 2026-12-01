# Grill session — ingestion, enforcement and example data

- **Date:** 2026-12-01
- **Plan:** no-manual-registration
- **Topic:** Entities get into the catalog of dmitrycodes/backstage without anyone
  registering them through the UI.

## Facts gathered before round 1

Read from the local checkout (`1a1bf22`, Backstage 1.57.0 per `backstage.json`) and its
installed packages.

- `catalog.readonly: true` makes the catalog backend refuse location create (except dry
  run), update and delete. `POST /refresh` and `DELETE /entities/by-uid/:uid` are not
  gated by it.
- Besides the UI, the MCP `register-entity` action (catalog actions are enabled in
  `backend.actions.pluginSources`) and the scaffolder `catalog:register` action also create
  locations at runtime.
- `examples/template/template.yaml` ends with a `catalog:register` step.
- The database is in-memory SQLite, so runtime registrations are lost on restart.
- No GitHub catalog backend module is installed. `GITHUB_TOKEN` was unset in the shell
  used for this check.
- Of the owner's five public repositories, only `backstage` has a root `catalog-info.yaml`.
- The permission policy is allow-all.

The user answered round 1 in one message: "1 ok, but scaffolder registration should
continue to work, 2 a + c, 3 backend should block all except scaffolder runs, 4 a, 5 keep
examples for now, the repo owns should be added and the owner should be fixed".

## Q1: What counts as "by hand"? Is a config edit for each new source acceptable, or must a new repo appear with no edit at all?

Recommended: a config edit is fine; only runtime registration goes.

**Answer:** "ok, but scaffolder registration should continue to work".

Resolved: terms **Declared location**, **Runtime registration** and **Scaffolder
registration** (see `context/glossary.md`). Scaffolder registration stays.

## Q2: How do entities get in? (a) declared locations, (b) GitHub discovery, (c) scaffolder registers what it creates, (d) a mix

Recommended: (a).

**Answer:** "a + c". Declared locations plus scaffolder registration. No GitHub discovery.

## Q3: Must the backend refuse too? (a) hide the UI only, (b) `catalog.readonly: true`, (c) a custom permission policy

Recommended: (b).

**Answer:** "backend should block all except scaffolder runs".

Resolved: the backend refuses. (b) is ruled out because it would also refuse the
scaffolder's `catalog:register`. The mechanism is asked in round 2.

## Q4: The registration UI: (a) remove `@backstage/plugin-catalog-import`, (b) disable its page in config, (c) leave it

Recommended: (a).

**Answer:** "a".

## Q5: Existing example data: (a) keep all, (b) delete example entities, load the repo's own `catalog-info.yaml`, replace the example org, (c) delete everything

Recommended: (b).

**Answer:** "keep examples for now, the repo owns should be added and the owner should be
fixed".

Read as: keep all examples; also declare the repo's own `catalog-info.yaml` and fix its
unresolvable owner. The new owner is asked in round 2.

## Facts gathered before round 2

- The catalog backend authorizes location create with `catalog.location.create`.
- A call made by a backend plugin for a user reaches the catalog as a user principal with
  `actor` set to that plugin. The catalog's permission check issues a new token to the
  permission backend, so by inference a permission policy sees the catalog, not the
  original caller, and cannot tell a scaffolder run apart.
- Service principals are decided from their access restrictions and never reach the
  permission policy.

The user answered round 2 in one message: "6 - let's remove scaffolder requirement for now
and make catalog read only. 7 - yes, 8 - a, 9 - b, 10 ok".

## Q6: How to let only the scaffolder through? (a) permission policy plus a custom scaffolder action, (b) override the catalog's permissions service

Recommended: (a).

**Answer:** "let's remove scaffolder requirement for now and make catalog read only".

Resolved: `catalog.readonly: true`. This replaces the scaffolder parts of Q1, Q2 and Q3:
declared locations are the only way in, and scaffolder registration is dropped for now.

## Q7: Should the backend also refuse unregistering a location, deleting an entity, or refreshing?

Recommended: no.

**Answer:** "yes".

Open: read-only mode refuses unregistering a location but not deleting an entity or
refreshing. Confirmed in round 3.

## Q8: Scaffolder registrations vanish on restart. (a) accept that, (b) keep the SQLite database on disk

Recommended: (b).

**Answer:** "a". The database stays in memory. Moot after Q6.

## Q9: Owner of the repo's `catalog-info.yaml`: (a) a new `dmitrycodes` User, (b) the existing example `guests` group

Recommended: (a).

**Answer:** "b". The owner is the `guests` group.

## Q10: Leave `app-config.production.yaml` alone, as out of scope?

Recommended: leave it.

**Answer:** "ok".

The user answered round 3 in one message: "11 a, 12 b, 13 a".

## Q11: Confirming Q7. (a) read-only mode is enough: unregister refused, delete and refresh still work, (b) also refuse delete and refresh with a custom permission policy

Recommended: (a).

**Answer:** "a".

## Q12: The example template ends with `catalog:register`, which will be refused after the GitHub repo is created. (a) remove the register step, (b) keep it unchanged and accept the failure, (c) stop declaring the template

Recommended: (a).

**Answer:** "b". The template is not changed. A run publishes the repository, then fails
at the register step, and the notification step is skipped.

## Q13: "Unregister entity" stays in the entity page menu but cannot unregister. (a) disable the menu item, (b) leave it

Recommended: (a).

**Answer:** "a".

## Q14 (asked by the user): Can `register-entity` and `unregister-entity` be excluded from MCP easily via configuration?

**Answer given:** Yes, with `backend.actions.filter.exclude`, matching the action ids
`catalog:register-entity` and `catalog:unregister-entity`. The MCP server lists and
resolves tools from the filtered list, so excluded actions are neither advertised nor
callable by name through MCP. Whether to add it to the plan is open.

**Answer:** "yes, include it and create the spec". The filter is part of the plan, and the
shared understanding is confirmed.
