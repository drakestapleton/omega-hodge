# omega-hodge

**Hodge Conjecture — Algebraic Cycles Collider**

## What This Unlocks
Standalone Pure Seeded Omega (OM-2) + Lean 4 verification suite attacking Hodge-class algebraic cycle obstructions and exact rational cohomology invariants.

> **Honest Scope:** All open conjectures remain explicitly open unless unconditionally proved. Every claim in this repository is scoped strictly to the formally verified Lean 4 theorems, pure seeded `OM-2` witnesses, and hardware/audit receipts archived here.

This repository is a dedicated standalone mirror of the **Hodge Conjecture — Algebraic Cycles Collider** track from [`omega-principia`](https://interplane.io/drakestapleton/omega-principia), preserving canonical Owl Library of Liberty numbering while making every paper, Lean proof, pure-`.om` source, and receipt directly browsable.

## Track Summary
- **3-Node `OMSC01` Capsules (`.omp`):** 1
- **Live Zenodo Publications:** 1
- **Lean 4 Proof Files (`.lean`):** 1
- **Pure Seeded `OM-2` Source Files (`.om`):** 3
- **Tracked Archive Files:** 15

## Archived Papers & Live Zenodo DOIs
| Paper Stem | Capsule (`.omp`) | Live Zenodo DOI |
| :--- | :--- | :--- |
| `hodge_algebraic_cycles_collider` | `paper/hodge_algebraic_cycles_collider.omp` | [10.5281/zenodo.24737033](https://zenodo.org/records/24737033) |

## Reproducing & Verifying Locally
```sh
shasum -a 256 -c docs/evidence/SHA256SUMS.txt
for f in paper/*.omp; do omega-inspector verify-capsule "$f" --json; done
```

## License & Author
- **Author:** M. Drake Stapleton (ORCID [0009-0002-6890-7111](https://orcid.org/0009-0002-6890-7111))
- **License:** `Apache-2.0 WITH LLVM-exception` (see [LICENSE](LICENSE) and [NOTICE](NOTICE)).
