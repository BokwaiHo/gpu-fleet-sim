# The $1/\mathcal{W}$ Law: Context Length is the Dominant Energy Lever in LLM Inference Fleets

This repository contains the complete implementation and results for this paper.

## Overview

The core asset is **`vllm-sr-sim`**, a maintained fleet simulator that sizes heterogeneous GPU fleets, evaluates routing strategies, and exposes a service mode. We highlight that this simulator is a general-purpose tool for **LLM inference fleet optimization and performance analysis**. Our paper submission in `context-length-power-efficiency/` represents an exploration study based on this simulator. We expect the open souce of this simulator can inspire and facilitate more research in this domain, especially for those researchers without the access to large-scale GPU clusters.

## Reproducing Paper Results

All quantitative results in the paper are computed analytically using the fleet simulator.

### Quick Start

1. **Install the simulator package:**
   ```bash
   pip install -e .
   ```

2. **Run all paper tables:**
   ```bash
   cd context-length-power-efficiency
   python3 scripts/reproduce_all.py
   ```
   Expected runtime: ~10 seconds.

3. **Individual tables:**
   - Table 1 (Context window vs. $n_{\text{max}}$ and tok/W): `python3 scripts/table1_ctx_nmax.py`
   - Table 2 (Model architecture comparison): `python3 scripts/table2_arch_tpw.py`
   - Table 3 (Fleet topology comparison): `python3 scripts/table3_fleet_tpw.py`
   - Table 4 (Routing vs. context length): `python3 scripts/table4_routing.py`
   - Table 5 (GPU generation comparison): `python3 scripts/table5_gen_compare.py`

See [context-length-power-efficiency/README.md](context-length-power-efficiency/README.md) for detailed methodology, GPU profile calibration, and result interpretation.

## Simulator Install (Extended)

Install the service extras when you want to run the simulator API:

```bash
pip install -e .[api]
```

For local development and tests:

```bash
pip install -e .[dev]
```

## CLI

```bash
vllm-sr-sim --version

vllm-sr-sim optimize \
  --cdf data/azure_cdf.json \
  --lam 200 --slo 500 --b-short 6144 \
  --verify-top 3 --n-sim-req 30000

vllm-sr-sim whatif \
  --cdf data/azure_cdf.json \
  --lam-range 50 100 200 500 1000 \
  --slo 500 --b-short 6144

vllm-sr-sim serve --host 0.0.0.0 --port 8000
```

`vllm-sr serve` also starts `vllm-sr-sim` by default as a sibling container on the shared runtime network so the dashboard can proxy it without rebuilding the router image.

## Directory Layout

### Simulator (Core Package)
- `fleet_sim/`: simulation engine, optimizers, routing, hardware, workload, and service package
  - `core/`: fleet, instance, pool, and request models
  - `hardware/`: GPU catalog and specifications
  - `models/`: LLM model catalog and specifications
  - `gpu_profiles/`: GPU performance profiles and builders
  - `optimizer/`: fleet sizing and optimization algorithms
  - `routing/`: routing policies (load-balancing, semantic, least-loaded, etc.)
  - `workload/`: synthetic and trace-based workload generation
  - `api/`: FastAPI service for simulator
- `run_sim.py`: unified CLI entrypoint used by `vllm-sr-sim`
- `tests/`: simulator and service test coverage

### Paper-Specific Contents
- **`context-length-power-efficiency/`**: Analysis for the paper
  - `scripts/`: Five Python scripts to reproduce each table
  - `data/`: B200 calibration data and measurements
  - `README.md`: GPU profile methodology and detailed reproduction guide

### Examples & Data
- `data/`: reference workload traces (Azure, LMSys CDFs) used by examples and dashboard
- `examples/`: sample scripts and multi-fleet configuration files

