# sdf2opmd

**sdf2opmd** converts [EPOCH](https://github.com/epochpic/epoch) output files
(`.sdf` dumps) into the standard [openPMD](https://www.openpmd.org) format
(ADIOS2 BP5). After the conversion you can open your run with standard
tools: **openpmd-api (Python), openPMD-viewer, yt, VisualPIC, ParaView**.
No extra steps, no custom reader code.

It is one MPI program made for big runs. It reads multi-gigabyte 1D–3D
dumps with many ranks at once and writes **one output file per dump**.
On a Lustre filesystem it reaches about 1 GB/s.

!!! tip "Nothing is changed, nothing is hidden"
    Every number is written **exactly as EPOCH stored it**. float32 stays
    float32. Particle ids stay integer. And the tool ships with two test
    programs that *prove* the output matches the input, instead of asking
    you to trust it. In a real 100-dump laser-wakefield run (350 GB),
    both tests passed on **100 of 100** checkpoints.

## Why convert?

| without conversion | after conversion |
| :--- | :--- |
| only EPOCH tools or custom readers can open the data | every openPMD tool can open it |
| slow Python loops, one CPU core | parallel MPI conversion, ~1 GB/s |
| grid offsets and Yee staggering live only in your head | they are saved as machine-readable metadata |
| "did something get lost?" — you cannot check | two test programs print PASS or FAIL |

## What you get

* **Exact numbers.** The tool never rescales or rounds anything.
* **Correct geometry.** Grid spacing, offsets, axis labels and the Yee
  half-cell shifts of each field are saved, so tools draw fields at the
  right place.
* **Clear units.** EPOCH data is SI, so the tool writes `unitSI = 1.0`
  and fills the openPMD unit dimensions for known records (E, B, J, ρ,
  position, momentum, velocity, mass). The original SDF unit strings are
  kept as `sdf_*` attributes.
* **No silent data loss.** Every block in the SDF file is either converted
  or reported with one line of text.

??? warning "One trap to know: EPOCH momenta are normalized"
    EPOCH saves particle momentum as $u = p / (m_e c)$, not in SI.
    sdf2opmd keeps the values exactly as they are. So:

    $$\gamma = \sqrt{1 + p_x^2 + p_y^2 + p_z^2}$$

    works directly. Only multiply by $m_e c = 2.731\times10^{-10}$ kg m/s
    if you want SI momentum. See [Data model & units](mapping.md).

## One minute tour

```sh
# look inside one dump, change nothing
sdf2opmd --info -p /path/to/epoch_run -f 0000.sdf

# convert a whole run with 48 MPI ranks
mpirun -n 48 sdf2opmd -p /path/to/epoch_run -o /path/to/series

# check every number against the original SDF files
python3 bench/epoch-lwfa/validate_conversion.py --sdf-dir /path/to/epoch_run \
    --series /path/to/series
```

```python
import openpmd_api as io
series = io.Series("/path/to/series", io.Access.read_only)  # give the folder
it = series.iterations[200]              # 200 = the EPOCH step number
Ex = it.meshes["E"]["x"]                 # field, Yee shift in Ex.position
px = it.particles["electron"]["momentum"]["x"]   # u = p/(m_e c), see above
```

## Which page do I need?

| you want to… | read |
| :--- | :--- |
| build it and convert your first run | [Quickstart](quickstart.md) |
| know where each EPOCH quantity ends up | [Data model & units](mapping.md) |
| see every command-line option | [Command line](cli.md) |
| convert a large run, step by step | [Converting a run](converting.md) |
| understand why it is fast (with pictures) | [Parallelism & speed](parallelism.md) |
| run it on a cluster | [HPC playbook](hpc.md) |
| prove the output is correct | [Validation](validation.md) |
| fix a strange message, check limits | [FAQ & limitations](faq.md) |

## Where the code is

Source code: <https://github.com/denisbertini/sdf2opmd>. The campaign report
with all test results and speed numbers is `REPORT.md` in that repository.
These pages describe only behavior that was built, run and tested.
