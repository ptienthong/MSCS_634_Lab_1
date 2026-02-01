# MSCS_634_Lab_1

## Purpose
This lab 1 work is intended to investigate a real-world data using techniques in data preprocessing, data visualization, and statistical analysis to gain insight into the dataset. This work relies on a time-series wheel speed - left and right of a robot. You can find the reference resource from [The University of Michigan North Campus Long-Term Vision and LIDAR Dataset](https://robots.engin.umich.edu/nclt/index.html#documentation).

## Key Insights
Preprocessing (timestamps detected as µs, resampled to 100 ms with 1s MA) revealed clear idle vs moving phases (bimodal distribution) and very strong agreement between wheels (left vs right Pearson r ≈ 0.99); robust MAD‑based z-score and spike detection flagged only a small fraction of anomalies, and GMM/quantile discretization produced useful categories (idle/moving; slow/cruise/fast; imbalance levels) for per‑phase analysis.

## Challenges
1. Timestamp ambiguity — raw timestamps had different magnitudes; solved with an automatic magnitude-based inference (ns/us/ms/s) but edge cases remain.

2. Missing values in time series — needed interpolation plus ffill/bfill to avoid gaps before resampling.

3. Outlier vs spike trade-off — differentiating genuine sensor faults from transient spikes required robust stats (MAD) and derivative-based spike detection; thresholds are heuristic.

4. Resampling choice — picking 100 ms trades temporal resolution for smoother analysis and easier rolling stats; potential aliasing is a consideration.

5. Model instability — GMM for idle/moving separation can fail or mislabel in some data subsets, so a quantile fallback was implemented.
