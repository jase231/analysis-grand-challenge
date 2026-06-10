# Analysis Grand Challenge implementations in modern ROOT

The analysis code can be found under [`analyses`](https://github.com/root-project/analysis-grand-challenge/tree/main/analyses/).

## About the Analysis Grand Challenge

The IRIS-HEP Analysis Grand Challenge (AGC) is about performing the last steps in an analysis pipeline at scale to test workflows envisioned for the HL-LHC.
This includes:

- columnar data extraction from large datasets
- processing of that data (event filtering, construction of observables, evaluation of systematic uncertainties) into histograms
- statistical model construction and statistical inference
- visualizations for these steps

all done in a reproducible and preservable way that can scale to HL-LHC requirements.

The official AGC documentation can be found [at this link](https://agc.readthedocs.io/en/latest/index.html).

## Setup

With your package manager of choice:
- `conda`:
    - Create a new environment: `conda env create -f environment.yml`
    - Activate the newly created environment: `conda activate root-agc`
- `pip`:
    - Create a new venv: `python -m venv .venv`
    - Source the venv: `source .venv/bin/activate`
    - Install dependencies: `pip install -r requirements.txt`
- `uv`:
    - Create a new venv: `uv venv`
    - Source the venv: `source .venv/bin/activate`
    - Install dependencies: `uv pip install -r requirements.txt`

## Example

Launch a test run via `python analysis.py -n 5 --remote-data-prefix='root://eospublic.cern.ch//eos/root-eos/AGC'`
