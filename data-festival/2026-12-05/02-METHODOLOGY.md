# 02 — SRBMPR Methodology
Date: 2026-12-05
Researcher: Siyab Raheman Gulwadi Abbushet

Source: SRBMPR 1-Second Algorithm Execution Protocol v1.0, dated 2026-10-05.

Process every second sequentially: read candle; update ZERO; detect HIGH COMPLETE; detect LOW COMPLETE; detect MICRO 1:1; generate entry package; apply stop-loss; apply target; calculate risk-reward; calculate PnL; record every event. No future information, sampling or skipped events. Input requires UTC timestamp and OHLC, with volume if available, exchange, symbol, contract type, coverage and source hash.

Source status: frozen principles, numerical rules pending. This is a methodology summary, not an original dataset or completed validation.