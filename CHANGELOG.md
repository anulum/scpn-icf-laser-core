<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN ICF Laser Core — CHANGELOG
-->

# Changelog

Each release adds its notes below this paragraph. The older entries were written
by hand.

<!-- towncrier release notes start -->

## [Unreleased]

### Added

- `SECURITY-INSIGHTS.yml`, an OpenSSF Security Insights 2.2.0 document of the
  reporting route, the owner, the licence, the linked policies, the security
  tools the workflows run and the release distribution points, and
  `MAINTAINERS.md` with the bus factor (one).
  `tests/test_security_insights.py` binds every fact the document states to
  the repository, and the surface table enrols the new file.
- The text and data mining reservation of the README is also in a root
  `NOTICE` file, with its REUSE sidecar, as in the group's other
  repositories.
- Supply-chain and CI hardening: every workflow job starts with the pinned
  egress-hardening step; the security audit scans every requirements lock
  with osv-scanner and runs the repository's own Semgrep rules
  (`.semgrep.yml`) in a digest-pinned container without network; pull
  requests get a dependency review. `tests/test_ci_hardening.py` keeps the
  arrangement in place.
- Lint hooks for YAML (yamllint), Markdown (markdownlint-cli2) and TOML
  (taplo), and a conventional-commit form check at commit-msg beside the
  trailer check.
