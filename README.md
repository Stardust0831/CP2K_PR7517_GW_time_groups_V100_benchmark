# CP2K RI-RS GW time groups on Open-SAI V100 nodes

[CP2K PR #7517](https://github.com/cp2k/cp2k/pull/7517) reduced time in `gather_group_columns` by **53.0% to 90.5%** in all 20 multi-node pairs for Si, WSe₂, ZnO and ZrO₂. The combined time for χ and Σc with quasiparticle energies ranged from 4.72% slower to 7.75% faster. On the larger rutile TiO₂ mesh, the all-to-all timer fell by 5.93% and total CP2K time increased by 0.15% in one pair.

All **29 completed pairs** agreed on the printed direct G0W0 gap. The two additional TiO₂ attempts on 4 × 8 GPUs exhausted host memory.

[Paired comparisons](pairs.csv) · [Individual runs](results.csv) · [TiO₂ GPU samples by phase](TiO2_windows.csv) · [Inputs](cases/) · [Logs](outputs/)

## Reading the data

- A is `master`, the [merge base 27261176](https://github.com/cp2k/cp2k/commit/2726117686c561b35bcfbbc2062e81957c091245) with upstream [master at 77cbf64e](https://github.com/cp2k/cp2k/commit/77cbf64ebe4fe46f682b92c3824fed288c943936). B is `pr7517`, [92d72fdb](https://github.com/cp2k/cp2k/commit/92d72fdb150ca415c8d949c1c31f92b43b5432bd).
- Layouts give nodes × GPUs per node. Values with arrows run from A to B. Time reduction is `100 × (1 − B/A)`. Positive values mean less time on B. Each ABBA table entry uses the mean for each version before calculating ratios. Ranges use individual pairs.
- A pair uses the same Slurm allocation, nodes, CPU binding and GPU assignment. Each run starts in a clean directory with the same input. ABBA gives two adjacent pairs in opposite order. The second pair compares the final A with the preceding B. No pair crosses allocations.
- Join `pairs.csv` to `results.csv` on `pair_id`. The `log` field gives the repository path to stdout. Each directory also contains `run.err`. For example, WSe₂ pair `4020582-1` uses [1A](outputs/4020582/1A/run.out) and [2B](outputs/4020582/2B/run.out). Pair `4020582-2` uses [3B](outputs/4020582/3B/run.out) and [4A](outputs/4020582/4A/run.out).
- The 60 rows cover 58 completed runs and two out-of-memory attempts. Failed launcher tests are excluded. Host identities, local paths, process IDs, CPU maps and device identifiers are redacted or omitted. Per-node measurements follow the same logical node order within each allocation. Blank fields indicate unavailable or inapplicable measurements.

## Inputs and software

The first four systems use [JWilhelm/CP2K_RI_RS_GW_time_groups_benchmark at 89bfd203](https://github.com/JWilhelm/CP2K_RI_RS_GW_time_groups_benchmark/tree/89bfd2031ab250b3b12c6fd2db654779ee115a4b/data/runs/1_nodes_16x8). Each input comes from the corresponding `master_1` directory. Rutile uses [JWilhelm/CP2K_all_electron_GW_mixed_contractions_benchmark at f0e41ac0](https://github.com/JWilhelm/CP2K_all_electron_GW_mixed_contractions_benchmark/blob/f0e41ac07c4389594e61336996e8b8f909d611a0/faster_one_centre_exchange/inputs/TiO2_GTH/rutile_aug-TZVP-MOLOPT-GTH-tier-2/gw.inp).

| Input | k mesh | Completed pairs | Direct G0W0 gap (eV) |
|---|---|---:|---:|
| [Si, aug-TZVP](cases/Si/run.inp) | 8 × 8 × 8 | 7 | 3.206 |
| [WSe₂, aug-TZVP](cases/WSe2/run.inp) | 12 × 12 × 1 | 8 | 2.255 |
| [ZnO, all-electron def2-TZVP](cases/ZnO/run.inp) | 4 × 4 × 4 | 7 | 2.062 or 2.063 |
| [ZrO₂, aug-SZV](cases/ZrO2/run.inp) | 2 × 2 × 2 | 6 | 5.207 |
| [Rutile TiO₂, GTH](cases/TiO2/run.inp) | 12 × 12 × 12 | 1 | 3.479 |

Use the [CP2K data directory](https://github.com/cp2k/cp2k/tree/2726117686c561b35bcfbbc2062e81957c091245/data) for the standard basis and potential files named in each input. For ZnO the basis path was made relative to the run directory. The [additional basis](cases/ZnO/BASIS_def2-TZVP_split_20) comes from [the four-V100 benchmark at 6b331bea](https://github.com/Stardust0831/CP2K_RI_RS_benchmark_set_4xV100/tree/6b331bea62da94018d19123ac95014998a50f4eb). The TiO₂ input was renamed to `run.inp`. None of the runs used a precomputed restart.

Both unmodified revisions were built as CUDA `cp2k.psmp` with GCC 14.3.0, Open MPI 5.0.10, CUDA 12.9.1 (sm_70), SPLA 1.6.1 and DBCSR GPU support. Each rank used one Tesla V100-SXM2-16GB and four OpenMP threads bound to cores. Ranks were consecutive and evenly distributed across nodes. Host limits were 15 GiB per allocated GPU, giving 60, 120 or 240 GiB per node for 4, 8 or 16 GPUs respectively.

## Four time-group benchmarks

Each system ran on 1 × 4, 1 × 8, 2 × 4, 4 × 4 and 2 × 8. All eight single-node pairs completed with two ranks per group and one grid batch for both χ and Σc on both builds. Total time ranged from 0.43% slower to 1.28% faster. The highest four-GPU host sample was 39.28 GiB for ZrO₂.

Across multiple nodes, A kept groups of two. B selected one group of four or eight ranks per node for Si, WSe₂ and ZnO. ZrO₂ has four representative q points, so B used groups of four even on eight-GPU nodes. Both stages used one grid batch throughout these four systems.

The table covers all seven ABBA allocations. The GW column uses the sum of `compute_chi` and `compute_Sigma_c_and_QP`. Host memory is the mean of the highest per-node sample in each run.

| System | Layout | Job | CP2K (s) | Total reduction | GW reduction | Host (GiB) |
|---|---|---|---:|---:|---:|---:|
| Si | 4 × 4 | 4020205 | 1103.27 → 880.78 | +20.17% | −2.36% | 26.44 → 17.67 |
| Si | 2 × 8 | 4020185 | 1017.54 → 1048.17 | −3.01% | −4.26% | 51.91 → 26.93 |
| WSe₂ | 4 × 4 | 4020206 | 755.33 → 773.85 | −2.45% | +3.34% | 22.63 → 14.72 |
| WSe₂ | 2 × 8 | 4020582 | 713.65 → 714.18 | −0.07% | +2.27% | 44.99 → 20.32 |
| ZnO | 2 × 4 | 4020184 | 519.82 → 517.91 | +0.37% | +1.98% | 9.23 → 9.29 |
| ZnO | 4 × 4 | 4020207 | 346.38 → 343.87 | +0.72% | +6.10% | 7.23 → 7.27 |
| ZrO₂ | 2 × 8 | 4020211 | 1712.84 → 1721.62 | −0.51% | +0.34% | 27.60 → 27.56 |

For WSe₂ on 2 × 8, the gather fell from 2.87 to 0.27 s, while `mp_alltoall_z11v` rose from 11.09 to 21.48 s. The initial AB run (4020209) showed the same directions. In the Si 4 × 4 outlier, numerical integration took 799.31 → 568.48 s. Its batch count varied with available host memory before time groups were chosen. This prevents attributing the total reduction to the PR.

## Rutile TiO₂

Both [4 × 8 attempts](outputs/4020201/) ended with Slurm `OUT_OF_MEMORY` and launcher exit code 137. Peak host samples were 119.44 and 119.23 GiB against a 120 GiB limit. A printed the χ group header. B stopped before that header. Neither attempt yielded a complete timing table or gap.

One independent [4 × 16 pair](outputs/4021719/) completed with 240 GiB per node. B split χ into two groups spanning two nodes each. Both builds kept all 64 ranks together for Σc. A skipped the gather on its single-group path.

| Metric | [A](outputs/4021719/1A/run.out) | [B](outputs/4021719/2B/run.out) |
|---|---:|---:|
| χ ranks per group × grid batches | 64 × 1 | 32 × 2 |
| Σc ranks per group × grid batches | 64 × 2 | 64 × 2 |
| CP2K (s) | 5584.458 | 5592.733 |
| χ (s) | 435.117 | 437.809 |
| Σc with QP (s) | 729.619 | 735.341 |
| (χ + Σc with QP) / CP2K | 20.86% | 20.98% |
| `gather_group_columns` (s) | Skipped | 1.365 |
| `mp_alltoall_z11v` (s) | 291.838 | 274.532 |
| `mp_alltoall_z11v` / CP2K | 5.23% | 4.91% |
| Highest sampled host memory per node (GiB) | 169.40 | 169.19 |
| Mean GPU utilization over the run | 32.60% | 32.77% |
| Mean GPU utilization during χ / Σc progress | 45.85% / 21.94% | 48.44% / 21.85% |
| Peak device memory during χ / Σc progress (MiB) | 1048 / 1314 | 980 / 1314 |

The [earlier comparison](https://github.com/cp2k/cp2k/pull/7517#issuecomment-8156410928) reports 34.9% to 55.2% for the combined χ and Σc/QP time divided by CP2K time. Those routines include computation. The MPI timer includes waiting, local transfers and multiple callers. It cannot isolate inter-node traffic. The earlier TiO₂ example used anatase on different hardware. One AB pair gives no estimate of run-to-run variability.

## Measurement limits

- Timers use the rightmost **total max** column. χ and Σc/QP run sequentially, though their maxima may occur on different ranks. Nested gather, MPI and projection times overlap their parents. The first four inputs also produced per-rank call graphs. `from_callgraph` identifies timing values recovered from them. `mp_alltoall_z11v_by_caller_s` splits that timer on the rank with the largest cumulative value.
- Host figures use per-step cgroup memory samples about 0.5 seconds apart. Kernel peak counters were unavailable, so peaks may be higher. CP2K's estimated process peak is a separate metric. Shared-node load can affect the memory budget and timings.
- Device statistics use only allocated GPUs, checked against compute processes. Mean utilization averages valid readings. Peak MiB is the largest single-card reading. The progress windows follow the group reporting on rank zero and can miss setup, other groups and QP postprocessing. GPU utilization alone cannot measure acceleration. In the four smaller benchmarks it averaged 0.62% to 3.70% over entire runs.
- The gap check uses `G0W0 direct band gap (eV)` at three decimals. The absolute difference is `1000 × |B − A|` meV. All printed differences were zero, passing the strict threshold of less than 1 meV at this resolution. ZnO varies by one printed unit across layouts. Both builds limited AUTO_RI angular momentum to five for Si, WSe₂ and TiO₂. Keep that setting in mind when comparing other builds.
