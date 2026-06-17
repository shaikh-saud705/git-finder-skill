# Validation Gates

> The scoring rubric. Hard gates eliminate; soft signals rank. Edit thresholds here — the system prompt reads from this file so you change criteria without touching core logic.

---

## 🚫 Hard Gates — fail ANY one → repo is eliminated

| # | Gate | Pass condition | On fail |
|---|------|----------------|---------|
| 1 | **License** | `MIT` · `Apache-2.0` · `BSD-2/3-Clause` | Eliminate from main list. If GPL/AGPL/custom/none, move to "license-restricted alternatives" and let the user decide. |
| 2 | **Real & reachable** | URL resolves to a genuine repo (not a fork-stub, not 404, not archived) | Eliminate. |
| 3 | **Maintained** | Latest commit within **12 months** *(tune: 6 for fast-moving domains)* | Eliminate. Always state the actual last-commit date. |

### ⚠️ License nuance to always check
Some repos split licensing: **code is MIT but pretrained models are research/non-commercial only** (common in face-recognition / large CV models). If the user needs commercial use, this is a **fail or a loud ⚠️** — never silently pass it.

---

## 📊 Soft Signals — rank the survivors (do NOT eliminate)

Listed high → low weight:

| Rank | Signal | What "good" looks like |
|------|--------|------------------------|
| 1 | **Extensibility / wrapper-fit** | Clean public API; you can add features without forking/rewriting the engine |
| 2 | **Production readiness** | Ships pre-trained weights OR integrates with a registry (Hugging Face, Roboflow) |
| 3 | **Issue / PR health** | Healthy closed:open ratio; maintainer replies in days/weeks, not never |
| 4 | **Docs & examples** | Real README, runnable examples, ideally tests |
| 5 | **Dependency health** | Maintained deps, current-ish versions, no dead core dependency |
| 6 | **Stars / forks** | Popularity proxy only — never the deciding factor |

---

## Scoring guidance

- A repo that clears all 3 hard gates is **eligible**. Among eligibles, rank by soft signals (weight top-down).
- Do not let a high star count rescue a repo that fails extensibility — the user has to build on it.
- If two repos tie, prefer the one with the **cleaner wrapper API** and **better-licensed models**.

## Tunable knobs (change as needed)

```yaml
maintenance_window_months: 12      # drop to 6 for fast-moving fields
allowed_licenses: [MIT, Apache-2.0, BSD-2-Clause, BSD-3-Clause]
require_commercial_use: true        # if true, non-commercial model weights = fail
min_candidates_to_discover: 8
target_final_repos: 4
```
