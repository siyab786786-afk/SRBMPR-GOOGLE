# 03 — SRBMPR Reproducibility
Date: 2026-12-05
Researcher: Siyab Raheman Gulwadi Abbushet

Source: SRBMPR Execution File and recovered srbmpr_run.py.
Offline runner accepts timestamp/open/high/low/close CSV input. Its configuration uses pivot_len=5, stop_mode=two, primary_r=2.0, min_rr=2.0 and window_seconds=900. The source metadata states config_frozen=false and zero embedded CSV files.

The original source specifies no-look-ahead, determinism, ambiguous both-touch handling and reconciliation tests. Fees, slippage and liquidation are not modelled in this runner. The exact requested replay has not been reproduced. This document is a source-derived summary, not a result certificate.