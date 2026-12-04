# Data model & units

This page shows where each EPOCH quantity goes, and what the units mean
when you analyze the data. All of it was checked against the source code
and a 100-dump test campaign.

## The mapping

| EPOCH SDF | openPMD object | notes |
| :--- | :--- | :--- |
| `ex, ey, ez` | vector mesh record **`E`** (`x`,`y`,`z`) | Yee shift → `position`; unit dimension of E |
| `bx..bz` / `jx..jz` | vector records **`B`** / **`J`** | same |
| other fields (`rho`, `ekbar`, `number_density`, …) | one scalar record each, same name | `rho*` gets the charge-density dimension; two same-named vector sets on *different* meshes are renamed `<record>_<mesh_id>` |
| mesh grids | `grid_spacing`, `grid_global_offset`, axis labels | full axis arrays (even non-uniform ones) as `sdf_axis_<label>` attributes |
| `x/y/z/<spec>` (old EPOCH: `_spec`) | particle **`position`** `{x,y,z}` | grouped per species |
| `px/py/pz/<spec>` | particle **`momentum`** `{x,y,z}` | ⚠ normalized, see below |
| `vx/vy/vz/<spec>` | particle **`velocity`** `{x,y,z}` | |
| `weight/<spec>`, `w/<spec>` | particle **`weighting`** | macroparticle weight |
| `id/<spec>` | particle **`id`** | integers kept |
| any other particle variable | one scalar record each, same name | your custom diagnostics survive |
| header `step` / `time`, constant `dt` | iteration **index** / `time` / `dt` | the iteration key is the **EPOCH step number**, not the file number |
| `constant` / `namevalue` | iteration attributes `sdf_<name>` | also `sdf_source` = the original file path |
| `run_info`, `cpu/…`, `stations`, data blocks, stitched tensors, materials | — | skipped, but each skip prints one line (v1 scope) |

Both EPOCH naming styles work automatically: modern `px/electron` and old
`px_electron` end up in the same species group.

## Units: written down, never changed

EPOCH data is already SI. The converter **changes no numbers** — that is
what makes the exact-match test possible. So:

* `unitSI = 1.0` for standard records and for time.
* `unitDimension` is filled for records the tool knows: E, B, J, `rho*`,
  `position`, `momentum`, `velocity`, `mass`.
* Unknown records make no unit claim. Read their `sdf_units` attribute.

??? warning "Momentum is $p / (m_e c)$ — the one place to be careful"
    EPOCH stores per-macroparticle momentum divided by the electron rest
    momentum, and sdf2opmd keeps the stored values unchanged. In Python:

    ```python
    gamma = np.sqrt(1 + px**2 + py**2 + pz**2)      # correct as-is
    p_SI  = px * 2.73092453e-10                     # kg m/s, if you need it
    ```

    A spectrum of raw `px` is in units of $m_e c$ (or energies in $m_e c^2$)
    — handy in laser-plasma physics, wrong if you assume SI. Weights belong
    to counts and charge, never to momenta: $u$ is per macroparticle, not
    scaled by $w$.

## Provenance attributes

Every converted object keeps its SDF metadata, so you can always check
where a value came from:

| attribute | on what | meaning |
| :--- | :--- | :--- |
| `sdf_id` | mesh/particle record | original SDF block id |
| `sdf_units` | record | raw SDF unit string |
| `sdf_stagger` | record | raw SDF stagger code |
| `sdf_multiplier` | record | SDF display multiplier (data is *not* scaled by it) |
| `sdf_mesh_id`, `sdf_nonuniform_grid`, `sdf_grid_dtype` | mesh | grid reference and type |
| `sdf_axis_<label>` | mesh | full axis arrays (non-uniform grids) |
| `sdf_species` | particle group | species id in the file |
| `sdf_source` | iteration | which `.sdf` file this iteration came from |
| `sdf_<name>` | iteration | every run constant / name-value (e.g. `sdf_dt`) |

## Grids and the Yee stagger

Each mesh gives its records `grid_spacing`, `grid_global_offset` and axis
labels. If the grid is non-uniform, `sdf_nonuniform_grid=1` and the exact
axis arrays are attached as `sdf_axis_<label>`.

SDF stores the Yee shift as a bit code: bit *d* set means "half a cell off
along axis *d*". The converter turns this into the openPMD `position`
vector that tools understand:

| SDF stagger | openPMD `position` | typical physics |
| :--- | :--- | :--- |
| node-centred (all bits set) | all `0.0` | potentials, node densities |
| cell-centred (no bits) | all `0.5` | `rho`, energy densities |
| one axis bit set | `0.5` on that axis | Yee fields: `Ex` is off in *x* only, … |

Tools that know `position` (ParaView pipelines, openPMD-viewer `gather`,
yt) interpolate for you. If your tool does not, use the raw values plus
this table. The original `sdf_stagger` code is always stored too.

## One folder per dump — what readers must know

Each dump becomes its own `simData_<step>.bp` **folder** (BP5 folders, not
files). Give readers the **series folder**: `io.Series("/path/to/series")`,
or the pattern `simData_%T.bp`. Pick a step with its number:
`s.iterations[653]`. There is never anything to merge or unpack.
