# Data model & units

How EPOCH SDF content becomes openPMD objects, and what the units mean when
you analyze. Everything here is verified against the converter source and a
100-dump physics campaign.

## Mapping table

| EPOCH SDF | openPMD object | notes |
| :--- | :--- | :--- |
| `ex, ey, ez` | vector mesh record **`E`** (`x`,`y`,`z`) | Yee stagger → `position`; electric-field `unitDimension` |
| `bx..bz` / `jx..jz` | vector records **`B`** / **`J`** | same treatment |
| any other field (`rho`, `ekbar`, `number_density`, …) | scalar mesh record under its own name | `rho*` gets charge-density dimension; duplicate vector sets on *different* meshes disambiguate as `<record>_<mesh_id>` |
| mesh grids | `grid_spacing`, `grid_global_offset`, axis labels | full axis arrays (incl. non-uniform) as `sdf_axis_<label>` attributes |
| `x/y/z/<spec>` (older EPOCH: `_spec`) | particle **`position`** `{x,y,z}` | grouped per species |
| `px/py/pz/<spec>` | particle **`momentum`** `{x,y,z}` | ⚠️ normalized, see below |
| `vx/vy/vz/<spec>` | particle **`velocity`** `{x,y,z}` | |
| `weight/<spec>`, `w/<spec>` | particle **`weighting`** | macroparticle weight |
| `id/<spec>` | particle **`id`** | integer values preserved |
| any other particle variable | same-named scalar particle record | custom diagnostics survive |
| header `step` / `time`, constant `dt` | iteration **index** / `time` / `dt` | the iteration key is the **EPOCH step number**, not the file index |
| `constant` / `namevalue` | iteration attributes `sdf_<name>` | includes `sdf_source` = original file path |
| `run_info`, `cpu/…`, `stations`, datablocks, stitched/contiguous tensors, materials | — | reported and skipped (v1 scope), never fatal |

Species grouping understands both naming generations automatically: modern
`px/electron` and pre-1.3 `px_electron` land in the same group.

## Units: declared, never rescaled

EPOCH stores values in SI. The converter **changes no numbers** — that is
what makes the bit-exact gate possible. Consequently:

* `unitSI = 1.0` for standard records and iteration time.
* `unitDimension` is set from the openPMD standard for the records it
  recognizes: E, B, J, `rho*`, `position`, `momentum`, `velocity`, `mass`.
* Unknown records carry no dimension claim — read their SDF provenance
  attributes instead (next subsection).

??? warning "Momentum is $p / (m_e c)$ — the one place SI needs care"
    EPOCH writes per-macroparticle momenta **normalized to the electron
    rest momentum**, and sdf2opmd preserves them unchanged. In Python:

    ```python
    gamma = np.sqrt(1 + px**2 + py**2 + pz**2)      # correct
    p_SI  = px * 2.73092453e-10                     # kg m/s, if you need it
    ```

    A temperature or spectrum computed from raw `px` *is* in units of
    $m_e c^2$ — convenient for laser-plasma physics, wrong if assumed SI.
    Weights multiply counts and charge, **never** momenta: $u$ is stored per
    macroparticle, unscaled by $w$.

## Provenance attributes

Every converted object keeps the original SDF metadata for auditability:

| attribute | attached to | meaning |
| :--- | :--- | :--- |
| `sdf_id` | mesh record, particle record | original SDF block id |
| `sdf_units` | record | raw SDF unit string(s) |
| `sdf_stagger` | record | raw SDF stagger bitfield |
| `sdf_multiplier` | record | SDF display multiplier (informational; data not scaled) |
| `sdf_mesh_id`, `sdf_nonuniform_grid`, `sdf_grid_dtype` | mesh | grid reference and character |
| `sdf_axis_<label>` | mesh | full axis arrays (non-uniform grids included) |
| `sdf_species` | particle group | source species id |
| `sdf_source` | iteration | path of the `.sdf` file this iteration came from |
| `sdf_<name>` | iteration | every `constant`/`namevalue` run parameter (e.g. `sdf_dt`) |

## Geometry and Yee staggering

Each SDF mesh contributes `grid_spacing`, `grid_global_offset` and axis
labels to its records; when the mesh is non-uniform, `sdf_nonuniform_grid=1`
plus the explicit `sdf_axis_<label>` arrays carry the grid exactly.

The SDF stagger bitfield (bit *d* set = face-centred half a cell along
axis *d*) is translated into the standard openPMD mesh `position` vector:

| SDF stagger | openPMD `position` | physics |
| :--- | :--- | :--- |
| node-centred (all bits set) | all `0.0` | e.g. potentials, density at nodes |
| cell-centred (no bits) | all `0.5` | e.g. `rho`, energy densities |
| face-centred per axis | `0.5` on those axes | Yee: `Ex` off in *x* only, etc. |

Tools that understand `position` (ParaView pipelines, openPMD-viewer
`gather`, yt) interpolate correctly on their own; tools that do not can use
the raw values plus this table. The unmodified `sdf_stagger` code is always
present for checks.

## What "file-based series" means for readers

Each dump converts to one `simData_<step>.bp` **directory** (ADIOS2 BP5
iterations are directories, not files). Readers take the **series
directory** (`io.Series("/path/to/series")`) or the explicit pattern
`simData_%T.bp`; iteration access uses the EPOCH step number:
`s.iterations[653]`. There is nothing to merge or untar, ever.
