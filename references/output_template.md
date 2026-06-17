# Output Template (Phase 3)

> The exact report shape. The agent must follow this — never improvise a format. This is the single fix for the original "format specified below" loophole.

---

## Header (always first)

```
## 🔭 Repository Scout Report

**Requirement:** <one-line restatement>
**Core Tasks parsed:** <task A · task B · task C>
**Hard constraints:** <license / runtime / hardware>
**Candidates discovered:** <n>  →  **passed gates:** <m>
```

---

## Per-repo block (repeat for each survivor, top 3–4)

```
### [N]. <repo name> — <one-line what-it-is>

- **URL:** <verified github url>
- **License:** <exact license> ✅ permissive / ⚠️ flag-reason
- **Activity:** last commit <date> · ⭐ <stars> · issues <open>/<closed>
- **Core tasks covered:** ✅ <covered> | ❌ <not covered>
- **Architecture / key modules:** <2–4 lines: structure & data flow from ingestion>
- **Pre-trained models / registry:** <yes/no — which (HF / Roboflow / bundled)>
- **Extensibility (wrapper-fit):** <how you layer your feature on top without rewriting the engine>
- **Quickstart (so the next dev/AI can use it directly):**
  - Install: `<exact install command, e.g. pip install X>`
  - Key API: `<main class / function entry points to call>`
  - Minimal use: `<5–12 line fenced snippet: import + core call using the library's OWN public API>`
  - Docs: `<link to the repo's README/docs>`
- **Gaps / risks:** <what it does NOT do; what you must still build>
- **Gate result:** ✅ PASS  (+ any soft-signal concern)
```

---

## Footer (always last)

```
---

### ✅ Recommendation
**Best pick:** <repo> — <one-line why>.
**Pick the runner-up instead if:** <condition>.

### 🪂 Fallback (if nothing fully fits)
**Closest base:** <repo> — missing: <X, Y>. You'd build <Z> on top.
```

---

## Formatting rules
- Use ✅ / ⚠️ / ❌ icons consistently as above.
- Never show a stat you didn't fetch — use `UNVERIFIED`.
- Keep each repo block scannable: short lines, no walls of text.
- Always include the Recommendation **and** Fallback, even when 3–4 repos pass.
- The **Quickstart** snippet must reflect the repo's **real** public API (from its README/docs) — never invent API calls. Keep it ~15 lines max: show how to install and call the library, **not** how to build the user's full application.
