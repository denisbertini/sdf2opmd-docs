# Converting a run, step by step

The full recipe for a folder full of `*.sdf` dumps: look → convert → check
→ test → use. The numbers here come from a real 100-dump campaign
(~350 GB output) on 4 cluster nodes: conversion ~10 minutes, checks ~1 hour.

## 0. Look at the data first

```sh
sdf2opmd --info -p /path/to/epoch_run -f 0000.sdf
```

This lists every mesh, field, species and constant, then stops. Read it
before choosing filters: the names it prints are exactly what `-m`/`-s`
accept and what Python will show later. Blocks marked *skipped*
(`run_info`, `cpu/…`) are file bookkeeping, not physics.

??? tip "Many files at once"
    `sdfstats -p DIR -g '00*.sdf' -o stats.json` (built together with
    sdf2opmd) scans many dumps in parallel and writes a small summary
    without loading whole files.

## 1. Convert

=== "Laptop / small runs"

    ```sh
    mpirun -n 4 sdf2opmd -p /path/to/epoch_run -o /scratch/me/series
    ```

    The ranks share each dump one after another. Memory per rank is about
    "largest dump ÷ number of ranks". To try something small, filter:

    ```sh
    mpirun -n 4 sdf2opmd -p RUN -o /tmp/test \
        -f 0100.sdf:0150.sdf -m ex:ey:ez:bz:rho -s electron
    ```

=== "Cluster / big runs (Slurm)"

    Run the whole campaign as **one parallel step**, and use `--shards` to
    go fast. The reasons are on the [HPC playbook](hpc.md) page.

    ```bash
    #!/bin/bash
    #SBATCH --nodes=4
    #SBATCH --ntasks-per-node=32
    #SBATCH --cpus-per-task=1
    #SBATCH --time=4:00:00
    export APPTAINER_BINDPATH=/lustre/rz          # your site may differ
    export APPTAINER_CONFIGDIR=/tmp/$USER
    D=/lustre/me/epoch_run; O=/lustre/me/series
    F=$(find "$D" -maxdepth 1 -name '*.sdf' | sort | paste -sd:)
    srun --mpi=pmix --ntasks=128 --ntasks-per-node=32 --label \
      apptainer exec /path/to/env.sif /path/to/sdf2opmd \
        -p "$D" -o "$O" --files "$F" --shards 4
    echo "iterations: $(find "$O" -maxdepth 1 -name '*.bp' | wc -l) / $(find "$D" -name '*.sdf' | wc -l)"
    ```

    Two rules inside this script, both learned from failed jobs:
    **one launcher step** (never `mpirun` inside a container job, never
    extra per-node steps), and in `sbatch` calls all `--export` options
    must come **before** the script name — after it they are ignored
    silently.

    A healthy log shows, in this order: plan lines `shard k: N file(s),
    X GiB` within seconds, then `converting <file> -> iteration <step>`
    lines without pause. Output is line-buffered, so you see it live.
    A dead run prints a line starting with `sdf2opmd:` — before you
    cancel anything, look for these lines.

## 2. Check the shape

```sh
ls /path/to/series/ | head        # simData_<step>.bp, one per dump
python3 -c "
import openpmd_api as io
s = io.Series('/path/to/series', io.Access.read_only)
print(len(s.iterations), sorted(s.iterations.keys())[:5])"
```

You should see one iteration per dump, keyed by the **EPOCH step number**.
Every `*.bp` entry is a folder — normal for BP5. If the counts do not
match `ls *.sdf | wc -l`, stop and compare the file lists.

## 3. Test it (do not skip — and do not trust blindly)

```sh
# test 1: every number, exact match
python3 bench/epoch-lwfa/validate_conversion.py --sdf-dir /path/to/epoch_run \
    --series /path/to/series

# test 2 (cluster): physics quantities, two readers, rtol 1e-12
sbatch --export=ALL,DATA=/path/to/epoch_run,SERIES=/path/to/series,PAT='*.sdf' \
    scripts/analyze_physics.sh
```

Both print a verdict. **Read the config header and count the PASSes** — a
test pointed at the wrong folder also prints a clean PASS. Full guidance:
[Validation](validation.md).

## 4. Use the data

```python
import openpmd_api as io, numpy as np
s = io.Series("/path/to/series", io.Access.read_only)

it = s.iterations[200]                       # EPOCH step 200
t, dt = it.time, it.time_step_size           # seconds
Ex = it.meshes["E"]["x"]
print(Ex.grid_spacing, Ex.grid_global_offset, Ex.position)  # grid + Yee shift
pos = it.particles["electron"]["position"]["x"]
px, py, pz = (it.particles["electron"]["momentum"][c] for c in "xyz")
w = it.particles["electron"]["weighting"][io.Record_Component.SCALAR]

chunks = {k: k.load_chunk() for k in (Ex, pos, px, py, pz, w)}
s.flush()
Ex, pos, px, py, pz, w = (chunks[k] for k in (Ex, pos, px, py, pz, w))
gamma = np.sqrt(1 + px**2 + py**2 + pz**2)   # momenta are u = p/(m_e c)
```

For your paper's methods section: `it.attribute("sdf_source")` names the
exact `.sdf` file; the series `software` attribute names the converter and
library versions.

## 5. Keep it reproducible

Three things identify a conversion: the converter version (in the series
`software` attribute), the exact command line, and the two test verdicts.
The scripts of the full campaign are in `pipeline/` of the repository —
copy them for your site.
