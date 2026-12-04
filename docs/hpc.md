# HPC playbook

Everything here was measured while converting a 350 GB, 100-dump campaign
on LRZ Orion (4 nodes × 32 ranks, Lustre, OpenMPI in a container). The
commands are site-specific; the rules are not.

## One rule above all: a single launcher step

Convert the whole campaign with **one `srun` step**. Everything stays
inside one MPI launch. We measured the alternatives; they fail:

| what we tried | what happened |
| :--- | :--- |
| `mpirun` per node inside the container | the launcher cannot start cross-node daemons from inside a container — dead |
| several `srun` steps, one per node | the scheduler put the steps all on the batch node and cancelled the rest |
| **one step + `--shards` inside the program** | works — this is the design |

`--shards K` splits the launch into K separate MPI groups (K must divide
the rank count; with a full-node job that is one group per node). Each
group gets its own fair share of the files — big files are spread across
groups by a planner inside the program — and never talks to the other
groups. Each group prints its share at the start:
`shard 2: 25 file(s), 44.2 GiB`.

## Measured speed (same ~107 GB, 4 nodes, cold cache)

| mode | speed | note |
| :--- | :--- | :--- |
| `--shards 4` (one group per node) | **1058 MB/s** | use this |
| one group, 128 ranks per dump | 426 MB/s | simplest; also the mode for dumps too big for one node |
| one group + forced Lustre striping | 267 MB/s | **striping makes it slower** — leave striping alone |

## Sizing

* **Ranks per group:** the cores of one node (32 worked; more does not
  help).
* **Memory per rank:** biggest dump ÷ ranks in the group. Measured:
  17 GB dump / 32 ranks → 1.8 GiB per rank. If one dump is bigger than a
  group's memory, use fewer, bigger groups (`--shards 1` spans all nodes).
* **How many nodes:** a safe estimate is
  `nodes ≈ total_bytes ÷ (260 MB/s × wanted_seconds)`. Expect ~1 GB/s
  total with 4 nodes on Lustre.
* **Fewer files than groups?** Empty groups idle out cleanly; sharing is
  by bytes, and the plan lines show what each group got.

## A full submission (containers)

```bash
#!/bin/bash
#SBATCH --job-name=sdfgo
#SBATCH --nodes=4
#SBATCH --ntasks-per-node=32
#SBATCH --cpus-per-task=1
#SBATCH --time=4:00:00
export APPTAINER_BINDPATH=/lustre/rz
export APPTAINER_CONFIGDIR=/tmp/$USER
export OMPI_MCA_io=romio341
CONT=/lustre/me/env.sif; BIN=/lustre/me/sdf2opmd/build/sdf2opmd
D=/lustre/me/epoch_run; O=/lustre/me/series
F=$(find "$D" -maxdepth 1 -name '*.sdf' | sort | paste -sd:)
N=$(find "$D" -maxdepth 1 -name '*.sdf' | wc -l)
rm -rf "$O"; mkdir -p "$O"
srun --mpi=pmix --ntasks=128 --ntasks-per-node=32 --label \
  apptainer exec "$CONT" "$BIN" -p "$D" -o "$O" --files "$F" --shards 4
echo "iterations: $(find "$O" -maxdepth 1 -name '*.bp' | wc -l) / $N"
```

Why each detail is there: build the program **inside the same container**
you run it in; `APPTAINER_CONFIGDIR=/tmp/$USER` avoids slow or failing
container mounts from a shared home; `--label` shows which group wrote
each line; the last line is a hard completeness check, printed by the
script itself.

## Lessons (each one cost a failed job)

1. **Never put `timeout` inside a step.** A per-rank timer kills one
   container, the launcher reports "one task died", and the MPI layer
   fills the log with noise that looks like a crash. If you need a limit,
   wrap the launcher: `timeout 3600 srun …` — one timer, clean exit 124.
2. **Silence is not death; noise is not a crash.** Output appears line by
   line: plan lines come within seconds. Decide from the log and from
   `sacct`: `CANCELLED 0:15` = someone cancelled it; `FAILED` plus an
   `sdf2opmd:` line = a real error.
3. **In `sbatch`, options come BEFORE the script path.** After it,
   `--export` and friends are passed to the script as plain text and are
   ignored — your test then silently runs with defaults.
4. **Do not fight Lustre.** Default striping beat forced stripe counts by
   4×. BP5 already spreads its own files well.
