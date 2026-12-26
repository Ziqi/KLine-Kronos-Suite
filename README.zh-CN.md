# KLine Kronos Suite

[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/16679/badge)](https://www.bestpractices.dev/projects/16679)
[![SLSA 3](https://slsa.dev/images/gh-badge-level3.svg)](https://github.com/Ziqi/KLine-Kronos-Suite/attestations)
[![CI](https://github.com/Ziqi/KLine-Kronos-Suite/actions/workflows/ci.yml/badge.svg)](https://github.com/Ziqi/KLine-Kronos-Suite/actions/workflows/ci.yml)

> [English](./README.md) | **简体中文** · `v1.2.0` · Python 3.10+ 标准库（零第三方依赖） · `kline-kronos mcp`

零第三方依赖的 **点时防泄漏（Point-in-Time `t <= T0`）确定性金融时序清洗引擎**：提供未来函数体检（`leakage-audit`）、多市场（美股 `US` · 加密货币 `Crypto` · 港股 `HK` · A股 `CN`）右闭合 `1m -> 5m` 聚合与通用 JSONL 滑动窗口导出（兼容 `Chronos` / `TimesFM` / [Kronos](https://github.com/shiyu-coder/Kronos)）。

> **模型提取，代码裁决。**  
> 金融时序模型仅在纯标准库代码完成严格右闭合标签对齐（`09:31..09:35 -> 09:35`）、点时边界（`t <= T0`）核验、OHLCVA 单调性质检与 `SHA-256` 数据清单封签后方准读取样本窗口。

![KLine Kronos Suite 零配置终端演示](./assets/terminal-demo.svg)

## 30 秒快速体验

```bash
# 方式一：通过 uvx 零安装体验或 Homebrew Tap 一键安装
uvx --from git+https://github.com/Ziqi/KLine-Kronos-Suite kline-kronos demo
brew install Ziqi/tap/kline-kronos-suite && kline-kronos demo

# 方式二：本地 CSV 点时清洗与防泄漏核验（纯 Python 3.10+ 标准库）
git clone https://github.com/Ziqi/KLine-Kronos-Suite.git && cd KLine-Kronos-Suite
python3 -m kline_kronos clean ./examples/sample_1m_ohlcv.csv --output /tmp/sample_1m_clean.csv
python3 -m kline_kronos resample /tmp/sample_1m_clean.csv --out-dir /tmp/out_5m
python3 -m kline_kronos audit /tmp/out_5m/sample_5m_clean.csv --min-rows 2
python3 -m kline_kronos leakage-audit /tmp/out_5m/sample_5m_clean.csv
python3 -m kline_kronos manifest /tmp/out_5m --output /tmp/dataset_manifest.json --min-rows 2
```

## 代码核验的不变量

| 不变量 | 确定性代码检查 | CLI 子命令 |
| :--- | :--- | :--- |
| **点时（`t <= T0`）清洗** | 剔除 `13:00:00` 午盘边界噪点与 `15:01-15:31` 盘后冗余帧，缺失 `15:00:00` 收盘帧时按最后成交价补齐零量零额收盘帧，支持 `CN` / `US` / `HK` / `24/7 Crypto` 交易时段。 | `clean` |
| **右闭合 `1m -> 5m` 重采样** | 严格执行 `closed='right', label='right'`（`09:31..09:35 -> 09:35`）聚合规则，彻底消除重采样阶段的未来标签泄漏。 | `resample` |
| **未来函数与微结构质检** | 入库前拦截非单调时间戳、缺列/空值、`high < low` 价格倒挂、非交易时段幽灵帧与跨窗前视泄漏。 | `audit`, `leakage-audit` |
| **交易日历步进与清单封签** | 推演步进器自动跨越午休（`11:30 -> 13:05`）、隔夜与周末，执行截面 Z-Score 截断（`[-5, 5]`）、通用 JSONL 窗口导出与 `SHA-256` 数据集清单生成。 | `export-windows`, `manifest`, `demo`, `mcp` |
| **可选五阶段桌面工作台** | 本地 `ttkbootstrap` 图形工作台（`01_extract/` .. `05_predictor_gui/`），支持交互式重采样、质检打包、微调监控与推演画图。 | [`docs/WORKSTATION_GUI.md`](./docs/WORKSTATION_GUI.md) · [`docs/ROADMAP.md`](./docs/ROADMAP.md) |

## 可复现性校验与供应链溯源

```bash
python3 ./tests/test_pipeline_core.py --min-coverage 85
python3 ./tests/fuzz_kline_pipeline.py --iterations 2000
python3 ./scripts/repro_archive.py --verify
```

- **供应链保障**：OpenSSF Best Practices 银牌（`#16679`） · OpenSSF OSPS Baseline L3（[`SECURITY.md`](./SECURITY.md)） · Sigstore SLSA Build L3 · `SPDX-2.3` SBOM · `REUSE 3.3` · 核心语句覆盖率 `91.15%` · Ed25519 离线签名（[`keys/release-signing-pub.pem`](./keys/release-signing-pub.pem)）。
- **开源协议**：[MIT License](./LICENSE) · [CONTRIBUTING.md](./CONTRIBUTING.md) · [English](./README.md)。
