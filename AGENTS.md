# AGENTS.md — Floorspec (the standard)

Instructions for coding agents working in this repository. Humans: start at [README.md](README.md)
and [CONTRIBUTING.md](CONTRIBUTING.md).

## What this is

- Floorspec is an open standard for describing houses as code: normative Markdown specifications
  (Core, Ops, Rules), hand-written JSON Schemas (2020-12), a conformance suite, an extension
  registry, rule packs and starter libraries. Status: **0.x Draft**.
- Tooling: TypeScript run with `tsx` on Node (checks, generators, gates) and an independent
  **oracle** in Python 3.13, standard library only (`tools/oracle/`), that computes every expected
  output of the suite.
- Not a monorepo (`pnpm-workspace.yaml` has `packages: []`). The reference implementation (the
  engine and app) is the sibling repo D3 Floorspec (`../d3-floorspec`), which generates its
  TypeScript types from `schema/`.
- Foreman project **FLR** (shared with D3 Floorspec). Commits and PRs cite tasks and decisions as
  `FLR-T-<n.n>`, `FLR-ADR-<nnn>`, `FLR-REQ-<nnn>`.

## Setup

Prerequisites (from `.nvmrc`, `package.json` and `.github/workflows/ci.yml`):
- Node `22.13.0` (`.nvmrc`; `engines` asks `>=22.13.0`, and `.npmrc` sets `engine-strict=true`)
- pnpm `10.34.5` (`packageManager`; `engines` asks `>=10`)
- Python `3.13` for the oracle (CI uses `actions/setup-python` with `3.13`); no Python packages

```sh
pnpm install --frozen-lockfile                              # 1. the only dependencies: ajv, tsx, typescript, @types/node
pnpm typecheck && pnpm test                                 # 2. verify the TypeScript tooling
pnpm check                                                  # 3. verify: statements + schema:check + coverage
python3.13 -m unittest discover -s tools/oracle -p 'test_*.py'   # 4. verify the oracle
```

## Environment

No `.env`; nothing needs secrets. The tools read three optional variables:

| Variable | Read by | Purpose |
|---|---|---|
| `FLOORSPEC_PYTHON` | `tools/build-pack.ts` | interpreter for the oracle in `pnpm packs`; falls back to `python3.13`, then `python3` (CI sets `python`) |
| `REGISTRY_BASE` | `tools/registry-gates.ts` | base commit for the lifecycle diff (same as `--base`); CI sets the PR's base SHA |
| `REGISTRY_LABELS` | `tools/registry-gates.ts` | comma-separated PR labels (same as `--labels`); CI sets them from the PR |

## Commands

Exactly as CI runs them (`.github/workflows/ci.yml`, `registry.yml`). CI writes `python`; locally
the docs use `python3.13`.

```sh
# TypeScript tooling
pnpm typecheck                     # tsc --noEmit over tools/ and conformance/
pnpm test                          # tsx --test tools/*.test.ts
pnpm exec tsx --test tools/statements.test.ts   # one test file (same runner as `pnpm test`)

# The standard's gates (job: spec)
pnpm statements                    # extract and check every {#FS-…} tag; writes build/statements.json
pnpm schema:check                  # every schema compiles (ajv strict) and agrees with every suite
pnpm coverage                      # every MUST / MUST NOT of the current drafts and extensions has a test
pnpm library:check                 # FS_furniture starter library is what its generator writes
pnpm library:landscape:check       # FS_landscape starter sizes
pnpm library:outdoor:check         # FS_outdoor starter library
pnpm library:us:check              # US starter type library + every version's SHA256SUMS

# The oracle (job: oracle)
python3.13 -m unittest discover -s tools/oracle -p 'test_*.py'
python3.13 -m unittest discover -s tools/oracle -p 'test_energy.py'   # one oracle test file
python3.13 -m tools.oracle.regenerate          # recompute every expected output; exit 1 on any difference
python3.13 -m tools.oracle <test-dir> [--core 0.1|0.2|0.3|0.4]   # one test as the oracle computes it
python3.13 -m tools.oracle.author04            # rewrite a suite from its declarations (see Layout for all scripts)

# Rule packs (job: packs)
pnpm packs:check                   # build, lint, fixtures under the oracle, matrices; writes nothing
pnpm packs                         # the same, writing generated/ and the coverage matrices
pnpm lint:rules                    # the rule-text lint alone

# Registry (job: gates)
pnpm registry:check                                # every entry as it stands
pnpm registry:check --base <commit> [--labels a,b] # plus every change since <commit>
```

