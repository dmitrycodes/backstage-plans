# backstage-plans

Plans for [`dmitrycodes/backstage`](https://github.com/dmitrycodes/backstage), written and
reviewed before any code. A personal project.

Based on the [`giantswarm/spec-driven-development`](https://github.com/giantswarm/spec-driven-development)
template, with its history kept.

## What a plan is

One directory per plan, reviewed as one pull request:

- **`SPEC.md`**: the source of truth the implementing agent works from
- **`index.html`**: the page reviewers read, rendered from the spec
- dated artifacts: grilling logs, research, security reviews, ground-truth reports, contrarian
  verdicts

A plan is approved when its pull request is merged to `main`.

See [`example-plan/`](./example-plan) for a complete one. It comes from the template and is
fictional.

## The workflow

```
/plan  →  /grill-me  →  /to-spec  →  /security-review  →  /ground-truth  +  /contrarian  →  /to-website  →  (/to-issues)
```

| Step | What it does |
|---|---|
| `/plan` | Runs the whole pipeline from a seed (an issue, an idea, a file) |
| `/grill-me` | Interviews you about every decision, logs each answer, keeps the glossary sharp |
| `/to-spec` | Turns the interview into `SPEC.md`, including the test gate |
| `/security-review` | Threat-models the spec and verifies the controls it relies on: PASS, MITIGATE or BLOCK. Always runs |
| `/ground-truth` | Checks every claim about existing code and facts against the real source |
| `/contrarian` | Tries to kill the plan: BUILD, SIMPLIFY or KILL. Anything but BUILD goes back to grilling |
| `/to-website` | Renders `index.html` for reviewers |
| `/to-issues` | Optional: splits the plan into GitHub issues |

**When to plan:** if a change contains a decision someone could disagree with, it gets a
plan. Bumps and obvious fixes don't.

## Credits and licence

The workflow and skills come from the template. `grill-me`, `to-spec`, `to-issues` and
`research` are customized copies from [Matt Pocock's skills](https://github.com/mattpocock/skills);
see [`.agents/skills/UPSTREAM.md`](./.agents/skills/UPSTREAM.md). See [LICENSE](./LICENSE)
and [THIRD-PARTY-NOTICES.md](./THIRD-PARTY-NOTICES.md).
