# sdf2opmd

**sdf2opmd** converts [EPOCH](https://github.com/epochpic/epoch) simulation
dumps (`.sdf`, the [Self-Describing Format](https://wwarwick.github.io/www-sdf/))
into the community-standard [openPMD](https://www.openpmd.org) format written
through ADIOS2 BP5. Your EPOCH runs then load directly in the modern openPMD
tool chain — **openpmd-api (Python), openPMD-viewer, yt, VisualPIC,
ParaView** — with no merge step and no post-processing glue.

It is a single MPI program built for production Particle-in-Cell output:
multi-gigabyte 1D–3D dumps are streamed in parallel over MPI-IO into **one
self-describing iteration file per dump**, reaching ~1 GB/s aggregate on
Lustre with embarrassingly parallel worker groups.

!!! tip "Never silently wrong"
    Every value is written **bit-for-bit as EPOCH stored it** (float32 stays
    float32, int64 ids stay int64), and the repository ships two independent
    validation gates — element-wise bit-exactness and end-to-end physics
    invariants — that turn "I trust the converter" into "I measured it".
    A real 100-dump, 350 GB laser-wakefield campaign passed **100/100 on
    both**.

## Why convert at all?

| without conversion | with the openPMD series |
| :--- | :--- |
| custom SDF readers per tool, or EPOCH's own plotter | one standard format, every openPMD-aware tool |
| per-file Python loops, single core, gigabytes through one process | MPI-parallel streaming conversion, ~1 GB/s on the cluster |
| grid/stagger conventions implicit in EPOCH | explicit `grid_spacing` / `position` metadata, Yee staggering machine-readable |
| "did the converter drop something?" unverifiable | rtol-0 + physics-invariant gates with printed verdicts |

## What you are guaranteed

* **Bit-exact physics data** — no rescaling, no dtype changes, no hidden
  transposes; validated to rtol = 0 against the originals.
* **Geometry exactly preserved** — `grid_spacing`, `grid_global_offset`,
  axis labels, non-uniform axes, and the Yee sub-cell stagger of every field,
  translated into the standard openPMD mesh `position` (cell-centred fields
  get the ½-cell offsets, node-centred get 0) so visualization places fields
  correctly.
* **Units documented, never altered** — EPOCH stores SI values, so
  `unitSI = 1.0` is declared and the openPMD `unitDimension` is filled for
  known records (E, B, J, ρ, position, momentum, velocity, mass). The raw SDF
  unit strings and stagger codes ride along as `sdf_*` attributes.
* **Nothing dropped quietly** — every SDF block is converted or reported and
  skipped with a one-line note.

??? warning "The one physics trap: EPOCH momenta are normalized"
    EPOCH stores per-macroparticle momentum as $u = p / (m_e c)$, and
    sdf2opmd keeps those values **unchanged**. So compute
    $\gamma = \sqrt{1 + p_x^2 + p_y^2 + p_z^2}$ directly, and multiply by
    $m_e c = 2.731\times10^{-10}$ kg m/s only if you need SI momentum.
    Details in [Data model & units](mapping.md).

## 60-second tour

```sh
# inspect what a dump contains (no conversion)
sdf2opmd --info -p /path/to/epoch_run -f 0000.sdf

# convert a whole run with 48 ranks
mpirun -n 48 sdf2opmd -p /path/to/epoch_run -o /path/to/series

# verify every number against the SDF originals
python3 bench/epoch-lwfa/validate_conversion.py --sdf-dir /path/to/epoch_run \
    --series /path/to/series
```

```python
import openpmd_api as io
series = io.Series("/path/to/series", io.Access.read_only)   # the directory
it = series.iterations[200]              # key = EPOCH step number
Ex = it.meshes["E"]["x"]                 # Yee stagger in Ex.position
px = it.particles["electron"]["momentum"]["x"]   # u = p/(m_e c)
```

## Where to go next

| you want to… | go to |
| :--- | :--- |
| build it and convert your first run | [Quickstart](quickstart.md) |
| understand the EPOCH→openPMD data model and units | [Data model & units](mapping.md) |
| full option reference | [Command line](cli.md) |
| convert a big campaign on a cluster | [Converting a run](converting.md), [HPC playbook](hpc.md) |
| prove the output correct | [Validation](validation.md) |
| fix an odd message or check limits | [FAQ & limitations](faq.md) |

## Provenance

Converter source: <https://github.com/denisbertini/sdf2opmd>. The full
LRZ-Orion campaign report (validation gates, benchmark table: shards
**1058 MB/s** vs single-world 426 vs striped 267) ships as `REPORT.md` in
the repository. These pages are its user-facing counterpart: everything here
describes behavior verified against the source and the campaign.
