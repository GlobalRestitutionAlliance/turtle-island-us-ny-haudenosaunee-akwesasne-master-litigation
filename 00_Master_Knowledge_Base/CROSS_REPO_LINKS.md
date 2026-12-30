# Cross-Repository Links — Advisory Metadata Only

**Repository:** `turtle-island-us-ny-haudenosaunee-akwesasne-master-litigation`
**Updated:** 2026-12-30
**Status:** advisory metadata. This is the ONLY place in this repository where other
repositories are named. There are no load-bearing cross-repo imports, symlinks, or submodules:
standalone validation never reads another repository.

| Relationship | Repository | Registry track | Notes |
| :--- | :--- | :--- | :--- |
| Template baseline (quality bar) | `latam-us-cu-cuba-master-litigation` | `hist` | Cuba Baseline exemplar; vendored standard. |
| Legacy repo - coverage boundary (G10) | `turtle-island-us-ny-saint-regis-mohawk-tribe-master-litigation` | `hist` | Saint Regis Mohawk Tribe (US-side tribal government of Akwesasne). Legacy name, default branch `master`; do NOT rename. Boundary: SRMT-anchored claims are referenced, not duplicated. |
| Same nation - Canada side | `turtle-island-ca-on-qc-haudenosaunee-master-litigation` | `hist` | Haudenosaunee (ON/QC) Canada-side campaign. |
| Same nation - Quebec | `turtle-island-ca-qc-kanienkehaka-master-litigation` | `hist` | Kanien'kehá:ka (QC) campaign. |
| Advisory only (C-39 overlay lives on CA repos) | `turtle-island-ca-nu-nunavut-inuit-master-litigation` | `hist` | Canada-side C-39 current-law overlay not duplicated here. |

## Scope boundary

**US offending-nation dimension only** (v2 naming contract). **Coverage boundary (G10):** the legacy repository `turtle-island-us-ny-saint-regis-mohawk-tribe-master-litigation` (registry track `hist`, default branch `master`, created 2026-11-04; legacy - NOT renamed; no local checkout) covers the Saint Regis Mohawk Tribe (tribal-government) dimension. This repository covers the Akwesasne Mohawk Nation claimant polity and the United States offending-nation dimension; SRMT-anchored claims are cross-referenced to the legacy repository by reference only and are NOT duplicated here. C-39 current-law overlay belongs to the Canada-side repositories (advisory link only). **Correction (G14):** the earlier 'Love Canal' anchor was removed - Love Canal is a Niagara Falls (Hooker Chemical) site and is distinct from Akwesasne; candidate anchors now list the Massena-area records above.

## Registry

`ops-meta-repo-registry` is the single source of truth for the organization inventory, naming
contract, tracks, and rename log. This repository does not vendor the registry; the table above
is a point-in-time advisory snapshot for reader orientation only.
