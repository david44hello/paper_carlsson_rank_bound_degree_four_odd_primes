# Through Cohomological Degree Four, Carlsson's Rank Conjecture Holds at Every Odd Prime and Rank

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v1` (2026-12-30)  
**Permanent record:** https://mathpreprints.org/DTKNT.TKLQM  
**Preprint (Zenodo, v1):** https://doi.org/10.5281/zenodo.25771782  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25771781

## Abstract

Let p be an odd prime, G = (ℤ/p)ʳ, and X a nonempty finite free G-CW complex. We prove Carlsson's lower bound 2ʳ on the total ordinary mod-p Betti number of X whenever its ordinary mod-p cohomology vanishes above degree four, for every rank r ≥ 0, with no connectedness, Poincaré duality, liftability, or cohomology-action assumption. When cohomology vanishes above degree five we obtain the same unconditional bound 2ʳ for all r ≥ 13, and also for r = 12 at p = 5; the finite rank checks in degrees four and five are computer-assisted in exact rational arithmetic, with all inputs, formulas, and verification procedures specified in full in Sections 2–5. In arbitrary dimension and every positive rank r ≥ 1, we prove the bound 2ʳ whenever X is connected and transfer to X/G is nonzero in the first positive degree j of nonzero cohomology (forcing a cyclic 𝔽_p[G]-submodule of dimension at least pʳ − (p − 1)^min(j,r)), or whenever pullback from X/G is nonzero one degree below the highest nonzero cohomology (without connectedness). For cohomology vanishing above an arbitrary degree D ≥ 4 (with D ≥ 5 or D ≥ 6 in specific regimes), leaving any five consecutive degrees unrestricted yields exponential lower bounds 2.07ʳ, 2.07ʳ/(2r + 1), or 2ʳ at sufficiently large rank under pullback–transfer density bounds, polynomial Betti or radical-length bounds, unrelated annihilators on individual summands, or low-degree generators of initial relation modules, including a prime-independent criterion via Tor transitions. Conversely, sharp radical-layer bounds for generic linear quotients and a full-rank simultaneous subgroup theorem—producing a common actual subgroup of rank d for two modules (and d − 1 for four modules when d ≥ 2) at every order—force any hypothetical high-rank counterexample of bounded cohomological degree to carry large prime-field cohomology families with compatible transfer and pullback subquotients.

## Contents

- `paper/carlsson_rank_bound_degree_four_odd_primes_v1.pdf`: the paper (v1, 137 pages).
- `paper/carlsson_rank_bound_degree_four_odd_primes_v1.tex`: its LaTeX source.
- `SHA256SUMS`: checksums of the files.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-30 02:18:08 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #982242** (`2026-12-30 02:46:13 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
