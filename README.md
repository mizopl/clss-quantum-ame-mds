# Explicit Constructions and Purity Audit for Quantum AME States ($n \le 20$) and MDS Codes

32 verified JSON certificates (`certificates/*.json`) and a zero-dependency Python 3 + C99 verifier ([`verify_all_ame_submissions.py`](verify_all_ame_submissions.py)) for the **Table of AME and $k$-Uniform States** ([huberfe.github.io/ame](https://huberfe.github.io/ame), F. Huber & N. Wyderka) and **Quantum Code Bounds** ([codetables.de](https://codetables.de), M. Grassl). An $\mathrm{AME}(n, D)$ state on $n$ $D$-level particles has full rank across all $\binom{n}{\lfloor n/2 \rfloor}$ half-system bipartitions.

## What Is Verified vs What Remains Open

- **Verified:** Explicit stabilizer and tensor witnesses closing **4 open $D \le 10$ cells** (`AME(9, 10)`, `AME(10, 10)`, `AME(11, 10)`, `AME(17, 8)`) and **15 prime-power $D \ge 11$ cells** up to $n = 20$ (including pure circulant `AME(15, 7)`, updated upstream on `codetables.de` on 21.10.2026; pure quantum MDS `[[13, 1, 7]]_5`; and `AME(16, 11)`, `AME(16, 13)`, `AME(19, 11)`, `AME(20, 11)`). Also documents a Row-10 weight-7 rank deficiency in `codetables.de` `[[15, 0, 8]]_5` (`190/6,435` singular cuts) and exhaustive symmetry no-go bounds (`Z_15`/bordered `Z_14` over `F_5`, `Z_19` over `F_11`, `G_40` over `F_121`).
- **Open:** Whether a non-circulant / non-stabilizer `AME(15, 5)` exists outside the exhausted `Z_15` and apex-bordered `Z_14` classes remains open, as do composite dimensions such as `AME(7, 6)` and open table cells at `n > 20`.

## Verification

Requires standard Python 3 and a C99 compiler (`cc`/`clang`/`gcc`, invoked automatically on `src/fast_cut_and_minor_verifier.c`):

```bash
python3 verify_all_ame_submissions.py
```

Checks [`SHA256SUMS.txt`](SHA256SUMS.txt), exhaustively verifies 100% of bipartite cuts over `F_q` and 100% of square minors (up to `184,755` for `10x10`) over `F_{q^2}` with zero sampling, confirms unitarity/orthogonality and rank `12` on `[[13, 1, 7]]_5`, and writes [`VERIFICATION_REPORT.json`](VERIFICATION_REPORT.json) in ~3.0 s.

## Method

When circulant or double-circulant graph-state searches over `F_q` fail exhaustively (`Z_15` over `F_5`, `Z_19` over `F_11`, or `n = 16` below `q_c(16) ~ 15.10`), we extract the failing cut kernel as a no-go certificate. To bypass those base-field obstructions, we lift to constacyclic Hermitian unitaries over the quadratic extension `F_{q^2}` via the Cayley transform $A_k = \mu(I_k - S)(I_k + S)^{-1}$ ($S^\dagger = -S$), lowering generic minor singularity from $1/q$ to $1/q^2$, and project nonsingular solutions back to `F_q` via trace-symplectic reduction. Every candidate is then verified across 100% of cuts and minors by the standalone C99 checker. Full derivations and matrices are in [`TECHNICAL_DOSSIER.md`](TECHNICAL_DOSSIER.md) and [`THEOREMS_D1_TO_D14_AND_COMBINATORIAL_GENERALIZATION.md`](THEOREMS_D1_TO_D14_AND_COMBINATORIAL_GENERALIZATION.md).

## Verified Certificates (32 Files, `n = 9..20`)

| Target / Code | Parameters | Construction / Symmetry | Exhaustive Check | File |
| :--- | :--- | :--- | :--- | :---: |
| AME(9, 10) | ((9, 1, 5))_10 | Q(zeta_5) x F_2 tensor | 126/126 cuts | [json](certificates/ame_9_10_certificate.json) |
| AME(11, 10) | ((11, 1, 6))_10 | Q(zeta_5) x F_2 tensor | 462/462 cuts | [json](certificates/ame_11_10_certificate.json) |
| [[10, 2, 4]]_2 | d_pure=6 (D=10) | Shortened [[11,1,5]]_2 / [[12,0,6]]_2 | 252/252 cuts (64 I_32) | [json](certificates/ame_10_10_shortened_binary_stabilizer_certificate.json) |
| [[13, 1, 7]]_5 | d_pure=7 (MDS) | Shortened Paley C_14 (F_5) | 1,716/1,716 cuts (rk=12) | [json](certificates/ame_13_5_quantum_mds_13_1_7_certificate.json) |
| AME(n, q), n=13,14,17,18 | [[n,0,floor(n/2)+1]]_q | Paley P_13,P_14,C_14 (gcd(q,6)=1); P_17,P_18,C_18 (gcd(q,7410)=1) | All cuts over Z | [json](certificates/universal_paley_jacobsthal_ame_13_14_17_18_certificate.json) |
| AME(15, 5) Audit/No-Go | [[15,0,7]]_5 vs d=8 | codetables Row-10 wt=7; Z_15 & bordered Z_14 no-go | 105 & 161/6,435 bad | [json](certificates/ame_15_5_impurity_and_circulant_nogo_certificate.json) |
| AME(15, 7) | [[15, 0, 8]]_7 | Circulant graph state (F_7) | 6,435/6,435 cuts | [json](certificates/ame_15_7_pure_circulant_certificate.json) |
| AME(15, 8) | [[15, 0, 8]]_8 | Circulant graph state (F_8) | 6,435/6,435 cuts | [json](certificates/ame_15_8_pure_circulant_certificate.json) |
| AME(15, 9) | [[15, 0, 8]]_9 | Circulant graph state (F_9) | 6,435/6,435 cuts | [json](certificates/ame_15_9_pure_circulant_certificate.json) |
| AME(16, 11) | [[16, 0, 9]]_11 | Cayley constacyclic [16,8,9]_121 -> F_11 | 12,870 cuts, 12,869 minors | [json](certificates/ame_16_11_pure_hermitian_constacyclic_graph_certificate.json) |
| AME(16, 13) | [[16, 0, 9]]_13 | Cayley circulant [16,8,9]_169 -> F_13 | 12,870 cuts, 12,869 minors | [json](certificates/ame_16_13_pure_hermitian_constacyclic_graph_certificate.json) |
| AME(16, 16) | [[16, 0, 9]]_16 | D_8 double-circulant (F_16) | 12,870/12,870 cuts | [json](certificates/ame_16_16_pure_d8_double_circulant_certificate.json) |
| AME(16, 17) | [[16, 0, 9]]_17 | Twisted D_8 (F_17, lambda=3) | 12,870/12,870 cuts | [json](certificates/ame_16_17_pure_d8_double_circulant_certificate.json) |
| AME(16, 19) | [[16, 0, 9]]_19 | Twisted D_8 (F_19, lambda=18) | 12,870/12,870 cuts | [json](certificates/ame_16_19_pure_d8_double_circulant_certificate.json) |
| AME(17, 7) | [[17, 0, 9]]_7 | Sparse circulant (F_7) | 24,310/24,310 cuts | [json](certificates/ame_17_7_pure_circulant_certificate.json) |
| AME(17, 8) | [[17, 0, 9]]_8 | Circulant graph state (F_8) | 24,310/24,310 cuts | [json](certificates/ame_17_8_pure_circulant_certificate.json) |
| AME(18, 7) | [[18, 0, 10]]_7 | Circulant graph state (F_7) | 48,620/48,620 cuts | [json](certificates/ame_18_7_pure_circulant_certificate.json) |
| AME(18, 16) | [[18, 0, 10]]_16 | Circulant graph state (F_16) | 48,620/48,620 cuts | [json](certificates/ame_18_16_pure_circulant_certificate.json) |
| AME(19, 11) Z_19 No-Go | Z_19 (F_11) | Exhaustive 11^9 = 2.36e9 No-Go (D31) | Min 209/92,378 bad | [json](certificates/ame_19_11_z19_exhaustive_nogo_d31_certificate.json) |
| AME(19, 11) | [[19,0,10]]_11, [[19,1,10]]_11 | Shortened G_20 U(10, F_121) -> F_11 (D37A) | 92,378/92,378 cuts | [json](certificates/ame_20_11_hermitian_mds_d37a_certificate.json) |
| AME(19, 13) | [[19, 0, 10]]_13 | Circulant graph state (F_13, D30) | 92,378/92,378 cuts | [json](certificates/ame_19_13_pure_circulant_certificate.json) |
| AME(19, 16) | [[19, 0, 10]]_16 | Circulant graph state (F_16) | 92,378/92,378 cuts | [json](certificates/ame_19_16_pure_circulant_certificate.json) |
| AME(19, 17) | [[19, 0, 10]]_17 | Circulant graph state (F_17) | 92,378/92,378 cuts | [json](certificates/ame_19_17_pure_circulant_certificate.json) |
| AME(19, 19) | [[19, 0, 10]]_19 | Circulant graph state (F_19) | 92,378/92,378 cuts | [json](certificates/ame_19_19_pure_circulant_certificate.json) |
| AME(20, 11) G_40 No-Go | G_40 < U(10, F_121) | Exhaustive QR/QNR No-Go (D33/D33B) | Min 1,060 QR, 440 QNR bad | [json](certificates/ame_20_11_g40_exhaustive_nogo_d33_certificate.json) |
| AME(20, 11) | [[20, 0, 11]]_11 | Conjugate-block G_20 U(10, F_121) -> F_11 (D37/D37A) | 184,756 cuts, 184,755 minors | [json](certificates/ame_20_11_hermitian_mds_d37a_certificate.json) |
| AME(20, 13) | [[20, 0, 11]]_13 | Spectral G_40 U(10, F_169) -> F_13 (D27B) | 184,756 cuts, 184,755 minors | [json](certificates/ame_20_13_hermitian_mds_d27b_certificate.json) |
| AME(20, 16) | [[20, 0, 11]]_16 | Spectral G_40 U(10, F_256) -> F_16 (D29) | 184,756 cuts, 184,755 minors | [json](certificates/ame_20_16_hermitian_mds_d29_certificate.json) |
| AME(20, 17) | [[20, 0, 11]]_17 | Spectral G_40 U(10, F_289) -> F_17 (D28) | 184,756 cuts, 184,755 minors | [json](certificates/ame_20_17_hermitian_mds_d28_certificate.json) |
| AME(20, 81) | [[20, 0, 11]]_81 | Frobenius-free G_40 SO(10, F_81) (D36) | 184,755/184,755 minors | [json](certificates/ame_20_81_d36_so10_exact_certificate.json) |
| AME(20, 121) | [[20, 0, 11]]_121 | Frobenius-free G_40 SO(10, F_121) (D36) | 184,755/184,755 minors | [json](certificates/ame_20_121_d36_so10_exact_certificate.json) |
| AME(20, 289) | [[20, 0, 11]]_289 | Frobenius-free G_40 SO(10, F_289) (D25/D26) | 184,755/184,755 minors | [json](certificates/ame_20_gf289_so10_d25_d26_certificate.json) |
| Table Audit | n, D in [2, 20] | 266-cell status audit (95/95 in D=11..19) | 224/266 resolved | [json](certificates/ame_table_n2_to_20_status_and_estimates.json) |

## Acknowledgments & License

We thank **Felix Huber**, **Nikolai Wyderka**, and **Markus Grassl** for maintaining the online AME and quantum code tables, and **Pliny (`@elder-plinius`)** for [`elder-plinius/V3R1T4S`](https://github.com/elder-plinius/V3R1T4S) (`known-unknowns/physics/ame-states-open-cells-huber-table.md`). Companion repo: [`mizopl/we-star`](https://github.com/mizopl/we-star). [MIT License](LICENSE).

<table>
  <tr>
    <td align="center" width="38%">
      <a href="./assets/we_star_constellation_dark.svg">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./assets/we_star_constellation_dark.svg">
          <source media="(prefers-color-scheme: light)" srcset="./assets/we_star_constellation_light.svg">
          <img alt="Obsidian vault constellation" src="./assets/we_star_constellation_light.svg" width="200">
        </picture>
      </a>
    </td>
    <td align="center" width="62%">
      <a href="./assets/we_star_tree_teaser_dark.svg">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="./assets/we_star_tree_teaser_dark.svg">
          <source media="(prefers-color-scheme: light)" srcset="./assets/we_star_tree_teaser_light.svg">
          <img alt="we-star reasoning-tree excerpt" src="./assets/we_star_tree_teaser_light.svg" width="380">
        </picture>
      </a>
    </td>
  </tr>
</table>
