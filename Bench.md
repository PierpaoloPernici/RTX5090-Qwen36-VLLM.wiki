# Qwen36-27B Single RTX 5090 — Benchmark Notes

## Run 1
Source: <https://github.com/CobraPhil/qwen36-27b-single-5090/tree/master>

### Warmup (3×)

| #    | Compiled | Wall | TPS    |
| ---- | -------- | ---- | ------ |
| w1   | 1000     | 8.09s | 123.61 |
| w2   | 1000     | 7.57s | 132.10 |
| w3   | 952      | 7.80s | 122.05 |

### Narrative (3×, 1000 tok)

| #     | Compiled | Wall | TPS    |
| ----- | -------- | ---- | ------ |
| narr1 | 1000     | 7.74s | 129.20 |
| narr2 | 1000     | 7.73s | 129.37 |
| narr3 | 1000     | 7.83s | 127.71 |

### Code (2×, 800 tok)

| #    | Compiled | Wall | TPS    |
| ---- | -------- | ---- | ------ |
| code1 | 526     | 3.30s | 159.39 |
| code2 | 800     | 5.01s | 159.68 |

### GPU State

| Metric       | Value       |
| ------------ | ----------- |
| GPU          | 0           |
| Utilization  | 53 %        |
| VRAM Used    | 30,662 MiB  |
| VRAM Total   | 32,607 MiB  |
| Power        | 404.41 W    |
| Temperature  | 58 °C       |

---

## Run 2
This repo (new VLLM, no patches)

### Warmup (3×)

| #    | Compiled | Wall | TPS    |
| ---- | -------- | ---- | ------ |
| w1   | 1000     | 8.11s | 123.30 |
| w2   | 1000     | 7.68s | 130.21 |
| w3   | 1000     | 7.89s | 126.74 |

### Narrative (3×, 1000 tok)

| #     | Compiled | Wall | TPS    |
| ----- | -------- | ---- | ------ |
| narr1 | 1000     | 7.87s | 127.06 |
| narr2 | 1000     | 7.58s | 131.93 |
| narr3 | 1000     | 7.75s | 129.03 |

### Code (2×, 800 tok)

| #    | Compiled | Wall | TPS    |
| ---- | -------- | ---- | ------ |
| code1 | 548     | 3.40s | 161.18 |
| code2 | 800     | 5.02s | 159.36 |

### GPU State

| Metric       | Value       |
| ------------ | ----------- |
| GPU          | 0           |
| Utilization  | 88 %        |
| VRAM Used    | 29,304 MiB  |
| VRAM Total   | 32,607 MiB  |
| Power        | 436.20 W    |
| Temperature  | 56 °C       |

---

## Summary Comparison

| Category   | Run 1 avg TPS | Run 2 avg TPS |
| ---------- | ------------- | ------------- |
| Narrative  | 128.76        | 129.34        |
| Code       | 159.54        | 160.27        |
| GPU Temp   | 58 °C         | 56 °C         |
| GPU Power  | 404.41 W      | 436.20 W      |