# Divide-and-Conquer Sorting Benchmarks
Merge Sort vs. Randomized Quick Sort — MSCS-532 Assignment 2

## What’s here
- `dac_benchmarks.py` — reproducible script to generate datasets, run trials, and save plots/CSV.
- `dac_benchmarks.csv` — raw results used in the report (Table A1).
- `figs/` — time vs. n plots per algorithm × dataset type.
- (Report) — submit your APA paper (created separately) alongside this repo link.

## Quick start
```bash
python dac_benchmarks.py
# outputs: dac_benchmarks.csv and figs/*
```

## Environment
- Python 3.10+
- Dependencies: pandas, matplotlib

Install:
```bash
python -m pip install -U pandas matplotlib
```

## Repro steps
1. Run the script (above).
2. Open `dac_benchmarks.csv` to inspect raw metrics.
3. Use figures in `figs/` for the Results section.

## Cite in the report
- Cormen et al., *Introduction to Algorithms* (3rd ed.).
- Sedgewick & Wayne, *Algorithms* (4th ed.).
- Knuth, *TAOCP v3: Sorting and Searching*.
- Bentley & McIlroy, “Engineering a sort function.”
- Python docs for `time` and `tracemalloc`.
