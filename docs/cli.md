# Command line

```
sdf2opmd -p DIR [-o OUT] [-f A.sdf:B.sdf | -g GLOB] [more options]
```

`sdf2opmd` is an MPI program: start it with `mpirun` or `srun`. Only
`--info` needs a single rank.

## What to read

| option | meaning |
| :--- | :--- |
| `-p, --dir DIR` | folder with the `.sdf` dumps |
| `-f, --files A:B:C` | only these files (colon between names). Default: all `*.sdf` in `--dir`, sorted |
| `-g, --pattern GLOB` | pick files by pattern, e.g. `'0[0-9]0.sdf'`. Quote it! |

Every rank computes the same file list, so ranks can work together without
extra coordination.

## What to keep

| option | meaning |
| :--- | :--- |
| `-m, --fields IDS` | only these fields, exact SDF names, colon between: `ex:ey:bz:rho`. Default: all |
| `-s, --species NAMES` | only these species, exact names. Default: all |

Filters only throw things away. They never change the values that stay.

## Where the output goes

| option | meaning |
| :--- | :--- |
| `-o, --outdir DIR` | output folder. **Default is `--dir` — your data folder!** Always pass `-o` |
| `-n, --name PATTERN` | file pattern, must contain `%T` (= the EPOCH step). Default: `simData_%04T.bp`. The ending picks the format (`.bp` = ADIOS2) |
| `--author STR` / `--machine STR` | who/where attributes written into the series |
| `--engine JSON` | raw ADIOS2 engine settings, for experts only |

## Running and checking

| option | meaning |
| :--- | ---|
| `--info` | print what the selected files contain (meshes, fields, species, constants, skipped blocks) and stop. Nothing is written |
| `--shards K` | run K separate worker groups inside one launch. K must divide the rank count. Each group converts its own share of the files (big files spread evenly) without talking to the others. This is the fast mode for many files — see [HPC playbook](hpc.md) |
| `--quiet` | no per-file notes. Summary lines still print |

At the end you get lines like:

```
sdf2opmd timing over 100 file(s): total 570.7 s [metadata 0.0 s | data reads 16.4 s | engine flush 5.5 s] (5.7 s/file)
sdf2opmd memory: peak RSS/rank 1807 MiB (max over 32 rank(s), mean 1187 MiB)
```

With `--shards K>1` each group also prints its share at the start, e.g.
`shard 2: 25 file(s), 44.2 GiB`. In batch logs this doubles as the
"the job is alive and the work is balanced" signal.

## Exit code

`0` = fine. A real problem prints a line starting with `sdf2opmd:` and
stops the job — failures are loud, never quiet. Lines starting with `note:`
mark skipped SDF bookkeeping blocks; they are normal and do not change the
exit code. See [FAQ & limitations](faq.md).