Generators that write files: `pnpm library`, `pnpm library:landscape`, `pnpm library:outdoor`,
`pnpm library:us`, `pnpm packs`, `pnpm coverage:matrix`, and the `tools.oracle.*author*` scripts.
There is no lint/format script and no build step; output goes to `build/` (gitignored).

## Definition of done

All four CI jobs pass — `spec`, `oracle`, `packs` (ci.yml) and `gates` (registry.yml):
- [ ] `pnpm typecheck`, `pnpm test`, `pnpm statements`, `pnpm schema:check`, `pnpm coverage`
- [ ] all four `pnpm library*:check` scripts
- [ ] oracle unit tests, `python3.13 -m tools.oracle.regenerate` with 0 differences
- [ ] every author script in ci.yml (`author`, `author02`–`04`, `ops_author`, `ops_author02`–`04`,
      `ext_author`, `rules_author`, `rules_author02`, `migrate_author`, `migrate_author04`) leaves
      `git status -- conformance` clean
- [ ] the published drafts are unchanged (see Rules)
- [ ] `pnpm packs:check` and `pnpm registry:check`
- [ ] every new or changed MUST has a conformance test; lengths are integers in 1/1280 mm; nothing
      says "compliant" (`.github/pull_request_template.md`)

## Layout

```text
spec/core, spec/ops, spec/rules   normative Markdown; every statement tagged {#FS-<SPEC>-<n.n.n> MUST}
schema/core|ops|rules/<draft>/    hand-written, normative JSON Schema 2020-12 (FLR-ADR-006); one dir per draft
schema/registry/0.1/              the registry entry schema (published, frozen)
conformance/core|ops|rules|migration/<draft>/   the suites; conformance/ext/<NAME>/<version>/ per extension
conformance/coverage.ts           the MUST-coverage gate (`pnpm coverage`): CI fails if any MUST lacks a test (FLR-ADR-009)
registry/<NAME>/                  extension proposals and FS_ extensions (FLR-ADR-007): extension.json, spec.md, <short>.schema.json, evidence/
registry/exceptions.json          owner-recorded exceptions to the lifecycle gates
rules/<pack>/                     rule packs, CC BY 4.0 data (FLR-ADR-011); rules/viewers.json the allowed citation hosts
library/us-starter/<version>/     US starter type library, one immutable directory per version
templates/*.floorspec.json        starter houses (Core 0.3 documents, also suite tests examples/004-006)
tools/*.ts                        checks, gates, generators; tools/schema.ts holds CURRENT_CORE/OPS/RULES
tools/oracle/                     the independent Python oracle; author*.py declare the suites;
                                  ext/ one module per official extension; ops/, rules/ appliers and evaluator
```

Current drafts: `tools/schema.ts` (`CURRENT_CORE`, `CURRENT_OPS`, `CURRENT_RULES`) is authoritative
— Core 0.4, Ops 0.4, Rules 0.2 at the time of writing.

**Never hand-edit (generated):**
- `conformance/**` test files — edit the declarations in `tools/oracle/*author*.py` and rerun the
  script (CI fails if the suite differs from what the scripts write). `expected.json` diagnostics
  are hand-written *in the author scripts*; `regenerate --write` never changes them.
- `registry/FS_furniture/library/`, `registry/FS_landscape/library.json`,
  `registry/FS_outdoor/library.json`, `library/us-starter/<version>/` — edit the tables in the
  matching `tools/*-library.ts` and run its `pnpm library…` script.
- `rules/<pack>/generated/`, `rules/COVERAGE.md`, `rules/coverage.json` — `pnpm packs`.
- `build/` — gate output, gitignored.

## Conventions

- Lengths are integers in base units of 1/1280 mm (FLR-ADR-004); one inch is 32,512. No floats in
  normative outputs. Canonical JSON form must be byte-identical across writers.
- Normative text uses RFC 2119 / 8174 keywords with a stable tag; never reuse a retired ID.
- New conformance tests go **at the end of their group** in the current author script
  (`author04.py`, `ops_author04.py`, `ext_author.py`, …) so existing directories keep their numbers.
- Expected outputs come from the oracle or by hand and are reviewed — never copied from an
  implementation. An invalid test breaks exactly one rule where it can.
