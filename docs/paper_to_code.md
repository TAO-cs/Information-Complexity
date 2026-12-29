# Manuscript 49 crosswalk

Analytical entries point to the displayed statement. Numerical examples test special cases only. For table source keys see data/observations, the replay CSV files and results/expected. Figure inputs are in experiments/figures.

| Paper item | Description | Source file | Function | Input | Output | Test | Status |
|---|---|---|---|---|---|---|---|
| Eq. 1 | Signed filter | src/ranking_certification/theory.py | conflict, colors | finite scores | edges and colors | reproduce_theory.py | finite illustration |
| Eq. 2 | Conflict coloring | src/ranking_certification/theory.py | conflict, colors | finite scores | edges and colors | reproduce_theory.py | finite illustration |
| Eq. 3 | Limiting slopes | docs/mathematical_notation.md | eq:kappa | main p. 4 | Eq. 3 | analytical | analytical result |
| Eq. 4 | Local bit lower bound | docs/mathematical_notation.md | eq:main-1 | main p. 4 | Eq. 4 | analytical | analytical result |
| Eq. 5 | Global cover | docs/mathematical_notation.md | eq:main-2 | main p. 4 | Eq. 5 | analytical | analytical result |
| Eq. 6 | Local separation | docs/mathematical_notation.md | eq:local-separation | main p. 5 | Eq. 6 | analytical | analytical result |
| Eq. 7 | Change in MSE | src/ranking_certification/certify.py | evaluate, support, lse | visible logits, bytes | guarded directions | verify.py example | L3 application |
| Eq. 8 | Anchor center | src/ranking_certification/certify.py | evaluate, support, lse | visible logits, bytes | guarded directions | verify.py example | L3 application |
| Eq. 9 | Affine score | src/ranking_certification/certify.py | evaluate, support, lse | visible logits, bytes | guarded directions | verify.py example | L3 application |
| Eq. 10 | Energy ball | src/ranking_certification/codecs.py | energy_only | direction, energy | width | tests/test_cpu.py | component |
| Eq. 11 | Projection interval | src/ranking_certification/measured.py | de | graph outputs | score interval | reproduce_measured.py | L3 |
| Eq. 12 | Two-scale query | docs/mathematical_notation.md | eq:family | main p. 6 | Eq. 12 | analytical | analytical result |
| Eq. 13 | Translation condition | docs/mathematical_notation.md | eq:bias | main p. 6 | Eq. 13 | analytical | analytical result |
| Eq. 14 | Two-scale complexity | src/ranking_certification/theory.py | two_scale | gamma, epsilon | finite bounds | reproduce_theory.py | finite illustration |
| Eq. 15 | Projected gauge | docs/mathematical_notation.md | eq:two-scale-norm | main p. 6 | Eq. 15 | analytical | analytical result |
| Eq. 16 | Pairwise gauge | docs/mathematical_notation.md | eq:main-10 | main p. 6 | Eq. 16 | analytical | analytical result |
| Eq. 17 | Gauge equivalence | docs/mathematical_notation.md | eq:equivalence | main p. 6 | Eq. 17 | analytical | analytical result |
| Eq. 18 | Separating query | docs/mathematical_notation.md | eq:separation | main p. 6 | Eq. 18 | analytical | analytical result |
| Eq. 19 | Rank counterexample | docs/mathematical_notation.md | eq:rank-counter | main p. 7 | Eq. 19 | analytical | analytical result |
| Eq. 20 | Power scaling | docs/mathematical_notation.md | eq:scaling | main p. 7 | Eq. 20 | analytical | analytical result |
| Eq. 21 | Factored edge score | src/ranking_certification/theory.py | forests, contacts | edge sets | feasible ranks | verify_geometry.py and reproduce_theory.py | finite illustration |
| Eq. 22 | Edge coefficients | src/ranking_certification/theory.py | forests, contacts | edge sets | feasible ranks | verify_geometry.py and reproduce_theory.py | finite illustration |
| Eq. 23 | Forest rank | src/ranking_certification/theory.py | forests, contacts | edge sets | feasible ranks | verify_geometry.py and reproduce_theory.py | finite illustration |
| Eq. 24 | Interior and closed ranks | src/ranking_certification/theory.py | forests, contacts | edge sets | feasible ranks | verify_geometry.py and reproduce_theory.py | finite illustration |
| Eq. 25 | Contact lift | src/ranking_certification/theory.py | forests, contacts | edge sets | feasible ranks | verify_geometry.py and reproduce_theory.py | finite illustration |
| Eq. 26 | Tie amplitude | docs/mathematical_notation.md | eq:tie-root | main p. 8 | Eq. 26 | analytical | analytical result |
| Eq. 27 | Distance gradient | docs/mathematical_notation.md | eq:nearest | main p. 8 | Eq. 27 | analytical | analytical result |
| Eq. 28 | Variable packing | src/ranking_certification/theory.py | packing | margin | polygon count | reproduce_theory.py | finite illustration |
| Eq. 29 | Packing sandwich | docs/mathematical_notation.md | eq:main-16 | main p. 9 | Eq. 29 | analytical | analytical result |
| Eq. 30 | Sphere gap | src/ranking_certification/theory.py | packing | margin | polygon count | reproduce_theory.py | finite illustration |
| Eq. 31 | Box dimensions | docs/mathematical_notation.md | eq:boxdim | main p. 10 | Eq. 31 | analytical | analytical result |
| Eq. 32 | Three-stack score | src/ranking_certification/theory.py | sphere | h | gap and coefficient | test_forest | finite illustration |
| Eq. 33 | One-sided lower bound | src/ranking_certification/theory.py | sphere | h | gap and coefficient | test_forest | finite illustration |
| Eq. 34 | Contact gap | src/ranking_certification/theory.py | sphere | h | gap and coefficient | test_forest | finite illustration |
| Eq. 35 | Fractional slope | src/ranking_certification/theory.py | sphere | h | gap and coefficient | test_forest | finite illustration |
| Eq. 36 | Third stack bound | docs/mathematical_notation.md | eq:third-stack | main p. 11 | Eq. 36 | analytical | analytical result |
| Eq. 37 | Mixing matrix | docs/mathematical_notation.md | eq:mixmatrix | main p. 11 | Eq. 37 | analytical | analytical result |
| Eq. 38 | Coefficient map | docs/mathematical_notation.md | eq:main-19 | main p. 11 | Eq. 38 | analytical | analytical result |
| Eq. 39 | Quantized center | docs/mathematical_notation.md | eq:coordinate-center | main p. 13 | Eq. 39 | analytical | analytical result |
| Eq. 40 | Joint error width | docs/mathematical_notation.md | eq:joint-width | main p. 13 | Eq. 40 | analytical | analytical result |
| Eq. 41 | Star score | src/ranking_certification/star.py | compute | rank, exponent | counts and bytes | test_star | L4 finite |
| Eq. 42 | Star storage | src/ranking_certification/star.py | compute | rank, exponent | counts and bytes | test_star | L4 finite |
| Eq. 43 | Two-scale example | src/ranking_certification/theory.py | two_scale | gamma, epsilon | finite bounds | reproduce_theory.py | finite illustration |
| Eq. 44 | Grid sizes | src/ranking_certification/theory.py | two_scale | gamma, epsilon | finite bounds | reproduce_theory.py | finite illustration |
| Eq. 45 | Moment exponent | src/ranking_certification/codecs.py | enc, dec, prefix, interval | integer moments | packed bytes and intervals | verify_moments.py | post hoc replay |
| Eq. 46 | Non-nesting example | docs/mathematical_notation.md | eq:nonnested | main p. 16 | Eq. 46 | analytical | analytical result |
| Eq. 47 | Prefix index | src/ranking_certification/codecs.py | enc, dec, prefix, interval | integer moments | packed bytes and intervals | verify_moments.py | post hoc replay |
| Eq. 48 | Prefix interval | src/ranking_certification/codecs.py | enc, dec, prefix, interval | integer moments | packed bytes and intervals | verify_moments.py | post hoc replay |
| Eq. 49 | Error energies | src/ranking_certification/certify.py | evaluate, support, lse | visible logits, bytes | guarded directions | verify.py example | L3 application |
| Eq. 50 | Mandatory answer | src/ranking_certification/certify.py | evaluate, support, lse | visible logits, bytes | guarded directions | verify.py example | L3 application |
| Eq. 51 | Worst-case width | docs/mathematical_notation.md | eq:max-width | main p. 19 | Eq. 51 | analytical | analytical result |
| Eq. 52 | Centered interpolation | src/ranking_certification/certify.py | evaluate, support, lse | visible logits, bytes | guarded directions | verify.py example | L3 application |
| Eq. 53 | KL change | src/ranking_certification/certify.py | evaluate, support, lse | visible logits, bytes | guarded directions | verify.py example | L3 application |
| Eq. 54 | Feasible fiber | src/ranking_certification/witness.py | audit, scores | reference pair | collision and signs | verify_witnesses.py --all | L4 application |
| Eq. 55 | Fixed-record bound | src/ranking_certification/witness.py | audit, scores | reference pair | collision and signs | verify_witnesses.py --all | L4 application |
| Eq. 56 | A coverage bound | src/ranking_certification/witness.py | audit, scores | reference pair | collision and signs | verify_witnesses.py --all | L4 application |
| Eq. 57 | BC coverage bound | src/ranking_certification/witness.py | audit, scores | reference pair | collision and signs | verify_witnesses.py --all | L4 application |
| Eq. 58 | Answer set | docs/mathematical_notation.md | eq:answer-set | main p. 22 | Eq. 58 | analytical | analytical result |
| Eq. 59 | Extra bits | docs/mathematical_notation.md | eq:finite-5 | main p. 22 | Eq. 59 | analytical | analytical result |
| Eq. 60 | Finite table code | docs/mathematical_notation.md | eq:known-bound | main p. 22 | Eq. 60 | analytical | analytical result |
| Eq. 61 | Single parameter fits | docs/mathematical_notation.md | eq:one-parameter | main p. 25 | Eq. 61 | analytical | analytical result |
| Eq. 62 | Ridge fit | docs/mathematical_notation.md | eq:main-20 | main p. 25 | Eq. 62 | analytical | analytical result |
| Eq. 63 | Rank-four factors | docs/mathematical_notation.md | eq:svd | main p. 25 | Eq. 63 | analytical | analytical result |
| Eq. 64 | Mass criterion | docs/mathematical_notation.md | eq:mass-test | main p. 27 | Eq. 64 | analytical | analytical result |
| Eq. 65 | Edge exclusion | docs/mathematical_notation.md | eq:edge-exclude | main p. 27 | Eq. 65 | analytical | analytical result |
| Eq. 66 | Deployment contrast | src/ranking_certification/measured.py | de | graph outputs | score interval | reproduce_measured.py | L3 |
| Eq. 67 | Moving anchor | docs/mathematical_notation.md | eq:anchor-moving | main p. 29 | Eq. 67 | analytical | analytical result |
| Eq. 68 | Anchor drift | src/ranking_certification/measured.py | visible | per-graph outputs | distinct anchors | test_anchor_drift | inequality illustration |
| Eq. 69 | Translation identity | docs/mathematical_notation.md | eq:supplement-1 | main p. 30 | Eq. 69 | analytical | analytical result |
| Eq. 70 | Slope control | docs/mathematical_notation.md | eq:slope-control | main p. 30 | Eq. 70 | analytical | analytical result |
| Eq. 71 | Scale selection | docs/mathematical_notation.md | eq:lambda-control | main p. 30 | Eq. 71 | analytical | analytical result |
| Eq. 72 | Secondary projection | docs/mathematical_notation.md | eq:supplement-2 | main p. 30 | Eq. 72 | analytical | analytical result |
| Eq. 73 | Finite lower bound | src/ranking_certification/theory.py | two_scale | gamma, epsilon | finite bounds | reproduce_theory.py | finite illustration |
| Eq. 74 | Finite upper bound | src/ranking_certification/theory.py | two_scale | gamma, epsilon | finite bounds | reproduce_theory.py | finite illustration |
| Eq. 75 | Class-dependent action | docs/mathematical_notation.md | eq:class-action | main p. 30 | Eq. 75 | analytical | analytical result |
| Eq. 76 | Magnitude control | docs/mathematical_notation.md | eq:supplement-3 | main p. 31 | Eq. 76 | analytical | analytical result |
| Eq. 77 | Lift width | docs/mathematical_notation.md | eq:lift-width | main p. 31 | Eq. 77 | analytical | analytical result |
| Eq. 78 | Measured lower bound | docs/mathematical_notation.md | eq:supplement-4 | main p. 31 | Eq. 78 | analytical | analytical result |
| Eq. 79 | Factored contrast | src/ranking_certification/theory.py | forests, contacts | edge sets | feasible ranks | verify_geometry.py and reproduce_theory.py | finite illustration |
| Eq. 80 | Minimum norm lift | src/ranking_certification/theory.py | forests, contacts | edge sets | feasible ranks | verify_geometry.py and reproduce_theory.py | finite illustration |
| Eq. 81 | Forest radius | src/ranking_certification/theory.py | forests, contacts | edge sets | feasible ranks | verify_geometry.py and reproduce_theory.py | finite illustration |
| Eq. 82 | Local width | docs/mathematical_notation.md | eq:local-width | main p. 32 | Eq. 82 | analytical | analytical result |
| Eq. 83 | Local bits | docs/mathematical_notation.md | eq:supplement-7 | main p. 32 | Eq. 83 | analytical | analytical result |
| Eq. 84 | Support function | src/ranking_certification/certify.py | evaluate, support, lse | visible logits, bytes | guarded directions | verify.py example | L3 application |
| Eq. 85 | Intersection dual | src/ranking_certification/certify.py | evaluate, support, lse | visible logits, bytes | guarded directions | verify.py example | L3 application |
| Eq. 86 | Clipped optimizer | src/ranking_certification/certify.py | evaluate, support, lse | visible logits, bytes | guarded directions | verify.py example | L3 application |
| Eq. 87 | Softmax remainder | src/ranking_certification/certify.py | evaluate, support, lse | visible logits, bytes | guarded directions | verify.py example | L3 application |
| Eq. 88 | Signed support bound | src/ranking_certification/certify.py | evaluate, support, lse | visible logits, bytes | guarded directions | verify.py example | L3 application |
| Eq. 89 | Global and local bounds | docs/mathematical_notation.md | eq:kl-global-local | main p. 33 | Eq. 89 | analytical | analytical result |
| Eq. 90 | Attainability | docs/mathematical_notation.md | eq:kl-attain | main p. 33 | Eq. 90 | analytical | analytical result |
| Eq. 91 | Fractional threshold | docs/mathematical_notation.md | eq:precision-4 | main p. 33 | Eq. 91 | analytical | analytical result |
| Eq. 92 | Channel fit | docs/mathematical_notation.md | eq:fit-channel | experimental p. 1 | Eq. 92 | analytical | analytical result |
| Eq. 93 | Projection index | src/ranking_certification/codecs.py | quantized_projection | basis, residual | indices and energy | test_projection | component |
| Eq. 94 | Rounding width | src/ranking_certification/codecs.py | quantized_projection | basis, residual | indices and energy | test_projection | component |
| Eq. 95 | Explained energy | src/ranking_certification/codecs.py | quantized_projection | basis, residual | indices and energy | test_projection | component |
| Eq. 96 | Clipped update | docs/mathematical_notation.md | eq:newmethods-1 | experimental p. 4 | Eq. 96 | analytical | analytical result |
| Eq. 97 | Anchor offset | src/ranking_certification/measured.py | de | graph outputs | score interval | reproduce_measured.py | L3 |
| Eq. 98 | Reflection | src/ranking_certification/witness.py | audit, scores | reference pair | collision and signs | verify_witnesses.py --all | L4 application |
| Eq. 99 | Discrete dual | docs/mathematical_notation.md | eq:checks-1 | experimental p. 10 | Eq. 99 | analytical | analytical result |
| Eq. 100 | Index bound | docs/mathematical_notation.md | eq:offset | experimental p. 13 | Eq. 100 | analytical | analytical result |
| Eq. 101 | Index arithmetic | docs/mathematical_notation.md | eq:index-order | experimental p. 13 | Eq. 101 | analytical | analytical result |
| Eq. 102 | Rounding drift | docs/mathematical_notation.md | eq:index-drift | experimental p. 13 | Eq. 102 | analytical | analytical result |
| Eq. 103 | Integer lattice | src/ranking_certification/certify.py | evaluate, support, lse | visible logits, bytes | guarded directions | verify.py example | L3 application |
| Eq. 104 | Gradient error | src/ranking_certification/certify.py | evaluate, support, lse | visible logits, bytes | guarded directions | verify.py example | L3 application |
| Table 1 | Prior work | scripts/generate_tables.py | test | literature | table_1.csv and .tex | table_comparison.csv | descriptive |
| Table 2 | Notation | scripts/generate_tables.py | test | notation | table_2.csv and .tex | table_comparison.csv | descriptive |
| Table 3 | Decision criteria | scripts/generate_tables.py | test | criteria | table_3.csv and .tex | table_comparison.csv | descriptive |
| Table 4 | Panel sizes | scripts/generate_tables.py | test | queries+all+scores | table_4.csv and .tex | table_comparison.csv | L1 |
| Table 5 | Controlled star | scripts/generate_tables.py | test | star | table_5.csv and .tex | table_comparison.csv | L4 |
| Table 6 | Held-out direction | scripts/generate_tables.py | test | src/ranking_certification/replay_tables.py | table_6.csv and .tex | table_comparison.csv | L3 |
| Table 7 | Record alternatives | scripts/generate_tables.py | test | src/ranking_certification/replay_tables.py | table_7.csv and .tex | table_comparison.csv | L3 |
| Table 8 | Support ablation | scripts/generate_tables.py | test | ablation_replay.csv + abc_decisions.csv | table_8.csv and .tex | table_comparison.csv | L3 |
| Table 9 | A by stack pair | scripts/generate_tables.py | test | src/ranking_certification/replay_tables.py | table_9.csv and .tex | table_comparison.csv | L3 + L4 |
| Table 10 | BC record cost | scripts/generate_tables.py | test | src/ranking_certification/replay_tables.py | table_10.csv and .tex | table_comparison.csv | L3 |
| Table 11 | Fixed-record partitions | scripts/generate_tables.py | test | multi_decisions.csv + multi_trials.csv + witness_verification.csv | table_11.csv and .tex | table_comparison.csv | L3 + L4 |
| Table 12 | DE interventions | scripts/generate_tables.py | test | results/verification/de.csv | table_12.csv and .tex | table_comparison.csv | L3 |
| Table 13 | Deployment versions | scripts/generate_tables.py | test | results/verification/versions.csv | table_13.csv and .tex | table_comparison.csv | L3 |
| Table S1 | A by model | scripts/generate_tables.py | test | src/ranking_certification/replay_tables.py | table_S1.csv and .tex | table_comparison.csv | L3 + L4 |
| Table S2 | A by source | scripts/generate_tables.py | test | src/ranking_certification/replay_tables.py | table_S2.csv and .tex | table_comparison.csv | L3 + L4 |
| Table S3 | Clipping | scripts/generate_tables.py | test | clip_replay.csv + paired.csv | table_S3.csv and .tex | table_comparison.csv | L3 + L1 activation |
| Table S4 | BC and paths | scripts/generate_tables.py | test | src/ranking_certification/replay_tables.py | table_S4.csv and .tex | table_comparison.csv | L3 + L2 paths |
| Table S5 | BC partitions | scripts/generate_tables.py | test | src/ranking_certification/replay_tables.py | table_S5.csv and .tex | table_comparison.csv | L3 + L4 |
| Table S6 | BC records | scripts/generate_tables.py | test | src/ranking_certification/replay_tables.py | table_S6.csv and .tex | table_comparison.csv | L3 |
| Table S7 | Collision stages | scripts/generate_tables.py | test | candidates+queries | table_S7.csv and .tex | table_comparison.csv | L4 witnesses + L3 partition |
| Table S8 | Execution evidence | scripts/generate_tables.py | test | execution | table_S8.csv and .tex | table_comparison.csv | descriptive |
| Figure 1 | architecture | experiments/figures/rank27_history7.py | script | construction | architecture.pdf and .png | generate_figures.py | regenerated |
| Figure 2 | contact | experiments/figures/rank27_fig7.py | script | construction | contact.pdf and .png | generate_figures.py | regenerated |
| Figure 3 | radius | experiments/figures/rank27_history7.py | script | plot inputs | radius.pdf and .png | generate_figures.py | regenerated |
| Figure 4 | bridge | experiments/figures/rank27_bridge8.py | script | plot inputs | bridge.pdf and .png | generate_figures.py | regenerated |
| Figure 5 | coverage | experiments/figures/rank27_history7.py | script | plot inputs | coverage.pdf and .png | generate_figures.py | regenerated |
| Figure 6 | bits | experiments/figures/rank27_history7.py | script | plot inputs | bits.pdf and .png | generate_figures.py | regenerated |
| Figure 7 | budget | experiments/figures/rank27_history7.py | script | plot inputs | budget.pdf and .png | generate_figures.py | regenerated |
| Figure 8 | ambiguity | experiments/figures/rank27_history7.py | script | plot inputs | ambiguity.pdf and .png | generate_figures.py | regenerated |
| Figure 9 | transfer | experiments/figures/rank27_fig7.py | script | plot inputs | transfer.pdf and .png | generate_figures.py | regenerated |
| Figure S1 | path | experiments/figures/rank27_history7.py | script | plot inputs | path.pdf and .png | generate_figures.py | regenerated |
| Figure S2 | latency | experiments/figures/rank27_latency30.py | script | plot inputs | latency.pdf and .png | generate_figures.py | regenerated |
