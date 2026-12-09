# Learning Interpretable Physical Constraints from Anonymised Vehicle CAN Signals

**Author:** Sri Rakesh Arun  
**Affiliation:** Department of Computer Science and Engineering, SRM Institute of Science and Technology, India

## Overview

This repository accompanies the research paper **“Learning Interpretable Physical Constraints from Anonymised Vehicle CAN Signals for Plausibility Checking.”**

The work presents a data-driven pipeline for recovering structure from anonymised Controller Area Network (CAN) signals and compiling the learned relationships into a human-readable, machine-checkable constraint book. The goal is to support plausibility checking of vehicle signals and validation of vehicle control software.

## Research objectives

- Classify anonymised CAN signals by their observed behaviour.
- Separate within-drive dynamic signals from between-drive session state.
- Discover relationships among continuous signals using rank correlation, normalised mutual information and Granger causality.
- Learn interpretable physical-constraint rules from training drives.
- Evaluate rule behaviour on unseen normal drives and labelled attack captures.

## Dataset

The research uses the **Real ORNL Automotive Dynamometer (ROAD) dataset**.

Dataset record: https://zenodo.org/records/10462796  
The paper describes 664 signals from 105 message identifiers in the longest dynamometer capture.

Please obtain the dataset from its original source and follow its licence and usage conditions. Dataset files are not included in this repository.

## Method summary

The paper describes the following stages:

1. **Signal taxonomy:** classify signals as binary, categorical, continuous, constant, counter or checksum.
2. **Dynamic/session-state separation:** use a variance-decomposition criterion to identify signals that vary within a drive.
3. **Dependency discovery:** use Spearman correlation, normalised mutual information and Granger causality to construct a dependency graph.
4. **Constraint learning:** learn five rule families:
   - Range
   - Rate
   - Pair
   - Forbidden-state
   - Allowed-value
5. **Validation:** prune rules with leave-one-drive-out validation and evaluate false alarms and labelled attack detection on held-out captures.

## Results reported in the paper

The paper reports:

- 664 signals typed across six signal classes.
- 57 dependency edges and 16 signal groups covering 42 continuous signals.
- 606 retained rules after leave-one-drive-out pruning.
- The continuous range, rate and pair tier detected 7 of 13 labelled attacks, with at most 0.78% of ticks flagged on ordinary unseen drives.
- Adding forbidden-state rules detected all 13 labelled attacks, with an increased false-alarm cost.

These are results reported by the research paper; they should not be interpreted as independently reproduced by this repository unless and until a reproducible implementation and evaluation are added.

## Repository status

This repository currently contains the project overview and a detailed methodology/results summary derived from the research paper. The original manuscript PDF has not yet been uploaded here. Reproducible source code, tests, configuration, and evaluation artefacts will be added separately as they are implemented and validated.

## Research paper

See [docs/research-methodology.md](docs/research-methodology.md) for a detailed summary of the paper's dataset, methods, rule families, evaluation and limitations.

## Tools and methods referenced

The paper describes an implementation using Python, pandas, NetworkX and statsmodels.

## Citation

If you refer to this work, cite the paper:

> Sri Rakesh Arun, “Learning Interpretable Physical Constraints from Anonymised Vehicle CAN Signals for Plausibility Checking,” research paper, Department of Computer Science and Engineering, SRM Institute of Science and Technology, India.

## Contact

- GitHub: https://github.com/SriRakeshArun222
- LinkedIn: https://www.linkedin.com/in/sri-rakesh-arun-848688425
