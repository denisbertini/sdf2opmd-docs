# How sdf2opmd goes fast

Two kinds of parallelism, both inside one normal `srun` step. This page
shows what happens on the nodes and when to use which.

## 1. One world: many ranks, one file

The simple mode (`--shards 1`, the default): every rank works on the same
dump at the same time.

![all ranks read one file together](assets/parallel-one-world.svg){ loading=lazy }

Each rank reads its own **slice of bytes** directly from the file with
MPI-IO — no rank ever holds the whole dump, and no data goes through rank
0. A field stored by Fortran (column-first) is reordered to the openPMD
order by each rank on its own slice, in cache-sized blocks. Then the BP5
engine writes the iteration together.

What this buys you:

* **Small memory.** Per rank ≈ biggest dump ÷ ranks. A 17 GB dump with 32
  ranks peaks at ~1.8 GB per rank. You can convert dumps far larger than
  any single machine's RAM — just give them more ranks.
* **One file ready fast.** All effort is spent on the file you need now.

The cost: when one dump finishes, everyone moves to the next one together.
Reading one file, even by 128 ranks, is limited by how fast the
filesystem can feed that one file. That is the wall at ~426 MB/s.

## 2. Shards: one group of ranks per file

Many dumps is a different problem. `--shards K` splits the same launch
into K **separate MPI groups**. Each group converts its own files, in
parallel with the other groups, and never talks to them.

![each shard converts its own files](assets/parallel-shards.svg){ loading=lazy }

Two details do the heavy lifting:

* **One group per node.** Each shard keeps its reads on its own node's
  NIC. The filesystem sees 4 independent streams instead of 128 ranks
  coordinating on one file — and streams scale, coordination does not.
  This is why shards beat one big world: **2.5× the speed** with the same
  hardware.
* **Fair split by size, not by count.** EPOCH dumps are very unequal
  (a field dump here is ~20,000× the size of a test-particle dump).
  Counting files gives a useless split; the tool sorts files by bytes and
  hands the big ones out first, so every node ends with the same GiB. You
  can see the plan in the log at start:

  ```
  sdf2opmd: shard 0: 25 file(s), 44.2 GiB
  sdf2opmd: shard 1: 25 file(s), 44.1 GiB
  sdf2opmd: shard 2: 25 file(s), 44.3 GiB
  sdf2opmd: shard 3: 25 file(s), 44.2 GiB
  ```

  All groups then finish at nearly the same moment.

Measured on the same data, same 4 nodes, cold cache:

![measured speeds](assets/parallel-speed.svg){ loading=lazy }

## 3. Which mode?

| your situation | use |
| :--- | :--- |
| a few files, laptop or test | plain (`--shards 1`) |
| one dump bigger than one node's RAM × ranks | plain — ranks must share it (`--shards 1`) |
| a whole campaign (tens to thousands of dumps) | `--shards = number of nodes` |
| very unequal dump sizes | shards — the byte-planner absorbs it |

Rule of thumb for resources:

* ranks per shard = cores of one node (32 is plenty);
* memory per rank ≈ biggest dump ÷ ranks in the group;
* nodes ≈ total bytes ÷ (260 MB/s × wanted seconds) as a safe floor —
  expect ~1 GB/s already at 4 nodes.

## 4. Why not … ? (the alternatives we measured and dropped)

!!! warning "These all failed on a real cluster"
    * **`mpirun` per node inside the container:** the launcher cannot
      start daemons across nodes from inside the container.
    * **Several `srun` steps, one per node:** the scheduler placed them
      badly and cancelled some.
    * **A job array, one job per file:** launch overhead and filesystem
      lockstep eat the gains.

    The lesson, also on the [HPC playbook](hpc.md): **one step from the
    launcher, parallelism inside the tool.** The scheduler only has to
    get one thing right, and the tool — which knows file sizes — does the
    splitting.
