# CTRL_Classic_DWA

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `control.reference_tracking` |
| Learning paradigm (method) | non_learning |
| Role | non-learning baseline (counted apart from the models, decision 41) |
| weights_origin | not_applicable (non-learning) |
| evidence_level | not_applicable |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 5).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | non-learning algorithm |
| Data | simulated unicycle robot among disc obstacles |
| Verdict | **pass** - above go-to-goal without avoidance |
| Metric | collision-free goal rate = **0.98** (reference: chance / trivial baseline = 0.4) |
| Compute | CPU, seed 777 |
| Seed repeats (778-781) | 4/4 pass |


## Notes

Dynamic Window Approach (Fox et al. 1997): own Python implementation, 9 x 21 velocity samples, 2 s circular-arc roll-out, admissible-velocity test; score = goal distance + 0.5 heading + 0.3 clearance + 0.1 speed (the paper scores heading, distance and speed only); no global plan and no recovery behaviour, so dead ends end as time-outs; not the Nav2 DWB plugin; 100 scenes, DWA {'reached': 98, 'timeout': 2}, go-to-goal {'collision': 60, 'reached': 40}, mean time 10.3 s; 4 s CPU; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/nb_ctrl.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/nb_ctrl.py --model dwa
python - <<'EOF'
import json; print(json.load(open("runs/nbc_dwa/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
