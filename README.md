# A Room-Ladder Memetic Cuckoo Catfish Optimizer for Stochastic Bi-Objective Operating Room Scheduling with Surgeon Preferences and Collaborative Surgeries

[![tests](https://github.com/OWNER/room-ladder-memetic-cco/actions/workflows/tests.yml/badge.svg)](https://github.com/OWNER/room-ladder-memetic-cco/actions)
![python](https://img.shields.io/badge/python-3.9%2B-blue) ![license](https://img.shields.io/badge/license-MIT-green)

Reference implementation of a **room-ladder memetic Cuckoo Catfish Optimizer (CCO)** for the stochastic bi-objective
operating-room (OR) scheduling problem of Azab, Eltawil & Gheith (2025): minimise the expected operating cost
(overtime, idle time, opening cost) and maximise surgeon satisfaction, under lognormal surgery durations (SAA, `W = 50`),
collaborative surgeries, surgeon-specific OR preferences, turnover and surgeon breaks, unavailability windows and
requested start times / ORs.

Instead of calling an exact solver repeatedly (the epsilon-constraint scheme of the reference paper), the method traces the
**whole Pareto front inside one budget-capped metaheuristic run** and independently verifies every reported schedule against
the constraints of the exact SAA model.

> **Data privacy.** The benchmark instances are private and are **not** in this repository. `.gitignore` blocks
> `data/*.xlsx` and `Instance_*.xlsx`. The tests and demos run on a built-in *synthetic* instance generator.
> Your Instance 1 plugs in through one path (see [Run on Instance 1](#run-on-instance-1-private)).

## Why a "room ladder"?

For any feasible schedule, `cost = 2·Σ_open(d_k − e_k) − L + 2·E[overtime]`, where `L` is the (constant) expected total
surgery duration. The cost frontier is therefore a **staircase in the number of open rooms R**: moving a surgery between open
rooms changes nothing unless it empties a room. A population search on random keys is blind on those plateaus and keeps too
many rooms open. The ladder turns `R` into an explicit search dimension:

```
 stage 0           ladder (beam search over room subsets)                 completion
 ┌────────────┐    R rooms ──close 1 room, repair, exact-evaluate──▶ R−1 rooms ──▶ …     ┌──────────────────────────┐
 │ preference-│    per room set (masked decoder):                                         │ Alg. 2 endpoint (min cost)│
 │ oriented   │──▶   max-preference memetic solve                                    ──▶  │ Alg. 3 endpoint (max pref)│
 │ feasible   │      min-cost-under-preference-floor memetic solve                        │ Alg. 1 ε-constraint sweep │
 │ start      │    memetic = [CCO round → guided local search] × rounds                   └────────────┬─────────────┘
 └────────────┘    neighbourhoods: close-room · relocate · swap · re-sequence                         ▼
                   (picked by a discounted Thompson-sampling bandit)             re-evaluate + independently verify
                                                                                  + strict Pareto filter  →  archive
```

Everything runs under **one hard evaluation cap** (default `10 × pop × (1 + max_iter) = 120 000`), identical for every
compared method, enforced by a counting wrapper. See [`docs/algorithm.md`](docs/algorithm.md) for the details.

## Install

```bash
git clone https://github.com/OWNER/room-ladder-memetic-cco.git
cd room-ladder-memetic-cco
pip install -e ".[dev]"      # numpy, pandas, scipy, openpyxl, matplotlib, joblib, numba
pytest -q                    # ~10 s
```

`numba` gives the compiled evaluator (about 30× faster on the small demo instance). Without it the code falls back to the exact pure-Python evaluator
and tells you so; results are identical, only far slower.

## Quick start (synthetic data, ~10 s)

```bash
python examples/quickstart_synthetic.py
```

or from Python:

```python
from rlmcco import generate_synthetic_instance, load_problem, run_hybrid_full_v2, settings

prob = load_problem(generate_synthetic_instance("data/demo.xlsx"), instance_id=None)
cfg  = dict(settings.HYBRID_CFG, max_iter=1000)          # cap = 10 * 6 * 1001 evaluations
out  = run_hybrid_full_v2(prob, instance_id=0, run_id=0, cfg=cfg)

for a in out["archive"]:                                  # verified, non-dominated schedules
    print(a["open_ORs"], "rooms | cost", round(a["cost"]), "| preference", a["preference"])
```

## Run on Instance 1 (private)

Copy your workbook to `data/Instance_1.xlsx` (git-ignored), then

```bash
python examples/run_instance_1.py                    # 5 runs, full 120 000-evaluation cap
python examples/run_instance_1.py --runs 30          # the 30-run protocol of the article
python examples/run_instance_1.py --methods hybrid,pure_cco,nsga2,no_ladder,no_memetic,random_operator --jobs 4

# equivalent CLI
python -m rlmcco solve --instance data/Instance_1.xlsx --instance-id 1 --runs 5 --out results/instance_1
```

`--instance-id 1` audits the workbook against Table 5 of the article (surgeon / surgery / CS counts, preference counts,
requested OR / start) and overlays the published Gurobi-SAA points (Tables 6 and 7) in the figure and the gap table. For your
own instances omit it.

Outputs in `results/<name>/`: `tables/run_summary.csv`, `tables/pareto_points.csv`, `tables/indicators.csv` (HV ratio, IGD+),
`tables/endpoints_vs_gurobi.csv`, `pareto_fronts.png`, and a resumable per-run `cache/` (re-launching a stopped study only
runs what is missing).

## Methods you can compare (same seeds, same cap, same verifier)

`hybrid` (full method, init-v2) · `hybrid_v1` · `pure_cco` · `nsga2` · `no_memetic` · `no_ladder` · `random_operator`

## Repository layout

```
rlmcco/
  settings.py   all defaults (CCO config, hybrid parameters, seeds, Table 5)      ladder.py    cost identity, masked decoder, repair, dispatch
  data.py       workbook loader + Table 5 audit                                   memetic.py   eval counter / hard cap, moves, bandit, memetic solve
  problem.py    decoder + exact SAA evaluator (Python + numba kernel)             hybrid.py    stage 0 + ladder + bi-objective completion (v1, v2)
  cco.py        Cuckoo Catfish Optimizer engine                                   baselines.py pure-CCO pipeline, NSGA-II
  fitness.py    Deb-rule fitness, pure-CCO Algorithms 2 and 3                     study.py     multi-run driver, caching, CSV export
  verify.py     independent constraint verifier                                   analysis.py  HV / IGD+, Gurobi gaps, Wilcoxon / Cliff / Holm
  pareto.py     Pareto helpers, hypervolume, IGD+                                 viz.py       Pareto plot, OR Gantt chart
  reference.py  published Gurobi-SAA values (Tables 6-7)                          synthetic.py synthetic instance generator
examples/  quickstart_synthetic.py · run_instance_1.py        tests/  pytest suite        docs/algorithm.md
```

## Reproducibility

* Every run seed is derived with `numpy.random.SeedSequence([MASTER_SEED, instance, run, stream])`; the seed does not
  depend on the method. `settings.MASTER_SEED` (default `20261025`) or `--seed` changes the whole study.
* The same `(instance, run)` gives bit-identical results (tested).
* The CCO configuration and hybrid parameters are the untuned values of `rlmcco/settings.py`.
* Record `rlmcco.data.file_md5(path)` of every workbook next to your results.

## Results reported in the manuscript (private benchmark, 10 instances × 30 runs)

These numbers come from the article, not from this repository (the instances are not distributed):

| | hybrid | pure CCO |
|---|---|---|
| mean HV ratio / IGD+ (common reference front) | **0.78 / 0.12** | 0.13 / 0.83 |

The hybrid is better in ≥ 29/30 paired runs on every instance. Removing the ladder or the memetic search lowers the mean HV
by 0.21 / 0.25; a pure CCO given 1.5× the effort or an NSGA-II on the same decoder does not catch up. **No detectable effect
of the bandit** was found against random or static operator choice, so the operator bandit is reported as a diagnostic and not
as a credited component. See Section 4 of the manuscript for the caveats (Instance 3 is not comparable with the published
Gurobi values; SAA costs are in-sample).

## Citation

See [`CITATION.cff`](CITATION.cff). Please also cite the reference model:
R. Azab, A. Eltawil, M. Gheith, *A bi-objective stochastic model for operating room scheduling considering surgeons'
preferences and collaborative surgeries*, Decision Analytics Journal 14 (2025) 100544, https://doi.org/10.1016/j.dajour.2024.100544.

## License

MIT (see `LICENSE`). Change it before publishing if your institution requires another licence.
