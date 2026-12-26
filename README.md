# KLine Kronos Suite

[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/16679/badge)](https://www.bestpractices.dev/projects/16679)
[![SLSA 3](https://slsa.dev/images/gh-badge-level3.svg)](https://github.com/Ziqi/KLine-Kronos-Suite/attestations)
[![CI](https://github.com/Ziqi/KLine-Kronos-Suite/actions/workflows/ci.yml/badge.svg)](https://github.com/Ziqi/KLine-Kronos-Suite/actions/workflows/ci.yml)

> **English** | [简体中文](./README.zh-CN.md) · `v1.2.0` · Python 3.10+ stdlib (`0 deps`) · `kline-kronos mcp`

Zero-dependency deterministic **point-in-time (`t <= T0`) financial OHLCV time-series hygiene engine**, look-ahead bias auditor (`leakage-audit`), multi-market right-closed `1m -> 5m` aggregator (`US` · `Crypto` · `HK` · `CN`), and universal JSONL sliding-window exporter (`Chronos` / `TimesFM` / [Kronos](https://github.com/shiyu-coder/Kronos)).

> **Models extract; deterministic code decides.**  
> Time-series models consume windows only after pure standard-library code enforces strict right-closed bar labels (`09:31..09:35 -> 09:35`), point-in-time (`t <= T0`) session boundaries, OHLCVA monotonicity, and `SHA-256` dataset manifests.

![KLine Kronos Suite Terminal Demo](./assets/terminal-demo.svg)

## 30-Second Quickstart

```bash
# Option A: Ephemeral run via uvx or official Homebrew Tap
uvx --from git+https://github.com/Ziqi/KLine-Kronos-Suite kline-kronos demo
brew install Ziqi/tap/kline-kronos-suite && kline-kronos demo

# Option B: Local CSV point-in-time pipeline (Python 3.10+ stdlib only)
git clone https://github.com/Ziqi/KLine-Kronos-Suite.git && cd KLine-Kronos-Suite
python3 -m kline_kronos clean ./examples/sample_1m_ohlcv.csv --output /tmp/sample_1m_clean.csv
python3 -m kline_kronos resample /tmp/sample_1m_clean.csv --out-dir /tmp/out_5m
python3 -m kline_kronos audit /tmp/out_5m/sample_5m_clean.csv --min-rows 2
python3 -m kline_kronos leakage-audit /tmp/out_5m/sample_5m_clean.csv
python3 -m kline_kronos manifest /tmp/out_5m --output /tmp/dataset_manifest.json --min-rows 2
```

## What Code Verifies

| Invariant | Deterministic Code Check | CLI Subcommand |
| :--- | :--- | :--- |
| **Point-in-Time (`t <= T0`) Hygiene** | Strips call-auction noise (`13:00:00` boundary ticks, `15:01-15:31` post-close artifacts) and synthesizes zero-volume/zero-amount `15:00:00` closing bars when missing across `CN`, `US`, `HK`, and `24/7 Crypto` sessions. | `clean` |
| **Right-Closed `1m -> 5m` Aggregation** | Enforces strict `closed='right', label='right'` interval alignment (`09:31..09:35 -> 09:35`) to eliminate forward-label leakage during intraday resampling. | `resample` |
| **Look-Ahead & Microstructure Audit** | Rejects non-monotonic timestamps, `NaN`/missing OHLCVA columns, `high < low` price inversions, off-session timestamps, and look-ahead boundary violations before tensor packing. | `audit`, `leakage-audit` |
| **Calendar-Safe Windows & Provenance** | Steps multi-bar rollouts across lunch breaks (`11:30 -> 13:05`), overnight closes, and weekends; applies cross-sectional z-score clipping (`[-5, 5]`), exports universal JSONL windows, and emits `SHA-256` dataset manifests. | `export-windows`, `manifest`, `demo`, `mcp` |
| **Optional 5-Stage Desktop GUI** | Local `ttkbootstrap` apps (`01_extract/` .. `05_predictor_gui/`) for interactive resampling, QA slicing, fine-tuning supervision, and rollout plotting. | [`docs/WORKSTATION_GUI.md`](./docs/WORKSTATION_GUI.md) · [`docs/ROADMAP.md`](./docs/ROADMAP.md) |

## Reproducibility & Provenance

```bash
python3 ./tests/test_pipeline_core.py --min-coverage 85
python3 ./tests/fuzz_kline_pipeline.py --iterations 2000
python3 ./scripts/repro_archive.py --verify
```

- **Assurance**: OpenSSF Best Practices Silver (`#16679`) · OpenSSF OSPS Baseline L3 ([`SECURITY.md`](./SECURITY.md)) · Sigstore SLSA Build L3 · `SPDX-2.3` SBOM · `REUSE 3.3` · `91.15%` core statement coverage · Ed25519 offline signing ([`keys/release-signing-pub.pem`](./keys/release-signing-pub.pem)).
- **License**: [MIT License](./LICENSE) · [CONTRIBUTING.md](./CONTRIBUTING.md) · [简体中文](./README.zh-CN.md).
