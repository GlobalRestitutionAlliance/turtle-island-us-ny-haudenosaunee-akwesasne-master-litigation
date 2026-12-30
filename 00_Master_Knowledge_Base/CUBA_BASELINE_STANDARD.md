# CUBA BASELINE STANDARD — Vendored Copy (permanent binding standard for GRA repositories)

> **PROVENANCE (vendored copy — pinned; do not edit in place)**
> - **Source standard:** `CUBA_BASELINE_STANDARD.md`, the organization-level standard maintained
>   alongside the source repository `GlobalRestitutionAlliance/latam-us-cu-cuba-master-litigation`.
> - **Source repository commit at pin time:** `70b6e65d296f84cbfe7ec2a10d376863cfa26049` (`main`).
> - **Fetch / pin date:** 2026-12-30.
> - **Fidelity note:** this is a hermetic re-vendoring. Workspace-root absolute paths, unavailable
>   sibling documents, and workspace-level builder scripts named in the source standard are
>   rewritten here as advisory notes pointing at `00_Master_Knowledge_Base/CROSS_REPO_LINKS.md`.
>   Directory numbering is updated to the current canonical scheme (§2). Substantive rules unchanged.
> - **Authority:** the source standard remains the normative text; this pinned copy is the
>   repository-local reference consumed by the validation tooling in `.opencode/pipeline/`.

**Status:** PERMANENT (directive dated 2026-12-28). Binding on **every session, LLM, agent,
and model** working in **every repository** of the organization (800+ repos and all future repos).
**Canonical exemplar:** the source repository `latam-us-cu-cuba-master-litigation`.
**Amendment:** only by direct user directive (see `GOVERNANCE.md` §4 in this repository and the
organization authority protocol). Agents may not relax, reinterpret, or waive any provision of
this standard.

---

## 1. Scope & Force

This standard makes the Cuba repository's structure, pipeline, workflow, templates, and
strategies the **permanent floor** for every campaign repository in the organization:

- Every existing repo (800+) is measured against it; drift is remediated in batches, never by
  lowering the standard.
- Every new repo is built from it (the organization's region-agnostic candidate-repo builder is
  workspace-level and advisory only: see `00_Master_Knowledge_Base/CROSS_REPO_LINKS.md`).
- Every session/agent/model inherits it through this repository's `GOVERNANCE.md`, the vendored
  copy of this standard, and the phased pipeline in §6.

## 2. Canonical Repository Structure (non-negotiable skeleton)

```
<repo-root>/
├── .antigravity/{agents,datasets,knowledge/vector-index,rules,skills,templates,tools,workflows}
├── .github/{CODEOWNERS, ISSUE_TEMPLATE/, PULL_REQUEST_TEMPLATE.md,
│            workflows/integrity-verification.yml, workflows/mirror-sync.yml}
├── .opencode/{README.md, TASK_LEDGER.md, pipeline/}   # repo-local hermetic validation tooling
├── 00_Master_Knowledge_Base/     # crosswalks, dashboards, dossiers, timeline, actor matrix,
│                                 # RESEARCH_PROTOCOL.md, CUBA_BASELINE_STANDARD.md,
│                                 # CROSS_REPO_LINKS.md, source registries
├── 01_Pleadings_and_Complaints/
├── 02_Discovery_and_Evidentiary/
├── 03_Evidentiary_Exhibits/      # PRIMARY_PUBLIC_SOURCES.csv, EVIDENCE_INTAKE_LOG.md, Immutable_Ledger/
├── 04_Motions_and_Briefs/
├── 05_International_Tribunals/
├── 06_Weaponized_Pleadings/
├── 07_Strategic_Doctrines_and_Red_Team/
├── 08_Trial_and_Appellate_Prep/
├── 09_Enforcement_and_Restitution/
├── 99_Archives_and_Manifests/    # LEGAL_ACCURACY_REVIEW_CHECKLIST.md, pre_bolster_backup/, filing index
├── VERIFICATION_KEYS/sha256_manifest.txt
├── README.md  MANIFESTO.md  GOVERNANCE.md  CONTRIBUTING.md  SECURITY.md  LICENSE.md
├── Master_Armory_Manifest.md  Expansion_and_Audit_Log.md  Master_Chain_of_Custody_Log.md
└── .gitignore  .gitattributes   # strict LF; binaries declared
```

