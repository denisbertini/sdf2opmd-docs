# Quickstart

This page takes you from source code to a checked, readable openPMD series.
You need Linux and MPI. First small run: about 30 minutes, mostly compiling.

## 1. Build

What you need: MPI (OpenMPI, MPICH or Intel MPI), an MPI-enabled ADIOS2,
CMake 3.22 or newer, a C++20 compiler, and Python 3 (only for the tests).
The SDF reader library comes with the repository (git submodule).

```sh
git clone --recursive https://github.com/denisbertini/sdf2opmd
cd sdf2opmd

# build openPMD-api into deps/openpmd
# point ADIOS2_DIR at your MPI-enabled ADIOS2 install folder:
ADIOS2_DIR=/path/to/adios2 ./scripts/build-openpmd.sh

cmake -B build -DCMAKE_C_COMPILER=mpicc -DCMAKE_CXX_COMPILER=mpicxx \
      -DopenPMD_DIR=deps/openpmd/lib/cmake/openPMD
cmake --build build -j
ctest --test-dir build        # self test, must pass before you continue
```

??? tip "Already have openPMD-api installed?"
    Any MPI-enabled openPMD-api 0.16 or newer with ADIOS2 works. Skip
    `build-openpmd.sh` and give CMake its folder instead:
    `cmake -B build -DopenPMD_DIR=<that folder> …`.
    On clusters: build in the same container you will run in. Otherwise the
    library paths will not match at run time.

## 2. Look inside a dump first

```sh
./build/sdf2opmd --info -p /path/to/epoch_run -f 0000.sdf
```

This prints all meshes, fields, species and run constants in the file, then
stops. Nothing is written. Use it to learn the exact field ids and species
names — they are what `-m` and `-s` match, and what Python later shows you.

## 3. Convert

```sh
# all .sdf files in a folder, 48 ranks working together on each dump
mpirun -n 48 ./build/sdf2opmd -p /path/to/epoch_run -o /path/to/series
```

!!! warning "Always write -o"
    If you forget `-o`, the output goes **into your data folder**. To try
    things on a small scale, pick a few files and quantities:

    ```sh
    mpirun -n 4 ./build/sdf2opmd -p RUN -o /tmp/test \
        -f 0100.sdf:0150.sdf -m ex:ey:bz:rho -s electron
    ```

The tool prints one line per file, then two summary lines: time spent
(metadata / reading / writing) and the peak memory per rank. Each dump
becomes one folder `simData_<step>.bp` inside `-o`:

```
series/
├── simData_0000.bp/      ← step 0
├── simData_0007.bp/      ← step 7
└── ...
```

A `.bp` entry is a **folder**, not a file. This is normal for BP5.

## 4. Check the result

```sh
python3 bench/epoch-lwfa/validate_conversion.py --sdf-dir /path/to/epoch_run \
    --series /path/to/series
```

This reads every field, axis and particle array twice — once from the SDF,
once from the output — and compares them **exactly** (rtol = 0). If some
data is in one side but not the other, it fails. It ends with
`VALIDATION PASSED (all files)` or lists the problems. For the physics test
on top of this, see [Validation](validation.md).

## 5. Read it in Python

```python
import openpmd_api as io
import numpy as np

s = io.Series("/path/to/series", io.Access.read_only)  # the folder path
it = s.iterations[200]               # the key is the EPOCH step number

print(sorted(s.iterations.keys()))   # all step numbers
print(it.time, it.time_step_size)    # seconds (SI)

Ex = it.meshes["E"]["x"]
print(Ex.grid_spacing, Ex.grid_global_offset, Ex.position)

px = it.particles["electron"]["momentum"]["x"]   # u = p/(m_e c), NOT SI
w  = it.particles["electron"]["weighting"][io.Record_Component.SCALAR]

chunks = {k: k.load_chunk() for k in (Ex, px, w)}
s.flush()                              # the real reading happens here
Ex, px, w = (chunks[k] for k in (Ex, px, w))    # numpy arrays

gamma = np.sqrt(1 + px**2)             # momenta are already normalized
```

!!! note "How reading works in openPMD"
    `load_chunk()` only says *what* you want. `series.flush()` does the
    read. Keep the handles in a dict until after the flush, like above.

## 6. Other tools

* **openPMD-viewer**:
  `OpenPMDDataSource(["series/simData_%T.bp"], data_unit=1)`.
* **yt**: `yt.load("/path/to/series/simData_0200.bp")`.
* **ParaView**: use the ADIOS2 BP5 reader and the `%T` pattern of the
  series; the steps appear as time series.

Next: [Data model & units](mapping.md) explains where everything went, or
[Converting a run](converting.md) for a full big-run recipe.
