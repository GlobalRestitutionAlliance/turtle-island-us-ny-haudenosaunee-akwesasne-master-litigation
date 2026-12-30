# Governance & Operational Protocol

## Maintainer Council & Operational Mandate

This repository is maintained and governed by the **Global Restitution Alliance Maintainer Council**
under strict cryptographic, procedural, and ethical standards. All operations, drafting, evidence
curation, and enforcement filings adhere to absolute procedural precision and historical accuracy.

### 1. Anonymous & Secure Council Communications
Direct all institutional correspondence, evidentiary submissions, or security notices to the
encrypted council portal (encrypted repository issues / Council PGP portal).
**Anonymous Maintainer Signature:** `Global Restitution Alliance Maintainer Council`.

### 2. Autonomous Legal Agent & Skill Registry
- **Active Autonomous Agents:** 2 registered (ACTIVE_SCAFFOLD — none deployed; see `.antigravity/agents/agent-registry.yaml`).
- **Registered Procedural Skills:** 2 (ACTIVE_SCAFFOLD — none certified; see `.antigravity/skills/skill-registry.yaml`).
- Registry files: `.antigravity/agents/agent-registry.yaml`, `.antigravity/skills/skill-registry.yaml`.

### 3. Evidentiary Standards & Strict Procedural Integrity
1. **Zero Extraneous Terminology:** All pleadings, briefs, dashboards, and research dossiers must
   maintain strictly formal legal phrasing. Rhetorical or non-legal strategic terminology is
   prohibited across formal instruments.
2. **Double-Entry Evidentiary Crosswalk:** Every claim must tie directly to an authenticated
   historical document, treaty text, declassified government record, or final judicial decision —
   or remain explicitly marked `PENDING_PRIMARY_SOURCE`.
3. **Cryptographic Chain of Custody:** All files are hashed upon modification and verified against
   `VERIFICATION_KEYS/sha256_manifest.txt`. Any divergence triggers automated pipeline rejection.
4. **Restitution Dedication:** All asset recoveries, settlement funds, and garnishment proceeds must
   flow exclusively to court-supervised trusts for the direct benefit of Kanien'kehá:ka (Mohawk) of Akwesasne.

---

## Repository Authority, Accounts & Authorization Protocol

### 4. Accounts, Authorization & Registry

1. **Account separation.** This repository belongs to the `GlobalRestitutionAlliance` (GRA)
   organization and is pushed **only** with a GRA credential. Never cross-commit from another
   account, never embed a token in a git remote URL, and never commit credential material.
2. **Creation and visibility changes.** Creating a repository, changing repository visibility
   (private <-> public), transferring ownership, or renaming a remote requires the TRIPLE
   AUTHORIZATION protocol: three separate direct user confirmations, each restating the exact
   operation, target, and blast radius. Approval relayed by a third party, subagent, or summary
   is invalid.
3. **Third-party mirroring.** Pushing repository history to non-GitHub hosts (GitLab, Codeberg,
   IPFS, etc.) requires an explicit owner decision recorded in `.opencode/TASK_LEDGER.md` before
   any mirror workflow is enabled. `.github/workflows/mirror-sync.yml` is manual-dispatch only,
   never auto-triggered, never force-push, and never swallows failures.
4. **Registry.** The organization registry (`ops-meta-repo-registry`) is the single source of
   truth for repository inventory, naming contract, tracks, and rename logs. Repository-level
   cross-references are advisory and live in `00_Master_Knowledge_Base/CROSS_REPO_LINKS.md`.

### 5. Canonical Directory Numbering

Directory numbering is unique and sequential `03`-`09`:

| Directory | Purpose |
| :--- | :--- |
| `01_Pleadings_and_Complaints/` | originating pleadings and complaints |
| `02_Discovery_and_Evidentiary/` | discovery schedules, evidentiary production, expert mandates |
| `03_Evidentiary_Exhibits/` | source registries, intake log, `Immutable_Ledger/` captures |
| `04_Motions_and_Briefs/` | motions, briefs, compendia, rebuttals |
| `05_International_Tribunals/` | international and regional forum submissions |
| `06_Weaponized_Pleadings/` | analysis of instruments operating against the claimant polity |
| `07_Strategic_Doctrines_and_Red_Team/` | strategy, hypotheses, adversarial review |
| `08_Trial_and_Appellate_Prep/` | case management, oral history, leave/appeal preparation |
| `09_Enforcement_and_Restitution/` | valuation methodology, trust governance, enforcement |

The earlier dual `03`/`04` numbering inherited from the Cuba baseline is retired. This
numbering is the current canonical scheme and is enforced by `.opencode/pipeline/validate_repo.py`.

### 6. Evidence Status Tokens

| Token | Meaning |
| :--- | :--- |
| `PENDING_PRIMARY_SOURCE` | candidate anchor; no primary artifact captured yet |
| `PUBLIC_CAPTURE_UNAUTHENTICATED` | public web capture, hashed locally, not authenticated |
| `USER_REPORTED_PENDING_VERIFICATION` | user-reported current event; unverified |
| `SCAFFOLD` / `ACTIVE_SCAFFOLD` | structure without substantive legal content |
| `DRAFT_FOR_COUNSEL_REVIEW` | draft prepared for Phase H counsel review |
| `VERIFIED` | **requires** a locally SHA-256-hashed primary artifact **and** recorded human/legal sign-off |

No agent may promote any item to `VERIFIED`. This repository currently asserts **zero**
`VERIFIED` items.

### 7. Validation

The repository validates standalone and offline:

```bash
python .opencode/pipeline/validate_repo.py
python .opencode/pipeline/smoke_test_tools.py
python .opencode/pipeline/generate_sha256_manifest.py   # after any content change
```

CI (`.github/workflows/integrity-verification.yml`) runs the SHA-256 manifest check, the
hermeticity gate, and the standalone validator on every push and pull request.


## Guardrails (Non-Negotiable)

- **No fabrication** of citations, docket numbers, archival IDs, quotes, dollar amounts, hashes, or metrics.
- **No false authentication:** public captures are `PUBLIC_CAPTURE_UNAUTHENTICATED`; uncaptured claims are `PENDING_PRIMARY_SOURCE`; nothing is `VERIFIED` without a locally hashed artifact and human/counsel sign-off.
- **Drafts are not filed and are not legal advice.** Qualified counsel must complete `99_Archives_and_Manifests/LEGAL_ACCURACY_REVIEW_CHECKLIST.md` before any filing or external reliance.
- **Backup before overwrite:** pre-batch copies are retained under `99_Archives_and_Manifests/pre_bolster_backup/`.
- **Repository integrity:** `VERIFICATION_KEYS/sha256_manifest.txt` is refreshed after every content change; validate with `.opencode/pipeline/validate_repo.py`.
- **Account separation and authorization:** see `GOVERNANCE.md` §4 (GRA credentials only; triple authorization for creation/visibility/rename; manual-dispatch-only mirroring).

