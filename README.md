# DIKWP Algorithm LearnLab V1

Created by Yucong Duan (段玉聪).

A standalone, offline-first reference prototype for learning algorithms through problem modeling, state tracing, correctness, complexity, implementation, testing, counterexamples, experiments, and transfer.

## Proposed Chinese name

DIKWP算法思维、复杂度与证明实验工作台

## Quick start

Open `index.html` in a modern browser. No server, database, model API, account, or network is required.

Optional local Python checks:

```bash
python run_demo.py examples/sample_learner.json --out outputs
python -m unittest discover -s tests -v
python static_boundary_audit.py
```

## Main modules

1. Learner diagnosis and M0–M5 roadmap
2. DIKWP algorithmic-thinking loop
3. Complexity growth and empirical analysis lab
4. Sorting, graph, and dynamic-programming visualizers
5. Problem-to-paradigm strategy router
6. Loop-invariant and correctness-proof workbench
7. Reference code and self-tests
8. Debugging clinic and minimal counterexamples
9. Challenge Bank
10. Learning Evidence Ledger
11. Spaced review and practice planning
12. Authentic assessment and oral defense
13. AI tutor transparency and academic-integrity controls
14. Teacher/curriculum governance
15. Learning-risk simulation
16. Algorithm Learning Passport

## Learning principle

The system does not equate algorithm learning with memorizing templates or accumulating accepted-problem counts. A strong evidence chain connects:

- problem and input modeling
- state and invariant
- algorithm/data-structure choice
- correctness proof
- time and space analysis
- implementation and tests
- counterexamples and debugging
- empirical performance
- explanation and transfer to unfamiliar problems

## Prohibited uses

Do not use this prototype to automatically:

- admit, reject, rank, discipline, or certify learners
- predict employment or research potential
- assign high-stakes final grades without human review
- infer intelligence, personality, disability, or “algorithm talent”
- treat AI-generated code or explanations as evidence without verification
- execute untrusted arbitrary code in the browser

## Research basis

The roadmap is aligned with the topic structures and learning goals of official resources such as MIT OpenCourseWare 6.006 and 6.046J, Princeton's Algorithms booksite, ACM/IEEE-CS/AAAI CS2023 Algorithmic Foundations, and NUS VisuAlgo. These sources emphasize computational-problem modeling, data structures, algorithmic paradigms, performance analysis, correctness, and interactive visualization.

## DIKWP lineage

This package is a new algorithm-learning reference prototype for the Yucong Duan DIKWP ecosystem. It applies DIKWP-Mesh-style Evidence Ledger, Residual, Kill/Recovery, and human-review principles to algorithm education.