**Numbering note:** the earlier dual `03`/`04` numbering (`03_Evidentiary_Exhibits` together with
`03_Motions_and_Briefs`, and `04_International_Tribunals` together with `04_Weaponized_Pleadings`)
is retired. Numbering is unique and sequential `03`–`09` as shown above.

Root-doc suite and CI templates are reproduced from the Cuba baseline by the organization's
region-agnostic builder (advisory; `CROSS_REPO_LINKS.md`), with documented adaptations for each
campaign: generic copyright year and parties in `LICENSE`, a registry `Track:` token, a remote
line populated from the registry once the remote exists (no "planned remote" hedging for
existing repos), and a manual-dispatch-only mirror workflow per §8. No repo may omit or rename a
canonical path.

## 3. Naming Contract

Governed by the organization Naming Contract v2 (advisory cross-repo reference:
`00_Master_Knowledge_Base/CROSS_REPO_LINKS.md`; the registry is the single source of truth for
the inventory):

```
[<track>-]<continent>-<offending-nation ISO2>-<victim-location (self-identified)>-master-litigation
```

lowercase kebab-case, `master-litigation` terminal token, master repos carry no event segment.
Per-offender pattern (West Papua precedent) for multi-state nations. The registry is the single
source of truth for the inventory; every new repo is registered there **upon GitHub creation** —
which itself requires the TRIPLE AUTHORIZATION protocol (§8). Local scaffolds that do not yet
exist on GitHub are NEVER pre-registered in the inventory.
Canada grammar: `turtle-island-ca-<province>-<nation>-master-litigation`. Deviations (for
example a combined two-province slot such as `on-qc`) must be logged as documented deviations in
the registry rename log and in `00_Master_Knowledge_Base/CROSS_REPO_LINKS.md`.

## 4. Evidentiary Doctrine (hard rules — no exceptions)

1. **No fabrication.** Never invent citations, docket numbers, archival IDs, quotes, dollar
   amounts, vector counts, agent/skill counts, or authenticated-evidence claims. Metrics in
   READMEs/manifests must reflect real artifacts only.
2. **Hash everything.** Every artifact gets SHA-256 (FIPS 180-4); `VERIFICATION_KEYS/sha256_manifest.txt`
   refreshed after every content change; captures carry sidecar metadata (URL, final URL, status,
   content-type, bytes, captured_at, custodian, headers).
3. **Status discipline.** Web captures default to `PUBLIC_CAPTURE_UNAUTHENTICATED`; scaffolds to
   `SCAFFOLD`; uncited claims to `PENDING_PRIMARY_SOURCE`; user-supplied current events to
   `USER_REPORTED_PENDING_VERIFICATION`. Nothing is `VERIFIED`/`AUTHENTICATED` without a local
   hashed artifact **and** human/counsel sign-off.
4. **Backup before overwrite** (`99_Archives_and_Manifests/pre_bolster_backup/`).
5. **Honest gaps.** Missing records become explicit research leads / failed-capture worklists —
   never papered over.
6. **Formal register.** Pleadings, briefs, dashboards, dossiers use strictly formal legal
   phrasing; rhetorical or extra-legal strategic terminology is prohibited in formal instruments.

## 5. Research Thoroughness Doctrine (binding; Cuba exemplar)

