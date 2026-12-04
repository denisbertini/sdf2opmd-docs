# HPC playbook

Everything measured while converting a 350 GB, 100-dump LWFA campaign on
LRZ Orion (4 nodes × 32 ranks, Lustre, OpenMPI-in-container via Apptainer).
Site-specific commands, site-agnostic rules.

## The one architecture rule: a single launcher step

Convert a campaign with **one `srun` step**; everything inside one MPI
launch. Three failure modes, all measured, motivate this:

| scheme tried | what happened |
| :--- | :--- |
| nested `mpirun` per node inside the container | launcher cannot spawn cross-node daemons from inside the container — dead |
| concurrent per-node `srun` steps | the step scheduler co-located the steps on the batch node and the allocator cancelled the rest |
| **one step, `--shards` inside the binary** | works; this is the design |

`--shards K` carves the launch into K independent MPI sub-worlds (K must
divide the rank count; with one `srun` task-per-core placement, one group
per node). Each group converts its own **byte-balanced** slice of the dump
list — big dumps are spread across groups by greedy longest-processing-time
assignment computed in the binary. Zero cross-group communication; every
group prints its plan (`shard 2: 25 file(s), 44.2 GiB`) and timings.

## Measured throughput (same ~107 GB of data, 4 nodes, cold cache)

| scheme | aggregate | note |
| :--- | :--- | :--- |
| `--shards 4` (one group per node) | **1058 MB/s** | production mode |
| single world (128 ranks cooperating per dump) | 426 MB/s | simplest; also the mode for single dumps that exceed one node's RAM |
| single world + forced 16-stripe Lustre directory | 267 MB/s | **striping hurts BP5** — leave directory striping default |

## Sizing rules

* **Ranks per dump/group:** cores-per-node is plenty (32 measured; the read
  is an MPI-IO subarray fast path, it saturates before the cores do).
* **Memory per rank:** ≈ largest dump ÷ ranks in its group. Measured:
  17 GB dump / 32 ranks → 1.8 GiB/rank peak. A dump bigger than group RAM
  ⇒ fewer shards, bigger groups (single world spans nodes for exactly this).
* **Node count:** `nodes ≈ total_bytes / (260 MB/s × target_seconds)` is a
  safe lower bound; expect ~1 GB/s aggregate at 4 nodes on Lustre.
* **Files far fewer than groups?** Empty shards skip cleanly; balance is by
  bytes, and the LPT plan prints what each group got.

## Worked submission (containers)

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

Checklist encoded here: build the converter **inside the same container**
used to run it; `APPTAINER_CONFIGDIR=/tmp/$USER` (cold-cache squashfs/mount
failures on shared HOME otherwise); `--label` so interleaved per-group
output is attributable; final `find | wc -l` is the hard completeness check.

## Operational lessons (each cost a failed job)

1. **Never `timeout` inside a step.** A per-rank timer that fires SIGTERMs
   one container, srun reports "one task exited, rest terminated", PMIx
   floods retry-limit errors — indistinguishable from a crash. Put any
   ceiling **outside** `srun` (`timeout 3600 srun …` → clean `rc=124`).
2. **Silence ≠ death, noise ≠ crash.** Output is line-buffered: plan lines
   appear within seconds of the step starting. Judge liveness from those
   lines and `sacct` state — `CANCELLED 0:15` means someone pulled the
   plug, `FAILED` plus an `sdf2opmd:` line is a real error.
3. **`sbatch` options go *before* the script path.** After it, `--export`
   (and friends) are silently passed as script arguments; a validation gate
   then runs on its defaults and passes over the wrong data.
4. **Don't fight Lustre.** Default striping beat forced stripe counts by
   4×; ADIOS2 BP5's own file/fragment layout already parallelizes.
