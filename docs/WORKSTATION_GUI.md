# Five-Stage Desktop Workstation Guide (Optional)

The zero-dependency core engine (`kline_kronos/`) handles headless `clean`, `resample`, `audit`, `leakage-audit`, `export-windows`, `manifest`, and `mcp` with Python 3.10+ stdlib only. For interactive desktop workflows and PyTorch fine-tuning supervision, KLine Kronos Suite also includes five modular `ttkbootstrap` GUI stages.

## Module Architecture

| Module | Role | Entrypoints | Highlights |
| :--- | :--- | :--- | :--- |
| **[`kline_kronos/`](../kline_kronos/)** | **Deterministic Core & CLI** | `kline-kronos` / `python3 -m kline_kronos` | Pure Python 3.10+ stdlib engine: `demo`, `clean`, `resample`, `audit`, `leakage-audit`, `export-windows`, `manifest`, `mcp`. |
| **[`01_extract/`](../01_extract/)** | **1. 1m Collector & Cleaner** | `gui_fetch_kline.py`, `miana_1m_clean_save.py`, `resample_1m_to_5m.py` | Optional multi-threaded 1m HTTP quote fetcher (`MIANA_TOKEN`; not required for local CSVs), auction-noise filtering, and `15:00` bar synthesis. |
| **[`02_resample/`](../02_resample/)** | **2. `1m -> 5m` Aggregator** | `gui_resample_5m.py` | Multi-process right-closed 5-minute OHLCVA aggregation (`'5min'` syntax compatible with `pandas 2.x/3.x`; workstation pins `>=3.1.1`) with date-range filtering. |
| **[`03_slicer/`](../03_slicer/)** | **3. QA & Dataset Packer** | `gui_slicer.py` | Batch NaN / missing-column / length audit and Kronos `.pkl` dictionary export. |
| **[`04_trainer_gui/`](../04_trainer_gui/)** | **4. Fine-Tuning Console** | `gui_trainer.py` | Isolated `venv` process supervisor for Kronos Tokenizer & Predictor fine-tuning (`KRONOS_HOME`), live loss stream, and safe process termination. |
| **[`05_predictor_gui/`](../05_predictor_gui/)** | **5. Inference & Chart Desk** | `gui_predictor.py`, `run_predictor_inference.py` | Cross-sectional z-score scaling (`clip[-5, 5]`), session-aware timestamp stepping, inverse scaling, and candlestick trajectory plotting. |

## Installation

Requires Python 3.10+ with system Tk (`brew install python-tk@3.12` on macOS or `sudo apt install python3-tk` on Debian/Ubuntu). Stages 4–5 also require `export KRONOS_HOME=/path/to/Kronos`:

```bash
git clone https://github.com/Ziqi/KLine-Kronos-Suite.git
cd KLine-Kronos-Suite
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -e .

# Launch any stage workstation:
python3 ./02_resample/gui_resample_5m.py
```

See [`docs/ROADMAP.md`](./ROADMAP.md) for upcoming Parquet/SafeTensors backends and expanded session calendars.