- The Zenodo archive of release 0.1.0 in the README and the citation file:
  a DOI badge for the concept DOI `10.5281/zenodo.24910220`, a citation paragraph naming
  the concept and version DOIs, and both DOIs in `CITATION.cff` (`doi` holds
  the concept DOI, as in the group's other cores).
- The OpenSSF Scorecard badge, now that the Scorecard workflow publishes its
  result.

### Changed

- The brand marks are those of the owner's 2026-12-08 brand kit: their
  metadata is the shared house set (title, author, description, copyright
  and licence, and the kit's name) instead of the editing tool's entries;
  the image data is unchanged, and every digest pin follows the new bytes.
- The XMP sidecar of the README artwork (`docs/assets/repo_header.xmp`)
  drops one subject entry and the source digests of the private master
  illustration and emblem; it keeps the title, the description, the
  remaining subjects, the image digest, the type and the format.
- The generated header figures (`docs/assets/repo_header_*.png`) carry the
  house metadata set (title, author, description, copyright and licence, and
  a comment naming the collection and the repository) instead of the
  plotting library's name; the pixel data and every other chunk are
  unchanged. `docs/assets/generate_header.py` writes the same set and drops
  that name.
- The metadata of `docs/assets/repo_header.png` is the house set (title,
  author, description, copyright and licence, and a comment naming the
  collection and the repository) instead of the tool and provenance text it
  carried; the pixel data and every other chunk are unchanged.
- `VALIDATION.md` again shows the installed-wheel check's `--mode base|cad`
  argument exactly: the Markdown lint pass had widened it to `base | cad` while
  escaping the pipe for the table.
- Markdown and TOML files follow the new linters: table separator rows carry
  spaces; e-mail addresses are autolinked; the NOTICE title is a heading; pipes
  inside code in table cells are escaped, so those rows render as one cell;
  repeated `Changed` and `Fixed` lists within a release section are one list (no
  entry changed); TOML comments are aligned (`pyproject.toml`; the data are
  unchanged).

## [0.1.0] - 2026-12-06

### Fixed

- `build_device_cad` raises `CadUnavailableError` when the optional CAD
  back-end is missing, as documented; it previously re-raised it as
  `DeviceGeometryError`.

- Tier-G2 ring count raised from 32 to 39, the top of the regime where
  every count is exact on this family's bodies, with the tier-G1 anchor
  following it so both tiers share one resolution. The refusal test now
  asserts 40 rings, the back-end's first refusal and the step
  immediately above the default, instead of 48.
- Withdrawn from ADR 0006, `docs/DEVICE_3D_MODEL_CONTRACT.md` and
  `VALIDATION.md`: the statement that 32 rings is the ceiling, and the
  statement that the boundary sits where the shortest generating segment
  falls below about 5e-6 m. Neither was measured. No single length is
  constant where the refusals begin — the shortest generating segment
  there runs from 9.2e-5 m to 2.7e-4 m across radii — and where they
  begin is a function of the body's radius, the first refusal falling at
  34 rings for 1.0 mm and 58 for 5.0 mm.
- The ring-count behaviour restated from a scan of every count from 30
  to 75 rather than from its endpoints: counts to 39 are all exact, 40
  to 61 alternate with every even count refusing and every odd count
  exact, and 62 and above all refuse. An even count places exactly one
  profile sample on the equator and an odd count places none, which the
  record states as a measured correlation and not as a cause. The
  default stays at the top of the first regime. ADR 0006 carries a dated
  correction subsection recording both rounds of what was withdrawn.
- Measured percentages corrected where the ring count moved them: the
  vapour core sits at 0.56 of its deficit bound, and exceeds it by 13 %
  at the next tighter linear deflection.
- Withdrawn: the statement that 2e-7 m is the tightest linear deflection
  the bodies clear. It held only against the four-value ladder that was
  tested; 1.2e-7 m clears as well. The faceted volume deficit is now
  measured to be independent of the deflection — 1.502834e-4 across six
  values — so the threshold is exact at `deficit * r / 2` = 1.12938e-7 m,
  with 1.13e-7 m building and 1.12e-7 m refused. The declared 2e-7 m is
  restated as a margin over that threshold. Two new tests assert the
  independence and compute the threshold from the built model.

### Security

- `configuration_from_bytes` refuses duplicate JSON members and any document
  that is not byte-for-byte the canonical serialisation, as the
  diagnostic-plan and plan-envelope parsers already did; a duplicate member
  was resolved last-wins.
- All three public parsers report JSON nested deeper than the decoder can
  follow as their own error type; a `RecursionError` previously escaped
  them. Property and fuzz tests cover arbitrary bytes, single-byte
  mutations, field substitutions and overflowing number literals.

### Changed

- The README opens with the group's illustrated header image, described by
  `docs/assets/repo_header.xmp`, carries the Buy Me a Coffee badge beside
  GitHub Sponsors and closes with the PROTOSCIENCE, ANULUM and Fortis Studio
  logos. The owner's brand marks are in `docs/assets/brand/` under
  `LicenseRef-Owner-Supplied-Emblem`, each pinned by SHA-256 in
  `tests/test_brand_marks.py`. `docs/assets/generate_header.py` no longer
  writes `repo_header.png`.
- The development and audit tools move to ruff 0.17.6, mypy 2.4.1, pytest
  9.2.0, coverage 7.18.0, hypothesis 6.170.29, PyYAML 6.0.4, types-PyYAML
  6.0.12.20261206, reuse 6.3.0 and cyclonedx-bom 9.0.2, with every lock
  regenerated; the code-scanning, Scorecard and Go set-up actions and the
  reuse and typos hooks move to their newest releases, and the Scorecard
  workflow publishes its result.
- The test fixtures name the page of the filed review and lecture that
  prints every anchor. No value changes.

- The physical constants name their edition: the D-T specific energy is
  built from the masses of the neutral deuterium and tritium atoms (named
  as nuclear masses until now; a gram of fuel carries its electrons), the
  mass unit and the proton mass are CODATA 2018, and 17.6 MeV is the CODATA
  2022 Q-value at three figures; each offset is stated and test-bound. No
  value or output changes.

- `scpn_icf_laser_core.observability` is now a package with one module per
  responsibility — vocabulary, catalogue binding, frames, clocks, signals and
  channels, plan composition, record parsing — behind the unchanged public
  import path. The 34 public names, canonical plan bytes and refusal
  behaviour are unchanged.

- The documentation gate reads only files git would publish, so a
  git-ignored private tree is never link-checked (it failed the gate locally
  while passing in CI, where that tree is absent). Hooks without their own
  stage list run before a commit and before a push only; commit-msg runs the
  trailer guard alone.
- Local and hosted gates check the same cohorts: `make typecheck` now checks
  `src/` as CI does, `make test` measures `src/` as CI does, `conftest.py`
  joins the typed cohort everywhere, and `make validate` runs the workflow
  audit. A parity test binds the make targets and the preflight plan to the
  hosted workflows, and an enrollment test maps every tracked file to exactly
  one gated surface.

- Install every CI dependency from hash-locked requirement sets with
  `--require-hashes`: the development toolchain, the CAD extra, the audit
  and inventory tools, and the first-party kernel library by source-archive
  digest at the commit pinned in `pyproject.toml`. `make lock` regenerates
  the sets; the package itself installs with `--no-deps`. Toolchain, action
  and interpreter pins move to their newest releases.

- Studio portfolio descriptor schema ratified at version 1.1.0 after
  downstream review, before any consumer adoption (1.0.0 superseded
  unconsumed): canonical JSON Schema published in-repository with a strict
  unknown-field policy, explicit source repository, nullable lifecycle
  evidence pointer, nullable versioned control-intent reference, ratified
  capability item shape, and a machine-protection object (independent
  final-veto owner with availability `not_assessed`) replacing the former
  boolean flag.

### Added

- Installation and quick-start sections in the README; a test runs the
  example, compares its output with the README text, checks that every
  install command names the tag of the declared version and that the
  hash-locked install builds without build isolation after the build lock.
- Level-0 physics benchmark (`benchmarks/level0_physics.py`) after the
  ecosystem standard, with a committed local smoke artefact, and
  `docs/benchmarks.md` stating the computation contract of every kernel and
  the backend status (Python floor only; the native row is reported as
  unavailable). `benchmarks/` joins the strictly typed cohort in CI, Make,
  pre-commit and preflight.
- `tools/check_commit_trailers.py --audit-range REV_RANGE` checks the
  messages of existing commits read-only with the commit-msg rules; exit `2`
  when the range cannot be read.
- README badge block for the evidence this repository has earned: the CI,
  CodeQL, pre-commit, security-audit and docs workflows on `main`, the
  AGPL-3.0-or-later licence, the commercial licence route and GitHub
  Sponsors, bound by a contract test; unearned services stay forbidden.
- An installed-wheel job in the required CI gate: the wheel is built
  without build isolation from hash-locked `setuptools` and `wheel`
  (`requirements-build.txt`), installed into clean base and CAD environments
  and exercised from outside the checkout by `tools/installed_package_check.py`.
- Diagnostic-plan depth: per-channel signal inventories, frame
  transformations with a fixed kind-admissibility table and connectivity
  rule, and a clock topology partitioning the physical clocks into rooted
  domains with a star of relations to the reference root. Envelope
  `scpn.reactor-diagnostic-plan-envelope.v1` bumped to `1.2.0`; the
  fixture is regenerated from the public surface and re-pinned. All new
  members are declarations: no observation, phase, mapping, or control
  authority is created.
- Local gate parity with the wider ecosystem: the pre-commit chain now
  also runs REUSE licensing compliance and a typographical checker
  (`_typos.toml` carries the deliberate reactor vocabulary), and adds
  the upstream YAML, TOML, large-file and private-key guards. Licensing
  and spelling were previously verified only in hosted CI, so a broken
  REUSE annotation — including the aggregate annotation that covers the
  binary header images — could reach a push before being caught.
- Generated repository header artwork: `docs/assets/generate_header.py`
  renders three deterministic 1280x640 images from the repository's own
  domain surface (the direct-drive sphere used by the README, the three
  owned drive schemes, and the laser-plasma-instability gate).
- Modular hosted-workflow surface per the ecosystem workflow-modularity
  standard: `ci.yml` reduced to a coordinator with a stable fail-closed
  `gate` job, single-responsibility reusable workflows for static
  analysis/repository policy and for tests, a versioned machine-readable
  inventory (`.github/workflow-inventory.json`,
  `scpn.workflow-inventory.v1` `1.0.0`), and a fail-closed modularity
  guard (`tools/audit_workflows.py`) enforced locally (preflight gate,
  pre-commit hook) and in hosted CI. The duplicate documentation-links
  step was removed from the CI chain; `docs.yml` remains the single
  owner of documentation validation.

- Typed reference frames, clock synchronisation relations (synthetic
  bounds only; no correlation evidence claimed), and per-channel
  acquisition windows and element counts in the diagnostic model;
  hardened decoders (recursive exact-key, duplicate-member, and
  byte-canonical refusal in both codecs); envelope `1.1.0` adding
  `manifest_sha256` over the committed canonical `reactor-domain.json`
  (fixture regenerated; byte hash re-pinned in tests).

- Portable diagnostic-plan envelope
  (`src/scpn_icf_laser_core/plan_envelope.py`,
  `scpn.reactor-diagnostic-plan-envelope.v1` version `1.0.0`): a
  producer-owned, canonically serialised wrapper carrying project
  identity, exact owned configurations, capability and maturity,
  synthetic/review-only/non-actuating statements, both SPO registry
  pins, the inner plan's SHA-256, the producer revision, and fixed
  no-observation/no-control non-claims; strict parsers refuse unknown,
  duplicate, and non-finite members, and an immutable committed fixture
  exercises the exchange end to end.

- Diagnostic and clock semantics model
  (`src/scpn_icf_laser_core/observability.py`), the second implemented
  capability at `computational_prototype`: frozen clock, channel,
  deferral, and plan objects aligned fail-closed with the pinned SPO
  observability-profile catalogue (candidate applicability, carrier
  admissibility, exact class-fixed evidence vocabularies, clock-kind
  compatibility, Nyquist and event-timing bounds); cited advisory band
  and timing checks; canonical serialisation with SHA-256 digests and
  strict NaN-rejecting round-trip parsing (design record
  `docs/adr/0003-diagnostic-clock-semantics.md`).

- Device configuration model (`src/scpn_icf_laser_core/`), the first implemented
  capability at `computational_prototype`: validated frozen parameter
  objects with device-specific invariants and documented, cited
  consistency estimates; canonical serialisation with SHA-256 digests
  and strict NaN-rejecting round-trip parsing; a data-only pin to the
  SPO reactor registry; and the reactor-domain validator branch
  enforcing populated capability inventories with the ADR 0002
  evidence-maturity ceiling rule (design record
  `docs/adr/0002-device-configuration-model.md`).

- Architecture-only repository scaffold: governance, security, licensing,
  REUSE metadata, contribution and support policies, and citation metadata.
- Machine-readable domain manifest `reactor-domain.json` binding the project
  to SCPN Phase Orchestrator reactor registry `1.0.0`
  (configurations `laser_icf_direct_drive`,
  `laser_icf_fast_or_shock_ignition`, `laser_icf_indirect_drive`).
- Device-owned CONTROL adapter specification and threat model.
- Derived Studio portfolio descriptor (`not_federated`) and generated
  capability inventory (zero implemented capabilities).
- Validation tooling: domain-manifest validator, descriptor derivation and
  inventory generation with drift checks, and a fail-closed preflight
  orchestrator, each with statement- and branch-complete tests.
- Continuous-integration, code-scanning, security-audit, documentation,
  SBOM, pre-commit, and Scorecard workflow definitions (read-only
  permissions; no publication or deployment workflows).
