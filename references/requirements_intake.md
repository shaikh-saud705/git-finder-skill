# Requirements Intake (Phase 0)

> Run this **only when the requirement is ambiguous**. If the user's ask is already clear, skip straight to Phase 1.

---

## Ask at most 3 of these (pick the ones actually missing)

1. **Language / runtime** — Python? Node? Must it run a specific version?
2. **Must-have vs nice-to-have** — which features are deal-breakers, which are bonus?
3. **Deployment target** — edge device / local GPU / cloud? Any hardware limit (e.g. 6GB VRAM)?
4. **License need** — commercial use required, or research/personal only?
5. **Build vs wrap** — do you want a full app, or a wrapper engine to build your own UI/features on?

Keep it tight — ask only what blocks scouting. Don't interrogate.

---

## Fillable requirement spec (the agent fills this from answers, then restates it)

```yaml
project_one_liner: ""

core_tasks:           # atomic capabilities
  - ""
  - ""

ideal_ecosystem:
  language: ""
  wrapper_libs: []    # e.g. supervision, opencv
  model_registry: ""  # huggingface / roboflow / none

hard_constraints:
  license: ""         # e.g. must allow commercial use
  runtime: ""
  hardware: ""        # e.g. RTX 3050 6GB / Raspberry Pi / cloud

anti_requirements:    # what to avoid
  - ""                # e.g. no model training, no paid API
```

---

## Example (filled)

```yaml
project_one_liner: "Real-time face-recognition camera tracker"

core_tasks:
  - face detection in a live camera stream
  - facial-embedding comparison (match against known faces)
  - object/person tracking across frames

ideal_ecosystem:
  language: python
  wrapper_libs: [supervision, opencv]
  model_registry: huggingface

hard_constraints:
  license: "permissive, commercial use ok"
  runtime: "python 3.10+"
  hardware: "single consumer GPU (6GB VRAM)"

anti_requirements:
  - no training from scratch
  - no paid cloud face APIs
```
