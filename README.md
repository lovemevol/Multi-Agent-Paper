# Multi-Agent Paper Configuration Package

This repository packages the configuration information that can be shared
publicly for the manuscript:

`Shared versus reservoir-specific policy architectures in multi-agent reinforcement learning for physically heterogeneous cascade reservoir operation`

## Why this package exists

Uploading the training and evaluation configuration files would improve the
paper's reproducibility story, but it would only address part of the remaining
reproducibility risk. The manuscript still depends on restricted inflow and
operational data, and the full training environment lives inside a larger
DI-engine codebase.

This package therefore focuses on the part that can be disclosed safely:

- the main comparison matrix used in the paper
- the manuscript-facing training protocol
- the model settings for HAPPO, aligned MAPPO, and MAPPO-ParamMatch
- the offline evaluation protocol
- the parameter-matching controls reported in the appendix
- a template describing the restricted input files

## Package contents

- `configs/main_comparison.yaml`
  Public summary of the paper's reported main-comparison settings.
- `configs/evaluation_protocol.yaml`
  Public summary of the offline evaluation and reporting protocol.
- `configs/restricted_inputs.example.yaml`
  Template showing the expected input file layout without publishing the files.
- `configs/param_match_controls.csv`
  Parameter-budget controls for MAPPO-ParamMatch in the 2Res-5Res experiments.

## What is not included

- raw inflow workbooks
- raw operational constraint workbooks
- trained checkpoints
- full DI-engine runtime dependencies
- database/export infrastructure

## Scope note

This package is aligned to the manuscript-reported experimental settings and is
intended to document the public configuration story of the paper.
