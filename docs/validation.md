# Validation

"Did the conversion keep my physics?" is answered at three levels. All
test programs are in the repository. Each one prints a verdict — and this
page also teaches the more important skill: **checking that the test
looked at your data.**

## Level 1 — build test (automatic)

```sh
ctest --test-dir build
```

Small test dumps (3D and 2D) are created by an **independent Python SDF
writer** (`scripts/make_fixture.py` — deliberately not the C library the
converter uses). They are converted with 3 ranks and with 2 ranks, read
back, and compared field by field against the known truth. This proves
there are no index, order or grouping mistakes, and that the result does
not depend on the rank count.

## Level 2 — exact match on *your* data

```sh
python3 bench/epoch-lwfa/validate_conversion.py --sdf-dir /path/to/epoch_run \
    --series /path/to/series [--sdfdump ./build/sdfdump] [--rtol 0]
```

For every file: each field, each axis, each particle array and id is read
from the SDF and from the output, and compared **exactly (rtol = 0)**.
Missing data is a FAIL on both sides, never a silent skip. Output: one
line per file, and at the end

```
files=100  failed_files=0  peak_rss_one_file=45983 MiB
VALIDATION PASSED (all files)
```

Cost: about one minute per big dump, one process. On clusters,
`scripts/validate_all.sh` splits the files over tasks and prints a
`== config:` header (read the next sections).

## Level 3 — physics from both sides

```sh
sbatch --export=ALL,DATA=/path/to/epoch_run,SERIES=/path/to/series,PAT='*.sdf' \
    scripts/analyze_physics.sh
```

The same physical quantities are computed **twice, by completely different
readers** — from the SDFs (`analyze_sdf.py` or the fast C++ `sdfstats`)
and from the output (`analyze_openpmd.py` with openpmd-api) — then
compared per iteration at rtol 1e-12:

* **Fields**: sums per component, $\sum|E|^2$, $\sum|B|^2$, peak values and
  where they sit, NaN counts.
* **Particles**: macroparticle count $N$, $\sum w$, weighted centroids and
  sizes, max $|\vec p|$, γ statistics ($\gamma=\sqrt{1+p^2}$, EPOCH
  normalization).

Every checkpoint must print `iteration N: IDENTICAL (rtol 1e-12)`, and a
final line counts them. This level catches mistakes that would fool a
single reader stack on both sides.

## How to trust a PASS (read this twice)

!!! danger "Check the test, then believe the result"
    1. **Config header.** Each test job starts with
        `== config: DATA=… SERIES=… PAT=… RTOL=…` and
        `== inputs: N SDF file(s); M iteration(s) in series`. Read it in
        the first minute. A test aimed at the wrong folder prints a PASS
        just as politely as one aimed at yours.
    2. **The count.** `100 iteration(s) match` — when you have 100 dumps,
        not 90. (Real story: an `--export` option placed *after* the
        script name was dropped by `sbatch`; the test ran with defaults
        and passed over the wrong series. Only the number 90 gave it
        away.)
    3. **Completeness lines.** `note: skipped block …` is fine. `MISSING`
        or `FAIL` is not, and the exit code says so too.

## Measured record

A real campaign (LRZ Orion, 100-dump laser-wakefield run, 1081×226×226
grid, 5.4×10⁸ electrons in every field dump, ~350 GB output):

| test | what it covered | result |
| :--- | :--- | :--- |
| exact match (rtol 0) | every file, every array | 100 / 100, 0 failures |
| physics (rtol 1e-12) | all iterations, both readers | `100 iteration(s) match` |

Both runs are reproducible with the commands above; the full write-up is
`REPORT.md` in the repository.

??? note "What the tests do NOT cover"
    Only converted data is compared. Skipped blocks (`run_info`, `cpu/…`,
    stations, stitched tensors — see [FAQ](faq.md)) are checked only at
    the level "was it skipped and reported". Physics data — fields, grids,
    species arrays, ids — is fully tested.
