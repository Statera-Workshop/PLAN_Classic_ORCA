# PLAN_Classic_ORCA

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `interaction_coordination.multi_robot_coordination` |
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
| Data | simulated disc agents exchanging places |
| Verdict | **pass** - above straight preferred velocities |
| Metric | collision-free arrival rate (scenes) = **0.925** (reference: chance / trivial baseline = 0.0) |
| Compute | CPU, seed 777 |
| Seed repeats (778-781) | 4/4 pass |


## Notes

ORCA (van den Berg et al. 2011), own Python port of the 2D linear programs, horizon 4 s, no static obstacles; 40 scenes, 16 agents, agents arrived 1.000, smallest centre distance 0.592 m (contact 0.6 m), mean finish 17.4 s; 7 s CPU; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/nb_plan.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/nb_plan.py --model orca
python - <<'EOF'
import json; print(json.load(open("runs/nbp_orca/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