**Exemplar: the Kennedy–Lansky–Onassis vector cluster** in the Cuba exemplar
(`00_Master_Knowledge_Base/Master_Chronological_Vector_Timeline.{md,csv}` +
`Master_Actor_Node_Matrix.{yaml,_Dashboard.md}`; vectors 1806–1813 and linked nodes):
a single actor cluster traced across eras — 1932 consortium, 1948 strategic relationships,
1950 financial-network nexus, 1957 monopoly decrees, 1963/1968 assassination-evidence
frameworks, family-political correlations — each event year-placed, era-tagged, categorized,
date-ranged, and bidirectionally cross-linked to every related vector, with per-entity
occurrence counts, temporal spans, and match tiers.

Every repo must apply:
1. **Full-continuum sweep** — treat the entire historical continuum (200+ years where the record
   supports it) as ONE evidentiary field: antecedents, event window, aftermath, modern successors.
2. **Sequential AND correlating events** — master chronology (year-ordered) plus correlation graph
   (cross-era connections). Every located event is *potential* evidence until affirmatively excluded
   **with logged rationale**; silence is not exclusion.
3. **Multi-era actor wiring** — trace each cluster across every era it touches; bidirectional
   `linked_vectors` to all related nodes.
4. **Actor-node completeness** — every implicated individual/institution/agency/corporation/bank/
   government/intermediary/successor; roles and interests; follow-the-money (origins, flows,
   instruments, holdings, custody); motive & quid-pro-quo; explicit beneficiary analysis.
   (This is the organization Vector/Node Construction Doctrine; it is one doctrine.)
5. **Source-family diversity** — corroborate across government archives, declassified records,
   judicial dockets, press archives, parliamentary records, UN/NGO documentation, oral histories.
   Single-family claims stay `PENDING` until corroborated or hashed.
6. **Timeline regeneration** — after any corpus change, regenerate timeline + actor matrix so no
   node falls out of scope; the traceable node set must increase, never decrease.
7. **Required artifacts per repo** (Phases D+): `Master_Chronological_Vector_Timeline.{md,csv}`,
   `Master_Actor_Node_Matrix.{yaml,md}`, `RESEARCH_PROTOCOL.md`, intake log + immutable ledger.

## 6. Pipeline (Phases A–I)

A structural baseline → B README/manifest uplift → C deep scaffold → D `.antigravity` depth →
E filing-grade scaffolds & review gates → F evidence harvest (provenance sidecars) →
G citation population (review-gated) → H legal validation (human/counsel required) →
I filing packages & CI. New repos are built with the organization's region-agnostic builder
(workspace-level, advisory; `CROSS_REPO_LINKS.md`) and tracked in `.opencode/TASK_LEDGER.md`
batches.

## 7. Verification Gates (mandatory before any conclusion)

- Structure check (all canonical dirs/files present) + SHA-256 manifest parity = 0 drift
  (enforced by `.opencode/pipeline/validate_repo.py`).
- Lint/typecheck/tests where applicable; adversarial review gate for multi-file changes.
- Phase H counsel sign-off before any filing-ready or externally-legally-reliable claim.
- Post-expansion audit gate: field gaps, hash mismatches, duplicate IDs, schema uniformity.

## 8. Governance, Accounts & Hygiene

- GRA repos pushed **only** with `GlobalRestitutionAlliance` credentials; never mix accounts;
  never embed tokens in remote URLs; never commit the credentials registry.
- Public-repo creation and visibility changes require the TRIPLE AUTHORIZATION protocol
  (3 separate direct user confirmations) per the organization authority protocol, restated in
  `GOVERNANCE.md` §4 of this repository.
- **Third-party mirroring gate:** pushing repo history to non-GitHub hosts (GitLab, Codeberg,
  IPFS, etc.) requires an explicit owner decision recorded in `.opencode/TASK_LEDGER.md` before
  any mirror workflow is enabled. Scaffolded `mirror-sync.yml` files are manual-dispatch-only,
  never auto-triggered, never force-push, and never swallow failures.
- Default branch `main`; strict LF.

---

*This standard is permanent. It applies identically to the Cuba exemplar itself, the 800+
existing repos, and every future repository. Where an existing repo has not yet been uplifted
to this standard, that is remediation debt to be repaid in tracked batches — the standard does
not bend to the debt.*
