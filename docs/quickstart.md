# Quickstart

Get from source to a validated, readable openPMD series. Assumes Linux with
MPI; total time for the first small run: ~30 min (mostly compiling).

## 1. Build

Requirements: MPI (OpenMPI/MPICH/Intel MPI), an **MPI-enabled ADIOS2**,
CMake ≥ 3.22, a C++20 compiler, Python 3 (fixtures/validation only).
The SDF_C reader is vendored as a submodule.

```sh
git clone --recursive https://github.com/denisbertini/sdf2opmd
cd sdf2opmd

# openPMD-api (BP5-only build, pinned v0.17.0) into deps/openpmd
# ADIOS2_DIR must point at your MPI-enabled ADIOS2 build/install tree:
ADIOS2_DIR=/path/to/adios2 ./scripts/build-openpmd.sh

cmake -B build -DCMAKE_C_COMPILER=mpicc -DCMAKE_CXX_COMPILER=mpicxx \
      -DopenPMD_DIR=deps/openpmd/lib/cmake/openPMD
cmake --build build -j
ctest --test-dir build            # self-check: fixture round-trip, must pass
```

??? tip "Already have openPMD-api?"
    Any MPI-enabled openPMD-api ≥ 0.16 with ADIOS2 works:
    `cmake -B build -DopenPMD_DIR=<its cmake directory> …` and skip
    `build-openpmd.sh`. On clusters, build inside the same container you
    will run in, or keep `LD_LIBRARY_PATH` consistent between build and run.

## 2. Look before you convert

```sh
./build/sdf2opmd --info -p /path/to/epoch_run -f 0000.sdf
```

Prints every block in the dump — meshes and grids, field ids, species with
their arrays, run constants — and exits. The species names shown here are
exactly the keys you will use in Python (`it.particles["electron"]`), and
the field ids are what `-m` filters match.

## 3. Convert

```sh
# whole directory of dumps, 48 MPI ranks cooperating per dump
mpirun -n 48 ./build/sdf2opmd -p /path/to/epoch_run -o /path/to/series
```

!!! warning "Always pass `-o`"
    Omitting `-o` writes the series **into your input directory**. Small
    experiment? Filter first: `-f 0050.sdf:0100.sdf` (two dumps),
    `-m ex:ey:bz:rho` (four fields), `-s electron` (one species).

The tool prints per-file progress, then aggregate timings (metadata reads /
data reads / engine flush) and peak RSS per rank. Each dump becomes one
`simData_<step>.bp` **directory** (BP5 format) under `-o`:

```
series/
├── simData_0000.bp/      ← iteration for step 0
├── simData_0007.bp/      ← step 7
└── ...
```

## 4. Validate (don't trust, verify)

```sh
python3 bench/epoch-lwfa/validate_conversion.py --sdf-dir /path/to/epoch_run \
    --series /path/to/series
```

Compares every field, axis, grid and particle array between SDF and openPMD
at **rtol = 0**, and fails if anything present in the SDF is missing from
the series. Ends with `VALIDATION PASSED (all files)` or names the offenders.
(End-to-end physics invariants: [Validation](validation.md).)

## 5. Read it in Python

```python
import openpmd_api as io
import numpy as np

s = io.Series("/path/to/series", io.Access.read_only)   # the series directory
it = s.iterations[200]                                  # key = EPOCH step number

print(sorted(s.iterations.keys()))      # all EPOCH step numbers
print(it.time, it.time_step_size)       # SI seconds; dt from the SDF constant

Ex = it.meshes["E"]["x"]
print(Ex.grid_spacing, Ex.grid_global_offset, Ex.position)   # Yee-aware grid

px = it.particles["electron"]["momentum"]["x"]   # u = p/(m_e c), NOT SI!
w  = it.particles["electron"]["weighting"][io.Record_Component.SCALAR]

chunks = {k: k.load_chunk() for k in (Ex, px, w)}
s.flush()                               # deferred reads happen here
Ex, px, w = (chunks[k] for k in (Ex, px, w))    # numpy, dtype as stored

gamma = np.sqrt(1 + px**2)              # momenta already normalized; see mapping
```

!!! note "openPMD load pattern"
    `load_chunk()` only schedules; `series.flush()` performs the reads.
    Keep the returned handles alive until after the flush — the dict idiom
    above is the standard way.

## 6. Other readers

* **openPMD-viewer** — `OpenPMDDataSource(["series/simData_%T.bp"], data_unit=1)`
  or point at the directory with the `openpmd` backend.
* **yt** — `yt.load("/path/to/series/simData_0200.bp")` (single-chunk
  particles per iteration are fine for analysis).
* **ParaView** — ADIOS2 BP5 reader, add the series with its `%T` pattern;
  BP5 iteration directories are read as steps.

Next: understand what you are looking at — [Data model & units](mapping.md) —
or run a big campaign: [Converting a run](converting.md).
