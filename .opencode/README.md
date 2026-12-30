# `.opencode/` — Repository-Local Hermetic Tooling (`turtle-island-us-ny-haudenosaunee-akwesasne-master-litigation`)

**Scope:** this directory belongs to `turtle-island-us-ny-haudenosaunee-akwesasne-master-litigation` and is self-contained. It contains no campaign
prose — only deterministic, repo-relative validation tooling used by maintainers and CI.

## Contents

| Path | Purpose |
| :--- | :--- |
| `.opencode/pipeline/generate_sha256_manifest.py` | Regenerate `VERIFICATION_KEYS/sha256_manifest.txt` (sorted, strict LF, sha256sum -c compatible). |
| `.opencode/pipeline/validate_repo.py` | Standalone validation suite: structure parity, hermeticity, status discipline, manifest integrity, internal links, audit log. |
| `.opencode/pipeline/smoke_test_tools.py` | Smoke test for `.antigravity/tools/*` (syntax, repo-relative roots, no absolute paths, registry referential integrity). |
| `.opencode/TASK_LEDGER.md` | Batch ledger for this repository. |

## Usage

Run from the repository root, or from anywhere (paths resolve from `__file__`):

```bash
python .opencode/pipeline/generate_sha256_manifest.py
python .opencode/pipeline/validate_repo.py
python .opencode/pipeline/smoke_test_tools.py
```

## Provenance

The organization's Cuba exemplar carries its own `.opencode/pipeline/` scripts for the Cuba
corpus. Those scripts are campaign-specific and name absolute workspace paths, so they are not
hermetic. This repository ports the `.opencode/` pipeline **interface** — deterministic manifest
generation plus a validation gate — rewritten to be repo-relative, campaign-agnostic, and
standard-library only.

## Scope of the port (G03 interpretation)

The Cuba `.opencode/` tree contains no agent-configuration files; it contains pipeline scripts
for that single campaign. Porting the scripts verbatim into other jurisdictions would create
load-bearing cross-repo references, which the hermeticity contract prohibits. The port is
therefore the *pipeline contract*: the two scripts above, plus the per-repo ledger.
