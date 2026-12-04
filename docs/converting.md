# Converting a run, end to end

A complete recipe for an EPOCH output directory full of `*.sdf` dumps:
inspect → convert → verify structure → validate → work with the data. The
reference numbers come from a 100-dump LWFA campaign (~350 GB out) on 4
cluster nodes: ~10 min conversion, ~1 h validation.

## 0. Know your input

```sh
sdf2opmd --info -p /path/to/epoch_run -f 0000.sdf
```

Lists every block — meshes and grids, field ids, species arrays, run
constants — and exits. Read it before deciding filters: the printed field
ids and species names are exactly what `-m`/`-s` match and what readers see.
Blocks marked *skipped* (`run_info`, `cpu/…`) are SDF bookkeeping, not
physics.

??? tip "Inventory many dumps at once"
    `sdfstats -p DIR -g '00*.sdf' -o stats.json` (built alongside sdf2opmd)
    streams per-dump inventories and physics sums over MPI without loading
    whole files — cheap for thousands of dumps.

## 1. Convert

=== "Workstation / small runs"

    ```sh
    mpirun -n 4 sdf2opmd -p /path/to/epoch_run -o /scratch/me/series
    ```

    Ranks cooperate on each dump (memory ≈ largest dump ÷ ranks); extra
    ranks simply help with the next files. While experimenting, keep output
    small:

    ```sh
    mpirun -n 4 sdf2opmd -p RUN -o /tmp/test \
        -f 0100.sdf:0150.sdf -m ex:ey:ez:bz:rho -s electron
    ```

=== "Cluster / campaign size (Slurm)"

    Convert the whole campaign as **one parallel step**; use `--shards` for
    many-dump throughput ([HPC playbook](hpc.md) explains why):

    ```bash
    #!/bin/bash
    #SBATCH --nodes=4
    #SBATCH --ntasks-per-node=32
    #SBATCH --cpus-per-task=1
    #SBATCH --time=4:00:00
    export APPTAINER_BINDPATH=/lustre/rz          # adjust to your site
    export APPTAINER_CONFIGDIR=/tmp/$USER
    D=/lustre/me/epoch_run; O=/lustre/me/series
    F=$(find "$D" -maxdepth 1 -name '*.sdf' | sort | paste -sd:)
    srun --mpi=pmix --ntasks=128 --ntasks-per-node=32 --label \
      apptainer exec /path/to/env.sif /path/to/sdf2opmd \
        -p "$D" -o "$O" --files "$F" --shards 4
    echo "iterations: $(find "$O" -maxdepth 1 -name '*.bp' | wc -l) / $(find "$D" -name '*.sdf' | wc -l)"
    ```

    Two site-agnostic rules baked into this example, both learned the hard
    way: **one launcher step** (never nested `mpirun` inside a container job,
    never speculative per-node steps), and **`--export` options go *before*
    the script name** in `sbatch` calls (after it they are silently dropped).

    In the batch log, healthy progress looks like: `shard k: N file(s), X
    GiB` plan lines within seconds, then `converting <file> -> iteration
    <step>` lines from each group. Output is line-buffered — if you must
    judge liveness, look for these lines, and remember a dead run prints an
    `sdf2opmd:` error line.

## 2. Sanity-check the structure

```sh
ls /path/to/series/ | head        # simData_<step>.bp, one per dump
python3 -c "
import openpmd_api as io
s = io.Series('/path/to/series', io.Access.read_only)
print(len(s.iterations), sorted(s.iterations.keys())[:5])"
```

Expected: one iteration per dump, keyed by **EPOCH step number**. Each
`*.bp` entry is a directory (BP5); that is normal. If a count mismatches,
compare against `ls *.sdf | wc -l` before proceeding.

## 3. Validate — do not skip, and never trust blindly

```sh
# gate 1: every number, rtol 0
python3 bench/epoch-lwfa/validate_conversion.py --sdf-dir /path/to/epoch_run \
    --series /path/to/series

# gate 2 (cluster): physics observables via independent readers, rtol 1e-12
sbatch --export=ALL,DATA=/path/to/epoch_run,SERIES=/path/to/series,PAT='*.sdf' \
    scripts/analyze_physics.sh
```

Both print a verdict; **read the header and the counts**, not just the word
PASS. Full procedure, knobs, and the two documented near-misses (a gate
analyzing the wrong series looks identical until you count):
[Validation](validation.md).

## 4. Work with the data

```python
import openpmd_api as io, numpy as np
s = io.Series("/path/to/series", io.Access.read_only)

it = s.iterations[200]                       # EPOCH step 200
t, dt = it.time, it.time_step_size           # SI seconds
Ex = it.meshes["E"]["x"]
print(Ex.grid_spacing, Ex.grid_global_offset, Ex.position)  # Yee-aware grid
pos = it.particles["electron"]["position"]["x"]
px, py, pz = (it.particles["electron"]["momentum"][c] for c in "xyz")
w = it.particles["electron"]["weighting"][io.Record_Component.SCALAR]

chunks = {k: k.load_chunk() for k in (Ex, pos, px, py, pz, w)}
s.flush()
Ex, pos, px, py, pz, w = (chunks[k] for k in (Ex, pos, px, py, pz, w))
gamma = np.sqrt(1 + px**2 + py**2 + pz**2)   # momenta are u = p/(m_e c)
```

Provenance when writing it up: `it.attribute("sdf_source")` names the
original `.sdf`; the series `software` attribute records converter and SDF-C
library versions.

## 5. Keep it reproducible

The three numbers that identify a conversion: converter commit
(`sdf2opmd --help` header / series `software` attribute), the exact command
line, and the gate verdicts. The campaign worked example — full scripts and
logs structure — lives in `pipeline/` of the repository.
