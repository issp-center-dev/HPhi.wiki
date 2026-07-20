# N-body Validation

This page summarizes independent numerical validation of HPhi's generic
`NBodyInterAll` interactions and `NBodyG` expectation values. The implementation
was extended across the Spin and Hubbard model families and released in
[HPhi v3.7.0](https://github.com/issp-center-dev/HPhi/releases/tag/v3.7.0).

The values below validate the listed models, operators, system sizes, and solver
settings. They are not general error bounds. The linked GitHub issues remain the
detailed records, including complete operator definitions and numerical tables.

## Validation summary

| Model and sector | Implementation | Independent reference | Representative agreement | Detailed record |
| --- | --- | --- | --- | --- |
| `SpinGC`, spin 1/2 | [PR #229](https://github.com/issp-center-dev/HPhi/pull/229) | ITensorMPS DMRG, dense ED, and Kitaev exact solution | Energy `≤ 3.27e-11`; small-system `NBodyG ≤ 5.55e-11`; 24-site flux `abs(Wp - 1) ≤ 1.6e-9` | [#227](https://github.com/issp-center-dev/HPhi/issues/227), [#228](https://github.com/issp-center-dev/HPhi/issues/228) |
| `SpinGC`, spin 1 | [PR #232](https://github.com/issp-center-dev/HPhi/pull/232) | Independent Julia dense ED; ITensor convention check | Hamiltonian matrix `≤ 1.12e-16`; energy `≤ 2.20e-11`; `NBodyG ≤ 4.75e-11` | [#231](https://github.com/issp-center-dev/HPhi/issues/231) |
| `HubbardGC` | [PR #242](https://github.com/issp-center-dev/HPhi/pull/242) | ITensorMPS DMRG | CG energy `3.38e-14`; tested Hamiltonian contribution `1.20e-12` | [#244](https://github.com/issp-center-dev/HPhi/issues/244) |
| Canonical `Hubbard` | [PR #243](https://github.com/issp-center-dev/HPhi/pull/243) | ITensorMPS DMRG | CG energy `1.33e-15`; tested Hamiltonian contribution `1.91e-12` | [#245](https://github.com/issp-center-dev/HPhi/issues/245) |

Here and below, an agreement value is an absolute difference unless otherwise
noted. Differences near `1e-11` in FullDiag energies and `NBodyG` values can be
limited by the number of digits written to HPhi output files.

## SpinGC spin-1/2 validation

### NBodyInterAll energy and MPI checks

[Issue #227](https://github.com/issp-center-dev/HPhi/issues/227) validated
`NBodyInterAll` on an open spin-1/2 Heisenberg chain. The reference calculations
used ITensorMPS DMRG and, for small systems, independent dense exact
diagonalization.

The L=16 Hamiltonian contained nearest-neighbor Heisenberg terms and mixed
3-, 4-, 5-, and 6-body products. A second case added explicit Hermitian pairs
of 8-, 12-, and 16-body spin-flip products.

| Case | L | NBodyInterAll terms | ITensorMPS DMRG energy | HPhi CG energy | Absolute difference |
| --- | ---: | ---: | ---: | ---: | ---: |
| Mixed 3/4/5/6-body | 16 | 210 | -6.9111587656514573 | -6.9111587656466789 | `4.778400e-12` |
| Mixed 3/4/5/6-body plus direct 8/12/16-body | 16 | 216 | -6.9077765235165653 | -6.9077765234838937 | `3.267164e-11` |

Additional checks:

- L=4 and L=6 comparisons against DMRG and dense ED passed; the maximum HPhi
  CG versus DMRG energy difference was `2.708944e-14`.
- A same-vector matrix-vector-product checksum was compared for 2, 4, 8, and
  16 MPI ranks. The maximum relative checksum difference was
  `5.329070518201e-13`.
- No parser, validation, or same-vector MPI inconsistency was observed in these
  checks.

### NBodyG correlation checks

`NBodyG` was compared with the existing specialized HPhi correlation outputs
and with independent dense ED or ITensorMPS DMRG references.

| System | Comparison | Maximum absolute difference |
| --- | --- | ---: |
| L=6, FullDiag | Specialized HPhi outputs versus `NBodyG` | 0 |
| L=6, FullDiag | `NBodyG` versus dense ED | `5.548753e-11` |
| L=6 | ITensorMPS DMRG versus dense ED | `1.002156e-15` |
| L=16, CG, 16 MPI ranks | Specialized HPhi outputs versus `NBodyG` | 0 |
| L=16, CG, 16 MPI ranks | `NBodyG` versus ITensorMPS DMRG | `3.614381e-7` |

The L=16 HPhi and DMRG energies differed by `2.432543e-11`. The larger
correlation difference reflects the solver and eigenvector accuracy in that
large-system comparison; the specialized HPhi outputs and `NBodyG` were still
identical at HPhi output precision.

### Kitaev plaquette-flux operators

[Issue #228](https://github.com/issp-center-dev/HPhi/issues/228) used arbitrary
six-body `NBodyG` operators to evaluate plaquette fluxes in the isotropic
Kitaev honeycomb model. The operators use Pauli matrices with
`sigma_alpha = 2 S_alpha`.

| Geometry | Check | Result |
| --- | --- | ---: |
| 12-site tilted honeycomb (`a0W=2`, `a1W=1`, `a0L=2`, `a1L=-2`) | Lowest two states | `abs(Wp - 1) = 8.0e-10` |
| 24-site honeycomb (`W=3`, `L=4`) | 12 plaquettes in each of the lowest two states | `max abs(Wp - 1) = 1.6e-9` |
| 24-site honeycomb | Lowest two energies versus the exact solution in the corresponding boundary-flip sector | approximately `7e-14` and `4e-14` |

The 24-site calculation therefore agreed with both the flux-free local
plaquette sector and the independent exact energies after matching the
non-contractible Wilson-loop sector.

## SpinGC general-spin validation

[Issue #231](https://github.com/issp-center-dev/HPhi/issues/231) validated
general-spin `NBodyInterAll` and `NBodyG` using spin one (`2S = 2`). An
independent Julia matrix-unit implementation constructed and diagonalized dense
Hamiltonians in HPhi's local-state ordering. ITensor was used separately to
confirm the convention `0,1,2 = Dn,Z0,Up` and the local `Sz`, `S+`, and `S-`
operators.

The validation covered one-site matrix units, diagonal projectors, off-diagonal
Hermitian pairs, coexistence with standard-mode Heisenberg terms, `NBodyG`
expectation values, and mixed-radix MPI partner calculations.

| Check | Maximum absolute difference |
| --- | ---: |
| Hamiltonian matrices, dimensions 3, 9, and 81 | `1.110223024625157e-16` |
| FullDiag energies versus dense ED | `2.199765369859108e-11` |
| NBodyG expectation vectors versus dense ED | `4.745073778344988e-11` |
| Serial versus MPI energy, np=3 and np=9 | `8.881784197001252e-16` |
| Serial versus MPI NBodyG, np=3 and np=9 | 0 |

No mismatch was found in the checked serial Hamiltonian matrices, expectation
values, or general-spin MPI rank-partner paths.

## HubbardGC validation

[Issue #244](https://github.com/issp-center-dev/HPhi/issues/244) used a periodic
L=6 Hubbard chain with `t=1`, `U=4`, and `mu=2`. The Hamiltonian included
`lambda Sx(0) Sy(1) Sz(2)` with `lambda=0.07`, expanded into eight
`NBodyInterAll` terms.

The ITensorMPS reference used `-t` hopping and `-mu Ntot` to match HPhi's
transfer-term sign convention. Because the ITensor `Electron` site type does
not directly define `Sy`, the three-body term was expanded explicitly with
`S+`, `S-`, `Nup`, and `Ndn`.

| Quantity | HPhi FullDiag | HPhi CG | ITensorMPS | CG versus ITensorMPS |
| --- | ---: | ---: | ---: | ---: |
| Ground-state energy | -15.6687267320 | -15.6687267319814652 | -15.6687267319814989 | `3.375077994860476e-14` |
| `lambda Sx(0) Sy(1) Sz(2)` contribution | `-4.1105932e-5` | `-4.110593375e-5` | `-4.1105934948485616e-5` | `1.1984856060050578e-12` |

The remaining FullDiag and `NBodyG` differences are consistent with HPhi's
printed output precision and the greater eigenvector sensitivity of correlation
functions.

## Canonical Hubbard validation

[Issue #245](https://github.com/issp-center-dev/HPhi/issues/245) used a periodic
L=6 Hubbard chain in the `nelec=6`, `2Sz=0` sector with `t=1` and `U=4`. The
N-body term was
`lambda (S+(0) S-(1) + S-(0) S+(1)) Sz(2)`, with `lambda=0.07`.

| Quantity | HPhi FullDiag | HPhi CG | ITensorMPS | CG versus ITensorMPS |
| --- | ---: | ---: | ---: | ---: |
| Ground-state energy | -3.6690904338 | -3.6690904338092274 | -3.6690904338092287 | `1.3322676295501878e-15` |
| N-body Hamiltonian contribution | `-7.68394375e-4` | `-7.68394375e-4` | `-7.6839437309178375e-4` | `1.908215556054027e-12` |

The four component `NBodyG` values from FullDiag and CG were identical at HPhi
output precision. Their linear combination agreed with ITensorMPS at the scale
shown above.

## Known LOBPCG preconditioner limitation

The SpinGC validation identified a separate limitation when `NBodyInterAll`
terms are appended after standard-mode input generation. The standard-mode
`LargeValue` estimate does not see the later N-body terms, so the generated
input can retain `PreCG=1` and `LargeValue=0`. This can make the LOBPCG
preconditioner unstable.

For the L=16 validation case and MPI ranks 2, 4, 8, and 16:

| Setting | Convergence result | Maximum energy spread across MPI ranks |
| --- | --- | ---: |
| `PreCG=1`, `LargeValue=0` | 5 of 12 runs passed; 7 failed to converge | n/a |
| `PreCG=0` | 12 of 12 runs passed | `5.062616992291e-14` |
| `PreCG=1`, `LargeValue=2.0` | 12 of 12 runs passed | `4.085620730621e-14` |

Current workarounds are to set `PreCG=0`, or to keep `PreCG=1` and explicitly
set a suitable nonzero `LargeValue`. This limitation is independent of the
validated `NBodyInterAll` and `NBodyG` operator application results.

## Reference environment and interpretation

The SpinGC DMRG and convention checks recorded in #227 and #231 used:

| Component | Version or source |
| --- | --- |
| Julia | 1.12.6 |
| ITensorMPS.jl | v0.4.1, commit [`7ce812c`](https://github.com/ITensor/ITensorMPS.jl/commit/7ce812c42bfedcb3da1c250fdd5f19cb20394d4d) |
| ITensors.jl | v0.9.30 |

The Julia dense matrix-unit reference applied the N-body operators independently
of HPhi's N-body kernels. Standard-mode Heisenberg definitions were parsed where
needed to check coexistence with generated interactions.

The validation results should be interpreted together with solver convergence
and output precision. Agreement of two printed values does not imply a tighter
bound than the output format provides.

## Related links

- [PR #229: SpinGC spin-1/2 NBodyInterAll and NBodyG](https://github.com/issp-center-dev/HPhi/pull/229)
- [PR #232: SpinGC general-spin NBodyInterAll and NBodyG](https://github.com/issp-center-dev/HPhi/pull/232)
- [PR #242: HubbardGC N-body support](https://github.com/issp-center-dev/HPhi/pull/242)
- [PR #243: Canonical Hubbard N-body support](https://github.com/issp-center-dev/HPhi/pull/243)
- [PR #252: NBodyInterAll and NBodyG manual entries](https://github.com/issp-center-dev/HPhi/pull/252)
- [HPhi v3.7.0 release PR #277](https://github.com/issp-center-dev/HPhi/pull/277)
- [English NBodyInterAll documentation](https://github.com/issp-center-dev/HPhi/blob/master/doc/en/source/filespecification/expertmode_en/NBodyInterAll_file_en.rst)
- [English NBodyG documentation](https://github.com/issp-center-dev/HPhi/blob/master/doc/en/source/filespecification/expertmode_en/NBodyG_file_en.rst)
- [Japanese NBodyInterAll documentation](https://github.com/issp-center-dev/HPhi/blob/master/doc/ja/source/filespecification/expertmode_ja/NBodyInterAll_file_ja.rst)
- [Japanese NBodyG documentation](https://github.com/issp-center-dev/HPhi/blob/master/doc/ja/source/filespecification/expertmode_ja/NBodyG_file_ja.rst)
