# FAQ & limitations

## Symptoms and fixes

??? question "no .sdf files found"
    The `-p` / `-g` / `-f` selection matched nothing: relative path vs cwd,
    or the glob quotes were eaten by the shell (`-g '00*.sdf'`, always
    single-quoted). `sdf2opmd --info -p DIR` shows what would be picked.

??? question "--shards must divide the rank count"
    Ranks/`--shards` must be an integer: 128 ranks allow `--shards` 1, 2, 4,
    8, …; 96 ranks also allow 3, 6, 12. Typical: `--shards` = number of
    nodes when the job is full-node.

??? question "the series landed inside my data directory"
    `-o` defaults to `-p`. Pass `-o` explicitly; to redo cleanly, remove the
    stray `simData_*.bp` directories from the input dir.

??? question "note: skipped block 'run_info' / 'cpu/...' on every file"
    Expected on stderr-free stdout: SDF internal bookkeeping (run header
    echo, per-CPU split metadata), not physics data. The same holds for
    `stations`, data blocks, and stitched/contiguous tensor blocks.

??? question "note: species 'x': unsupported point mesh datatype N; positions skipped"
    A particle array uses an SDF datatype outside the supported set (r4/r8,
    i4/i8, u1–u8 are supported). Only the affected array is skipped, the
    rest of the species converts; if you hit this on real data, open an
    issue with the file — the block type is logged by name.

??? question "job seems stuck right after `srun` starts"
    Look at the log before acting: healthy runs print `shard k: N file(s),
    X GiB` plan lines within seconds, then `converting ...` continuously.
    Output is line-buffered — genuine failures print an `sdf2opmd:` error.
    Do not cancel on silence alone; check `sacct` state and MaxRSS (a run
    that touched data shows hundreds of MB per rank).

??? question "validation printed PASS — but is it my series?"
    Check the job's `== config:` header and the iteration count against
    your dump count *before* believing it. See
    [Validation](validation.md#reading-a-verdict-like-a-scientist).

??? question "`mpirun` inside a Slurm job / container misbehaves"
    Use exactly one `srun` step from the batch script; convert many dumps
    with `--shards` instead of clever multi-step schemes.
    [HPC playbook](hpc.md) has the measured failure modes.

## Coverage & limitations (v1)

* **Converted:** `plain_mesh`, `plain_variable`, `point_mesh`,
  `point_variable`, `constant`, `namevalue`, mesh/species/material
  references — i.e. all physics content of standard EPOCH dumps, 1D–3D.
* **Reported & skipped:** `run_info`, `cpu_split` (`cpu/…`), `stations`,
  data blocks, stitched/contiguous tensors. Skips are printed per file,
  never silent.
* **`particlePatches`** (grid-decomposed particle metadata for in-situ
  style tiled reading) is not emitted; particle data is one contiguous
  chunk per iteration, which is valid openPMD and what analysis tools read
  today. Reconstruction from the SDF point-mesh grid indices is on the
  roadmap.
* **Datatypes are preserved, never converted** — there is no
  `--dtype`/downsampling yet (roadmap); convert subsets (`-m`, `-s`, `-f`)
  to control size.
* **Momenta stay EPOCH-normalized** ($p/m_ec$) — by design, for bit-
  exactness; see [Data model & units](mapping.md).
* Single-file openPMD output beyond `file`-based encoding (one iteration
  per dump) is not exposed; BP5 per-iteration directories are the unit of
  parallelism and integrity checking.

## Roadmap

* `particlePatches` reconstruction from point-mesh grid indices
* `cpu_split`-aware reading (large dumps produced in split-CPU runs)
* stitched tensor and material blocks
* optional `--dtype` upconversion and spatial downsampling filters

## Getting help

Issues with a sample dump (or `sdf2opmd --info` output of it) and the exact
command line go to <https://github.com/denisbertini/sdf2opmd/issues>. The
full campaign report — validation gates passed, benchmark numbers, failure
post-mortems that shaped this documentation — is
[`REPORT.md`](https://github.com/denisbertini/sdf2opmd/blob/main/REPORT.md)
in the repository.
