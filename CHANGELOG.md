# Changelog

Tracks changes to skills and — importantly — to the encoded standards in
`_standards/`. Standards drift over time (framework versions, guidance updates);
this is the record of what changed and when, which feeds the assurance trail.

## [Unreleased]

### Added
- **`detail-tickets` skill** — atomic skill that produces developer-ready tickets from a
  Technical Design (supplemented by any additional sources). Focuses on contracts and
  observable behaviour (not implementation steps); self-review via subagent before presenting.

### Changed
- **GDS fork — re-applied the GDS layer.** Replaced the genericised `engineering-way` (ENG-*)
  engineering standard with the **GDS Way** (`_standards/gds-way/`, GDSW-* controls, grounded in
  gds-way.cabinet-office.gov.uk), restored the GOV.UK Service Standard examples in
  `project-standards-template`, and rebranded to **GDS AI Superpowers** (Pages URL →
  `govuk-one-login.github.io/gds-ai-superpowers`). This is a fork of
  `DeloitteDigitalUK/assured-engineering-superpowers` (MIT; upstream copyright preserved in `LICENSE`).
- **Flattened the skill layout** from `skills/atomic|composite/<name>/` to a single-level
  `skills/<name>/`, to match the Claude Code plugin-marketplace layout that external skill
  installers (e.g. the `@ai-agent-manager/cli` agent-manager) discover. The atomic-vs-composite
  distinction now lives in each SKILL.md's new `kind:` frontmatter field (and INDEX.md grouping),
  not in folders. Skills' shared-file references changed from `../../_standards|_templates/...` to
  `../_standards|_templates/...` accordingly; cross-skill references from `../../atomic|composite/<name>/`
  to `../<name>/`. `install.sh` (resolve-check + composite drift guard now keyed off `kind: composite`),
  CLAUDE.md, `docs/authoring.md`, `docs/flows.md`, and `skills/INDEX.md` updated to match. No skill
  behaviour changed — this is a structural/distribution change. Every relative reference re-verified
  to resolve (link-check: 91/91).

### Added
- **agent-manager bundle distribution.** `scripts/build-bundle.sh` generates a publishable
  bundle (`dist/agents/index.json` + `dist/agents/<version>/bundle.zip` + sha256) from the
  skills tree, installable via the `@ai-agent-manager/cli` CLI
  (`npx @ai-agent-manager/cli@latest <bundle-url>`). The bundle copies the whole tree intact so
  `../_standards`/`../_templates` references resolve once a skill is symlinked from the CLI's
  cache. Verified end-to-end against the real CLI (v0.16.0): all 22 skills discovered, installed
  as symlinks, references resolve. Documented in `docs/onboarding-prompt.md` (interactive +
  headless), alongside the existing clone + `install.sh` developer path. `dist/` is gitignored
  (generated artifact). Windows is unsupported on this path (symlink-only; copy fallback orphans
  the shared trees).
- **GitHub Pages publishing + commit-driven releases.**
  `.github/workflows/publish-bundle.yml` releases on merge to `main`: it derives the next
  semantic version from the Conventional Commits since the last tag (`scripts/next-version.sh`),
  bumps `VERSION`, rolls this changelog, tags `vX.Y.Z`, and publishes the bundle to the
  `gh-pages` branch, served at `https://govuk-one-login.github.io/gds-ai-superpowers`. The reviewed PR
  merge is the human approval — no manual bump or tag. Versions accumulate (the workflow seeds
  from the already-published branch and regenerates the index across all of them), so pinned
  `bundle-version:` installs keep working. No third-party actions; integrity `.sha256` is served
  and verified. The type→bump policy is documented in `COMMIT_STANDARD.md`; `next-version.sh` is
  unit-tested and the release flow verified locally across versions.
- **Library versioning.** A top-level `VERSION` file (semver, starting at `0.1.0`) records the
  current release; it is maintained automatically by the release workflow. `build-bundle.sh`
  orders the index with a semver-aware sort so `0.10.0` ranks above `0.9.0` (the CLI treats the
  last index entry as "latest").
- Initial release of GDS AI Superpowers — a skill library for Claude Code.
- Four lifecycle composites: `produce-tech-design` (architect), `prepare-stories` (product),
  `plan-and-implement` (dev), `assure-quality` (QA).
- 17 atomic skills covering architecture, breakdown, implementation, and QA phases.
- Four `_standards/` domains: security (OWASP Top 10:2025 / MASVS v2 / NCSC),
  accessibility (WCAG 2.2 AA + iOS/Android lenses), GDS Way (GDSW-* house IDs),
  and platform (PLAT-* house IDs).
- Risk-tiering in `produce-tech-design` (threat-model and cross-model-review gated on
  accepted human decision).
- Three code-level review lenses in `plan-and-implement`: general (review-code), security
  (review-security), accessibility (review-accessibility), all risk-tiered.
- Deep-tier standard files for on-demand control depth (security ×17, GDS Way ×3,
  accessibility ×5).
