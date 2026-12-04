# Command line

```
sdf2opmd -p DIR [-o OUT] [-f A.sdf:B.sdf | -g GLOB] [selection & output options]
```

`sdf2opmd` is an MPI program: launch it with `mpirun`/`srun` (1–128+ ranks);
with `--info` a single rank is enough.

## Selecting input

| flag | meaning |
| :--- | :--- |
| `-p, --dir DIR` | directory containing `.sdf` dumps |
| `-f, --files A:B:C` | explicit colon-separated file list (default: every `*.sdf` in `--dir`, sorted) |
| `-g, --pattern GLOB` | glob filter on the `--dir` scan, e.g. `'0[0-9]0.sdf'` |

File selection is deterministic — every rank computes the same list — which
is what lets all ranks cooperate on each dump and split long campaigns
without any coordination overhead.

## Selecting content

| flag | meaning |
| :--- | :--- |
| `-m, --fields IDS` | colon-separated **exact SDF field ids** to keep (default: all). `ex:ey:bz:rho` |
| `-s, --species NAMES` | colon-separated **exact species names** to keep (default: all) |

Filters shrink the output; they never touch the values of what is kept.

## Output

| flag | meaning |
| :--- | :--- |
| `-o, --outdir DIR` | series directory. **Defaults to `--dir`** — always pass it explicitly |
| `-n, --name PATTERN` | iteration file pattern, must contain `%T` (= EPOCH step); default `simData_%04T.bp`. The extension selects the engine (`.bp` → ADIOS2; others per your openPMD-api build) |
| `--author STR` / `--machine STR` | openPMD provenance attributes (`author` on the series, `machine` in `software`) |
| `--engine JSON` | raw ADIOS2 engine config fragment, e.g. `{"ProfileUnits":"Microseconds"}` (advanced tuning; passed through to the BP5 writer) |

## Behaviour & diagnostics

| flag | meaning |
| :--- | :--- |
| `--info` | print the block inventory (meshes, fields, species, constants, skipped blocks) of the selected files and exit without converting |
| `--shards K` | run K **independent worker groups** inside one launch; K must divide the rank count. Each group = its own MPI sub-world with zero cross-group communication, converting a size-balanced (greedy LPT) slice of the dump list. The throughput mode for many-dump campaigns — see [HPC playbook](hpc.md) |
| `--quiet` | suppress per-file notes (skipped-block lines, sizes); timings still print |

At the end of each (sub-)world run:

```
sdf2opmd timing over 100 file(s): total 570.7 s [metadata 0.0 s | data reads 16.4 s | engine flush 5.5 s] (5.7 s/file)
sdf2opmd memory: peak RSS/rank 1807 MiB (max over 32 rank(s), mean 1187 MiB)
```

With `--shards K>1` each group additionally prints its work plan at start —
`shard 2: 25 file(s), 44.2 GiB` — which doubles as the "the job is alive and
balanced" signal in batch logs.

## Exit codes & failure style

`0` on success. A real problem prints a line beginning `sdf2opmd:` (bad
flags, unreadable file, short write) and aborts the MPI job — failures are
loud, never partial-silent. Skipped SDF blocks are `note:` lines and do not
affect the exit code; see [FAQ & limitations](faq.md) for what can be
skipped and why.
