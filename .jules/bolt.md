## 2025-01-05 - Found Unoptimized PNGs
**Learning:** The repository contains several large PNG files (e.g., `Ninjago/Slithra/Slithra Head.png` ~516K) that are not optimized. `optipng` can significantly reduce their size without losing quality.
**Action:** Run `optipng -o7` on large assets to improve download speeds and reduce repository size.
## 2025-12-31 - [Asset Optimization]
**Learning:** This repository consists entirely of static assets with no build system. Performance gains come exclusively from optimizing these assets (e.g., lossless PNG compression) rather than code changes.
**Action:** Use tools like `optipng` to reduce file sizes without quality loss. Handle filenames with spaces carefully in shell commands.

## 2025-01-29 - optipng False Negatives
**Learning:** `optipng -o7` reported `header.png` as "already optimized", but `zopflipng` was able to reduce it by ~8% (23KB). `optipng` simulation is not a reliable indicator for maximum compression potential.
**Action:** Always verify "optimized" files with `zopflipng` before assuming they are fully compressed, even if `optipng` reports no gains.

## 2025-02-02 - zopflipng Timeouts & Variance
**Learning:** `zopflipng` is computationally expensive; batch processing just 4 files (~1.2MB total) caused a timeout (>400s). Optimization gains vary wildly: some files yield ~28% reduction ("Cave Girl"), while others <5% ("Slithra Head").
**Action:** Process files individually or in pairs to avoid timeouts. Prioritize finding "outliers" (files with >10% potential) rather than optimizing everything blindly.
