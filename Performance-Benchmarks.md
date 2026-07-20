# Performance Benchmarks

This page summarizes selected HPhi performance measurements. The results are
specific to the listed machine, build, input, and process layout; they should
not be interpreted as performance guarantees for other environments.

Each entry records the source revision, measurement procedure, correctness
check, main result, and known limitations. Detailed discussion remains linked
from the corresponding GitHub issue.

## Benchmark index

| Feature | System | Source revision | Main result | Detailed record |
| --- | --- | --- | --- | --- |
| MPI communication batching | ISSP System B (ohtaka) | [`c7b1b79b`](https://github.com/issp-center-dev/HPhi/commit/c7b1b79bf48e44f4399e562ddcd0d3e24a8d7379) | About 1.10–1.18× wall-clock speedup in the tested Hubbard and Heisenberg calculations | [Issue #225](https://github.com/issp-center-dev/HPhi/issues/225) |

## MPI communication batching

### Overview

[PR #216](https://github.com/issp-center-dev/HPhi/pull/216) introduced an MPI
communication-batching layer that groups terms sharing the same communication
partner and reduces the number of `MPI_Sendrecv` calls. In MPI builds, batching
is enabled by default. The conventional per-term path can be selected at run
time, without rebuilding HPhi, by setting:

```sh
export HPHI_MPI_NOBATCH=1
```

At the benchmarked revision, the batching layer covered Hubbard, HubbardGC,
Spin, SpinGC, and SpinlessFermion communication paths. The default behavior and
the runtime switch are documented in [PR #226](https://github.com/issp-center-dev/HPhi/pull/226).

### Benchmark setup

- Machine: ISSP System B (ohtaka).
- Toolchain: Intel oneAPI and Intel MKL.
- HPhi source: MPI build of `develop` at
  [`c7b1b79bf48e44f4399e562ddcd0d3e24a8d7379`](https://github.com/issp-center-dev/HPhi/commit/c7b1b79bf48e44f4399e562ddcd0d3e24a8d7379).
- Comparison: the same binary and input were run with batching enabled and with
  `HPHI_MPI_NOBATCH=1`.
- Kernel timing: `Timer[4101]` (`mltply in LanczosEigenValue`) in
  `output/CalcTimer.dat`.
- Whole-run timing: `Timer[0000]` in `output/CalcTimer.dat`.
- Speedup definition: `T_nobatch / T_batched`.
- Correctness check: absolute ground-state energy difference `abs(ΔE0)`
  between the two paths.
- `np` denotes the number of MPI processes; `OMP` denotes OpenMP threads per
  process.

The tested systems were:

- Hubbard model on a 4×4 square lattice at half filling with `2Sz = 0`, Hilbert
  space dimension approximately `1.66e8`.
- Spin-1/2 Heisenberg model on a 6×6 square lattice with `2Sz = 0`, Hilbert
  space dimension approximately `9.08e9`.

### Kernel timing

`Timer[4101]` measures the Hamiltonian multiplication in the Lanczos
eigenvalue loop.

| Model | Dimension | Nodes | np | OMP | Batched [s] | No batch [s] | Speedup | Sendrecv call reduction | `abs(ΔE0)` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Hubbard 4×4 | `1.66e8` | 4 | 64 | 8 | 163.11 | 192.39 | **1.18×** | 2.7× | 0 |
| Hubbard 4×4 | `1.66e8` | 8 | 256 | 4 | 94.01 | 104.45 | **1.11×** | 2.0× | `3.6e-15` |
| Heisenberg 6×6 | `9.08e9` | 128 | 2048 | 8 | 687.4 | 768.0 | **1.12×** | 1.3× | 0 |

The `Sendrecv` call reduction is the theoretical ratio `terms / groups`
reported by the batching code. It is not an expected wall-clock speedup.

### Whole-run timing

The whole-run result from `Timer[0000]` follows the same trend as the kernel
timing.

| Model | Nodes | np | OMP | Batched [s] | No batch [s] | Speedup |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Hubbard 4×4 | 4 | 64 | 8 | 334.68 | 395.08 | **1.18×** |
| Hubbard 4×4 | 8 | 256 | 4 | 191.61 | 210.74 | **1.10×** |
| Heisenberg 6×6 | 128 | 2048 | 8 | 1395.59 | 1564.11 | **1.12×** |

### Findings

- The batched and per-term paths produced the same ground-state energies within
  `3.6e-15` in all tested cases.
- The observed kernel and whole-run speedups were approximately 1.10–1.18×.
- The whole-run speedup was consistent with the kernel speedup, so the result
  was not an artifact of reporting only `Timer[4101]`.
- The measured gain includes both communication grouping and the batched local
  apply kernels. It is not a measurement of MPI call latency alone.
- Reducing the number of `MPI_Sendrecv` calls does not reduce the total data
  volume or all local computation. Consequently, the wall-clock speedup is
  smaller than the theoretical call-count reduction.

### Limitations

- Each configuration was measured once. Repeated measurements are required for
  a statistically robust performance claim on a shared system.
- The available timers combine communication setup, `MPI_Sendrecv`, and local
  operator application. Communication time and local-apply time were not
  measured separately.
- A single-node Hubbard 4×4 point was not obtained. The converged run exceeded
  the available short-queue wall time, while a shorter Lanczos run did not
  converge and terminated before `CalcTimer.dat` was written.
- Performance depends on the machine, MPI implementation, process and thread
  placement, Hamiltonian terms, and problem size. The runtime switch should be
  used for machine- and input-specific comparisons.

### Repeating the comparison

Use the same HPhi binary, input, process layout, and thread placement for both
runs. For example:

```sh
mpirun <MPI options> HPhi -e namelist.def
HPHI_MPI_NOBATCH=1 mpirun <MPI options> HPhi -e namelist.def
```

Compare `Timer[4101]`, `Timer[0000]`, and the ground-state energy. Multiple runs
per configuration are recommended, and the median and run-to-run variation
should be reported.

### Related links

- [PR #216: Add SpinlessFermion model and MPI batching optimization](https://github.com/issp-center-dev/HPhi/pull/216)
- [PR #226: Document default MPI batching behavior](https://github.com/issp-center-dev/HPhi/pull/226)
- [Issue #225: MPI communication batching wall-clock benchmark on ohtaka](https://github.com/issp-center-dev/HPhi/issues/225)
- [English MPI technical documentation](https://github.com/issp-center-dev/HPhi/blob/master/doc/en/source/technical/MPI_en.rst)
- [Japanese MPI technical documentation](https://github.com/issp-center-dev/HPhi/blob/master/doc/ja/source/technical/MPI_ja.rst)
