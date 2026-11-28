# PANDAManager — notes for Claude

Quantum optics experiment (PANDA, LKB). Jupyter notebooks drive the instruments; acquired data is
archived with **labmate**; analysis/plots are done in separate notebooks. Read `README.md` for the
data-naming and labmate conventions.

## Layout
- `launch_*.ipynb` — PyRPL (RedPitaya) lockboxes: `SHG_lock`, `OPO_lock`, `SCAN_lock`. Kernel: `pyrpl-env` (conda).
- `acquisition/` — one notebook per measurement type (power meter, oscilloscope, SHG, NKT, knife-edge, spectrum analyser, Rigol).
- `plot/` — analysis + thesis figures. Figures go to `plot/figure/`.
- `utils/` — instrument helpers (`oc3.py` pyserial, `nkt.py` NKT DLL, `oscilloscope.py` Tek/Agilent SCPI,
  `pm100a.py` Thorlabs PM), `naming.py` (`make_run_dir`), `plot_style.py` (LaTeX/thesis style).
- `config/` — instrument configs (JSON).
- PyRPL source: `D:\pyrpl` (clone of pyrpl-fpga), imported via `sys.path.append('d:\\pyrpl')`.

## Environments
- Acquisition/plot notebooks currently run on the **Anaconda `base`** kernel (NOT the repo `.venv`, which only has ipykernel).
- Launch notebooks run on the conda **`pyrpl-env`** kernel (Qt needed).
- Notebooks assume the working directory is the **repo root** (`from utils...`, `data/...`).

## Conventions (follow these)
- Acquisition pattern: `RUN_DIR = make_run_dir(DATA_DIR, MEAS, SAMPLE)` → `aqm = AcquisitionAnalysisManager(RUN_DIR)`
  → `aqm.acquisition_cell(f"{MEAS}_{SAMPLE}")` → measure → `aqm.save_acquisition(**data)`.
- Save raw data AND all parameters needed to reproduce (wavelength, head, instrument settings, durations) in `save_acquisition`.
- Units in variable names: `_mW`, `_s`, `_nm`, `_um`, `_mm`. Never write "in microns" next to a value in mm.
- Plots for the thesis use `utils.plot_style.set_plot_style()` (usetex, Libertine).
- Put reusable logic in `utils/` (functions with docstrings), keep notebooks short: parameters → run → plot.
- VISA addresses / COM ports: reuse the ones already in the notebooks; do not guess new ones.

## Safety rules — hardware is live
- NEVER execute a cell that talks to an instrument (pyvisa, serial/OC3, NKT DLL, PyRPL, Rigol outputs,
  temperature setpoints, laser) without asking me first and saying exactly what it will do.
- Never change OC3 temperature setpoints, Rigol output amplitude, or laser settings on your own.
- Analysis/plot cells on existing files are fine to run.

## Data rules
- Never modify, move or delete anything under `data/` or `D:\PANDAManager\data` (raw data is not in git).
- Older data lives in `D:\PANDAManager\data` (`data_powermeter`, `data_temp_SHG`); new runs in repo `data/`.

## Working style
- Before a multi-file change, propose a plan first.
- Keep diffs small; one topic per commit; clear commit messages.
- Notebooks: prefer editing specific cells over rewriting whole notebooks; don't commit huge outputs.
- When fitting, report parameter uncertainties from the covariance matrix and state the model used.
