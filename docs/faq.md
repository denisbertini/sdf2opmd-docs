# FAQ & limitations

## Messages and what to do

??? question "no .sdf files found"
    Your `-p` / `-g` / `-f` picked nothing. Check the path, and quote the
    pattern: `-g '00*.sdf'`. `sdf2opmd --info -p DIR` shows what would be
    picked.

??? question "--shards must divide the rank count"
    ranks ÷ `--shards` must be a whole number. 128 ranks work with 1, 2, 4,
    8…; 96 also with 3, 6, 12. Typical choice: `--shards` = number of nodes.

??? question "the series ended up inside my data folder"
    `-o` defaults to `-p`. Pass `-o` explicitly. Clean up by deleting the
    stray `simData_*.bp` folders from the input directory.

??? question "note: skipped block 'run_info' / 'cpu/...' on every file"
    Normal. These are SDF bookkeeping blocks (run header echo, per-CPU
    split data), not physics. Same for `stations`, data blocks and
    stitched tensor blocks.

??? question "note: species 'x': unsupported point mesh datatype N; positions skipped"
    One particle array uses a datatype outside the supported set (r4/r8,
    i4/i8, u1–u8 work). Only that array is skipped; the rest of the
    species is converted. If this hits real data, open an issue and
    include the file — the message already names the block.

??? question "the job seems stuck right after srun starts"
    Look at the log before acting. A healthy run prints `shard k: N
    file(s), X GiB` within seconds, then `converting ...` continuously.
    A dead run prints a line starting with `sdf2opmd:`. Check `sacct`
    too: a run that moved data shows hundreds of MB per rank. Never
    cancel just because it is quiet.

??? question "the validator said PASS — but did it check MY series?"
    Read the `== config:` header and compare the iteration count with your
    number of dumps before believing anything. See
    [Validation](validation.md#how-to-trust-a-pass-read-this-twice).

??? question "mpirun inside a Slurm job or container misbehaves"
    Use exactly one `srun` step from the batch script, and handle many
    files with `--shards`. The measured failure modes are on the
    [HPC playbook](hpc.md) page.

## What is converted, what is not (v1)

* **Converted:** meshes, fields, particle point-data, constants,
  name-values — that is all physics content of normal EPOCH dumps, in
  1D–3D.
* **Skipped, with a printed note:** `run_info`, `cpu_split` (`cpu/…`),
  `stations`, data blocks, stitched/contiguous tensors.
* **`particlePatches`** (a fine-grained particle layout for tiled in-situ
  style reading) is not written. Particles come as one block per
  iteration, which is valid openPMD and what analysis tools read today.
* **Datatypes are kept, never converted.** There is no `--dtype` or
  downscaling option (yet). To get less data out, convert fewer
  quantities (`-m`, `-s`, `-f`).
* **Momenta stay EPOCH-normalized** ($p/m_ec$) — on purpose, so that
  bit-exactness holds. See [Data model & units](mapping.md).
* Output is file-based: one iteration folder per dump. Other encodings are
  not offered.

## Roadmap

* `particlePatches` reconstruction from the SDF grid indices
* reading `cpu_split` dumps (large runs saved in CPU-split mode)
* stitched tensor blocks and materials
* optional `--dtype` upscaling and spatial downsampling

## Need help?

Open an issue at <https://github.com/denisbertini/sdf2opmd/issues> with
three things: the exact command line, the error text, and — if a file is
involved — the output of `sdf2opmd --info` for it. The full campaign
report (all tests, speed numbers, post-mortems of failed jobs that shaped
this documentation) is
[`REPORT.md`](https://github.com/denisbertini/sdf2opmd/blob/main/REPORT.md).
