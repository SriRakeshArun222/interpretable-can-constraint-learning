# Research Methodology and Reported Findings

This document summarises the method and results reported in Sri Rakesh Arun's paper, **“Learning Interpretable Physical Constraints from Anonymised Vehicle CAN Signals for Plausibility Checking.”** It is a documentation summary, not an independently reproduced experiment.

## 1. Problem and objective

Vehicle control software consumes many signals, including wheel speed, vehicle speed, pedal position, gear state and temperature. The paper addresses the problem of checking whether combinations of anonymised in-vehicle CAN signals are physically plausible when manufacturer signal definitions are unavailable.

The proposed output is an interpretable, machine-checkable constraint book that can be inspected and reused as a test oracle during vehicle-control-software validation.

## 2. Dataset and evaluation split

The study uses the Real ORNL Automotive Dynamometer (ROAD) dataset:

- Approximately 3.5 hours of CAN traffic from one passenger vehicle, captured on a dynamometer and public roads.
- The longest dynamometer capture contains 105 message identifiers and 664 translated signals.
- Training: seven normal captures (149.1 minutes), used to learn signal types, dependencies and rules.
- Normal test: five held-out captures, used to measure false alarms.
- Attack test: 13 masquerade attack captures (30,728 frames), used for detection and latency evaluation.
- Four accelerator attacks without frame labels are excluded from scoring.

Dataset source: [ROAD dataset on Zenodo](https://zenodo.org/records/10462796). Obtain the data from the original source and observe its licence and terms. The dataset is not included here.

## 3. Preprocessing

Signals transmitted at different rates (1–100 Hz) are aligned to a common 10 Hz grid using zero-order hold. The method carries forward the most recent observed value and does not interpolate values that were never transmitted. The first two seconds of each capture are discarded because signals are not yet defined before their first frame. A tick is labelled as attacked when an attack frame arrived in the preceding 0.1 seconds.

## 4. Signal taxonomy and dynamic-signal selection

Each signal is assigned one of six types based on its observed values and temporal behaviour:

- Binary
- Categorical
- Continuous
- Constant
- Counter
- Checksum

The paper reports 287 binary, 169 categorical, 154 continuous, 29 constant, 21 counter and 4 checksum signals. It identifies 329 signals as dynamic.

To distinguish within-drive dynamics from between-drive session state, the method uses a variance-decomposition criterion. A signal is considered dynamic when its within-drive variance share is at least 0.3 and it changes in at least three of the seven training drives. Only dynamic signals receive rules.

## 5. Dependency graph

For continuous signals, the method computes:

- Absolute Spearman correlation.
- Normalised mutual information (NMI), estimated using 32 quantile bins.
- Granger causality for selected related pairs, using first differences, five lags (0.5 seconds) and an F-test.

An undirected edge is added when absolute Spearman correlation is at least 0.95; connected components form signal groups. For related but non-near-duplicate pairs, the paper considers 0.5 ≤ |ρ| < 0.95 and NMI ≥ 0.3, then tests direction using Granger causality. The 80 pairs with the highest NMI are tested in both directions.

Reported graph result: 57 edges and 16 groups covering 42 of the 154 continuous signals. The largest group includes the four wheel-speed signals and the speedometer; the wheel speeds and speedometer signal are reported to have Spearman ρ = 1.00.

## 6. Constraint book

Five rule families are described:

| Rule family | Applies to | Violation condition |
|---|---|---|
| Range | Continuous signals | Value is outside the training range |
| Rate | Continuous signals | Per-tick absolute change exceeds 1.5× the maximum training change |
| Pair | Dependency-graph edges | Residual from the fitted linear relationship exceeds the training-derived bound |
| Forbidden state | Discrete signal pairs | A forbidden value pairing occurs |
| Allowed value | Discrete signals | A value not seen during training occurs |

Rules are learned from the training drives. Leave-one-drive-out pruning fits rules while holding out each of the six ordinary training drives in turn; a rule that fires even once on a held-out drive is removed. The “exercise all bits” drive remains in the fitting set because it defines the operating envelope.

The paper reports 757 candidate rules, of which 169 are removed during pruning, leaving 606 rules:
- 235 forbidden-state rules
- 188 allowed-value rules
- 90 rate rules
- 59 range rules
- 34 pair rules

## 7. Results reported by the paper

### False alarms and attack detection by cumulative rule tier

| Rule tier | Rules | Basic | Extended | Highway | Winter | Benign anomaly | Attacks detected | Pre-injection false alarms |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Range + rate + pair | 183 | 0.00% | 0.78% | 0.00% | 0.00% | 70.63% | 7/13 | 0.0% |
| + forbidden-state | 418 | 0.02% | 2.74% | 0.09% | 17.03% | 75.31% | 13/13 | 33.0% |
| + allowed-value | 606 | 5.76% | 3.83% | 16.73% | 17.03% | 75.78% | 13/13 | 40.1% |

For ordinary unseen drives, the continuous range, rate and pair rules flag at most 0.78% of ticks and do not fire before attack injection begins. They detect all seven value-manipulation attacks within 0.1 seconds. Adding forbidden-state rules increases coverage to all 13 labelled attacks, but raises false alarms, including on winter and benign-anomaly driving.

### Attack detection latency reported

| Attack type | Captures | Reported latency |
|---|---:|---:|
| Correlated wheel-speed manipulation | 3 | 0.01–0.08 s |
| Maximum speedometer | 3 | 0.08–0.09 s |
| Maximum coolant temperature | 1 | 0.02 s |
| Reverse light on | 3 | 0.03–0.09 s |
| Reverse light off | 3 | 0.03–0.08 s |

## 8. Limitations noted in the paper

- The dataset represents one vehicle and 149 minutes of training data, limiting generalisation.
- Forbidden-state and allowed-value rules can flag rare but benign states; the paper recommends treating them as candidates for engineer review rather than validated constraints.
- Signal meaning is inferred from data and attack metadata because named signal definitions are unavailable.
- A 10 Hz grid hides counter and checksum behaviour in 100 Hz messages, which are excluded.
- Linear pair rules suit redundant sensors but may not capture nonlinear relationships such as engine speed versus vehicle speed across gears.
- Future work proposed in the paper includes conditional rules, multiple-vehicle learning and application to named OEM signals.

## 9. Implementation status of this repository

The repository currently provides project documentation based on the paper. It does **not** yet contain a complete, independently reproducible implementation or evaluation pipeline. Source code, tests, configuration and reproduced results should be added only after they are implemented and validated.

## 10. Citation

Sri Rakesh Arun, “Learning Interpretable Physical Constraints from Anonymised Vehicle CAN Signals for Plausibility Checking,” research paper, Department of Computer Science and Engineering, SRM Institute of Science and Technology, India.

The paper references Python, pandas, NetworkX and statsmodels for its analysis.