- Prefer axis-aligned walls with even thicknesses (integer corners) unless testing rounding.
- An official `FS_` extension at Draft needs `spec.md`, a schema at a versioned `$id`, an oracle
  module in `tools/oracle/ext/`, and its suite declared in `tools/oracle/ext_author.py`
  (`.github/PULL_REQUEST_TEMPLATE/extension.md`).
- Commit/PR titles: `FLR-T-<n.n>: <what changed> — <summary>`; one PR per task (recent ones squash-merged, `(#n)` in the title), with a
  short branch name (`fs-energy`, `flr-12.36-gable-on-wall`). Bodies say what each spec/schema/suite
  gained, statement counts, mandatory statements covered, and "0 differences from the oracle".
- Use `.github/pull_request_template.md`; for registry changes, `?template=extension.md`.
- No time estimates anywhere.

## Rules / never do

- **Never change a published draft.** CI diffs these against the commits that published them:
  `schema/core/0.1` + `conformance/core/0.1` (e687d44); `schema/ops/0.1` + `conformance/ops/0.1`
  (3bf4f35); Core 0.2, Ops 0.2, `schema/registry/0.1` (6f9bc07); Core 0.3, `conformance/migration/0.3`,
  Ops 0.3, Rules 0.1 (8a99d02). Changes go into the current draft.
- **Never change a published library version** under `library/us-starter/<version>/`: a change is a
  new version directory.
- **Rule packs:** never copy code text, tables or figures (ICC, NFPA, IAPMO, ANSI, any publisher);
  never scrape or automate against a code publisher's viewer; cite code, edition, section and a
  viewer link. Read [rules/CONTRIBUTING.md](rules/CONTRIBUTING.md) before touching `rules/`.
- **Findings never say "compliant"** (or pass/satisfies/conforms/approved/guaranteed): Floorspec
  findings are advisory.
- Stay 0.x Draft until the 1.0 criteria are met (FLR-ADR-017); no compatibility promise until 1.0.
- **Registry:** one extension and one lifecycle step per PR (Proposal → Draft → Release Candidate →
  Ratified); never move a version back or remove an entry. Only a maintainer (`registry/` owner in
  `.github/CODEOWNERS`) adds the `registry-maintainer` label or edits `registry/exceptions.json`.
  The oracle is never evidence for a Release Candidate.
- Do not adjust the suite to match an implementation; fix the implementation (in D3 Floorspec).
- This repo is public and CI uses GitHub-hosted runners only; actions are pinned to commit SHAs —
  keep them pinned.
- Do not add dependencies casually: `pnpm-workspace.yaml` refuses packages published in the last
  seven days (`minimumReleaseAge`), provenance downgrades and exotic transitive sources; only
  `esbuild` may run install scripts.

## Gotchas

- `pnpm install` fails on Node older than 22.13.0 (`engine-strict=true`).
- `pnpm packs` / `packs:check` need the oracle's Python: set `FLOORSPEC_PYTHON` if `python3.13` is
  not on PATH; `--skip-fixtures` builds without it.
- The published-drafts check (`git diff <commit> -- …`) and the registry gates need full git history
  (CI checks out with `fetch-depth: 0`); a shallow clone fails them.
- The oracle modules run as packages from the repo root: `python3.13 -m tools.oracle…`, not
  `python3.13 tools/oracle/….py`.
- An author script fails if the oracle disagrees with a hand-written diagnostic — resolve the
  disagreement; do not delete the expectation.
- Templates are byte-for-byte inputs of Core 0.3 `examples/004-006`: after editing one, run
  `python3.13 -m tools.oracle.author03` (see [templates/README.md](templates/README.md)).
- Some READMEs lag the current drafts (e.g. `conformance/ops/README.md` still calls Ops 0.2 current);
  trust `tools/schema.ts` and `ci.yml`.

## Related

- Foreman project **FLR** — tasks `FLR-T-*`, decisions `FLR-ADR-*`, requirements `FLR-REQ-*`.
- D3 Floorspec (`../d3-floorspec`) — the reference implementation; its registry evidence comes from
  its public CI runs.
- Deeper docs: [conformance/README.md](conformance/README.md), [registry/README.md](registry/README.md),
  [rules/README.md](rules/README.md), [schema/core/README.md](schema/core/README.md),
  [spec/core/README.md](spec/core/README.md).
