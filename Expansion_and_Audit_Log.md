# Expansion and Audit Log: Haudenosaunee / Akwesasne — United States border

## Inception (2026-12-28)
- **Repository created from candidate batch 2026-12-28** under Naming Contract v2
  (`ops-meta-repo-registry`): `turtle-island-us-ny-haudenosaunee-akwesasne-master-litigation`.
- **Local workspace:** `US TURTLE ISLAND NATIVES / turtle-island-us-ny-haudenosaunee-akwesasne-master-litigation`.
- **Template baseline:** `latam-us-cu-cuba-master-litigation` (Cuba quality bar),
  per `WORKFLOW_REPLICATION_PLAYBOOK.md` Phases A-C.
- **Scale model:** West Papua per-offender pattern (one repo per offending nation;
  cross-repo dimension links in dossier).
- **Guardrails:** No fabricated citations/IDs/amounts. All anchors `PENDING_PRIMARY_SOURCE`;
  user-reported 2026 developments `USER_REPORTED_PENDING_VERIFICATION`.
- **Next:** Phase D (.antigravity depth), Phase F (evidence harvest), Phase G (citation
  population, review-gated), Phase H (counsel review), Phase I (filing packages + CI).

## 2026-12-30 — Homogenization Batch 2: Hermetic Scaffolding (G01–G05)

- **Actor:** opencode (DeepSeek V4.1 Flash) — GRA Repo Homogenization + Hermeticity Correction Work Order
- **Backup:** pre-edit copies retained under `99_Archives_and_Manifests/pre_bolster_backup/2026-12-30_homogenization/`.
- **Files added:** `00_Master_Knowledge_Base/CUBA_BASELINE_STANDARD.md` (pinned vendored copy; provenance: source repository `latam-us-cu-cuba-master-litigation` at commit `70b6e65d296f84cbfe7ec2a10d376863cfa26049`, fetch/pin date 2026-12-30), `00_Master_Knowledge_Base/CROSS_REPO_LINKS.md` (advisory cross-repo metadata + scope boundary), `06_Weaponized_Pleadings/README.md` (seed, all entries `PENDING_PRIMARY_SOURCE`), `.opencode/README.md`, `.opencode/TASK_LEDGER.md`, `.opencode/pipeline/generate_sha256_manifest.py`, `.opencode/pipeline/validate_repo.py`, `.opencode/pipeline/smoke_test_tools.py`.
- **Files modified:** `.github/CODEOWNERS` (renumbered canonical paths `03`–`09`), `.github/workflows/integrity-verification.yml` (hermeticity gate, standalone repository validator, tool smoke test), `.github/workflows/mirror-sync.yml` (comment points at the repository-local vendored standard), `GOVERNANCE.md` (§4 accounts/authorization/registry, §5 canonical numbering `03`–`09`, §6 evidence status tokens, §7 standalone validation), `00_Master_Knowledge_Base/RESEARCH_PROTOCOL.md` (workspace-root reference replaced); retired directory shorthand tokens replaced and compiled caches removed.
- **Rationale:** G02 (vendor pinned standard; remove workshop-root references), G03 (repo-local `.opencode/` pipeline tooling), G04 (`06_Weaponized_Pleadings` seed directory), G08 (renumbered directory references).
- **Validation:** `python .opencode/pipeline/validate_repo.py` → `RESULT: FAIL (2 check groups)` (full suite green after batches 3–4 close the README/dossier corrections; see Batch 7 record).
