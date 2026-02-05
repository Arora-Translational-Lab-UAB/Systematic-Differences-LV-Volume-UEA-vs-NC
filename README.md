# Large-Scale Artificial Intelligence Analysis Reveals Systematic Differences in Left Ventricular Volumes Between Ultrasound Enhancing Agent and Non-Contrast Echocardiography

Code and analysis for a large-scale AI study evaluating systematic differences in left ventricular (LV) volumes measured from echocardiography performed with an ultrasound enhancing agent (contrast) versus non-contrast imaging.

## Overview

This project compares LV end-diastolic volume (EDV) and end-systolic volume (ESV) between contrast-enhanced and non-contrast echocardiograms, and quantifies how these differences vary across patient subgroups and imaging conditions. The pipeline includes data preparation, model-based LV volume estimation, quality control, and statistical analysis to characterize systematic shifts between modalities.

## Repository Structure

- `data/` – dataset manifests and helper scripts for data organization (raw data not included)
- `src/` – core code (preprocessing, inference, metrics, utilities)
- `notebooks/` – exploratory analysis and figure generation
- `scripts/` – runnable entry points for training/inference/analysis
- `results/` – generated tables, figures, and logs (optional; may be gitignored)

## Quick Start

### 1) Setup

Create an environment and install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
