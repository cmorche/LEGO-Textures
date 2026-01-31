## 2025-01-05 - Found Unoptimized PNGs
**Learning:** The repository contains several large PNG files (e.g., `Ninjago/Slithra/Slithra Head.png` ~516K) that are not optimized. `optipng` can significantly reduce their size without losing quality.
**Action:** Run `optipng -o7` on large assets to improve download speeds and reduce repository size.
## 2025-12-31 - [Asset Optimization]
**Learning:** This repository consists entirely of static assets with no build system. Performance gains come exclusively from optimizing these assets (e.g., lossless PNG compression) rather than code changes.
**Action:** Use tools like `optipng` to reduce file sizes without quality loss. Handle filenames with spaces carefully in shell commands.

## 2025-01-29 - optipng False Negatives
**Learning:** `optipng -o7` reported `header.png` as "already optimized", but `zopflipng` was able to reduce it by ~8% (23KB). `optipng` simulation is not a reliable indicator for maximum compression potential.
**Action:** Always verify "optimized" files with `zopflipng` before assuming they are fully compressed, even if `optipng` reports no gains.

## 2025-01-31 - [Verification Over History]
**Learning:** Historical journal entries about unoptimized files (e.g. `header.png`) may be outdated. `zopflipng` confirmed `header.png` was already optimal despite contrary notes.
**Action:** Always verify optimization potential on the current file state, regardless of historical notes.
