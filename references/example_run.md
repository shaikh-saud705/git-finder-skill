# Example Run (format demonstration)

> ⚠️ **This is a teaching example for the OUTPUT SHAPE only.** The repo *names* are real, but the **stats below (stars, dates) are illustrative placeholders** written by hand. The live agent MUST fetch real values at runtime and must never copy these numbers. This file exists so the agent matches the report *structure*, not to provide data.

---

## INPUT

> "I want to build a real-time face-recognition camera tracker, leveraging a wrapper engine like supervision so I don't rewrite the heavy modeling. Python, single 6GB GPU, must allow commercial use."

---

## OUTPUT

## 🔭 Repository Scout Report

**Requirement:** Real-time face-recognition camera tracker on a wrapper engine.
**Core Tasks parsed:** face detection in live stream · facial-embedding comparison · multi-frame tracking
**Hard constraints:** permissive + commercial-use license · Python 3.10+ · 6GB VRAM
**Candidates discovered:** 9  →  **passed gates:** 3

---

### 1. supervision (Roboflow) — reusable CV utilities for detection, tracking & annotation

- **URL:** https://github.com/roboflow/supervision
- **License:** MIT ✅ permissive
- **Activity:** last commit `<DATE — fetch>` · ⭐ `<n — fetch>` · issues `<open>/<closed>`
- **Core tasks covered:** ✅ tracking, annotation, stream IO glue | ❌ face embeddings (it's model-agnostic, you bring the recogniser)
- **Architecture / key modules:** detection/tracking abstractions + annotators; plugs onto any detector's output. Clean dataflow: detections → tracker → annotated frames.
- **Pre-trained models / registry:** no bundled models — integrates with Roboflow / any model
- **Extensibility (wrapper-fit):** ⭐ highest — this is the *engine layer* you asked for; layer a face recogniser on top of its tracker
- **Quickstart (so the next dev/AI can use it directly):**
  - Install: `pip install supervision`
  - Key API: `sv.ByteTrack` (tracking) · `sv.BoxAnnotator` / `sv.LabelAnnotator` · `sv.Detections.from_ultralytics(...)`
  - Minimal use:
    ```python
    import supervision as sv
    from ultralytics import YOLO

    model = YOLO("yolov8n.pt")
    tracker = sv.ByteTrack()
    box = sv.BoxAnnotator()

    result = model("frame.jpg")[0]
    detections = sv.Detections.from_ultralytics(result)
    detections = tracker.update_with_detections(detections)
    annotated = box.annotate(scene=image.copy(), detections=detections)
    ```
  - Docs: https://supervision.roboflow.com
- **Gaps / risks:** not a face library by itself; you pair it with a recogniser
- **Gate result:** ✅ PASS

### 2. deepface (serengil) — lightweight face recognition & analysis framework

- **URL:** https://github.com/serengil/deepface
- **License:** MIT ✅ permissive
- **Activity:** last commit `<DATE — fetch>` · ⭐ `<n — fetch>` · issues `<open>/<closed>`
- **Core tasks covered:** ✅ detection + embedding + verification | ❌ multi-object tracking
- **Architecture / key modules:** wraps multiple backends (VGG-Face, Facenet, ArcFace) behind one API; `verify()` / `represent()` entry points.
- **Pre-trained models / registry:** yes — auto-downloads weights
- **Extensibility (wrapper-fit):** high — call `represent()` per tracked face from supervision's tracker
- **Quickstart (so the next dev/AI can use it directly):**
  - Install: `pip install deepface`
  - Key API: `DeepFace.verify(...)` · `DeepFace.represent(...)` · `DeepFace.analyze(...)`
  - Minimal use:
    ```python
    from deepface import DeepFace

    # same person? -> verification
    result = DeepFace.verify(img1_path="a.jpg", img2_path="b.jpg")
    print(result["verified"], result["distance"])

    # embedding for a tracked face crop
    embedding = DeepFace.represent(img_path="a.jpg", model_name="Facenet")
    ```
  - Docs: https://github.com/serengil/deepface
- **Gaps / risks:** ⚠️ confirm each model backend's own license is commercial-OK before shipping
- **Gate result:** ✅ PASS (verify per-model weights)

### 3. InsightFace (deepinsight) — state-of-the-art face analysis

- **URL:** https://github.com/deepinsight/insightface
- **License:** code MIT ✅ / ⚠️ **many pretrained models are non-commercial / research-only**
- **Activity:** last commit `<DATE — fetch>` · ⭐ `<n — fetch>` · issues `<open>/<closed>`
- **Core tasks covered:** ✅ best-in-class detection + embeddings | ❌ tracking
- **Architecture / key modules:** `app.FaceAnalysis` pipeline (detect → align → embed).
- **Pre-trained models / registry:** yes — but license-restricted weights
- **Extensibility (wrapper-fit):** high accuracy, but the ⚠️ flag matters for your commercial requirement
- **Quickstart (so the next dev/AI can use it directly):**
  - Install: `pip install insightface onnxruntime`
  - Key API: `insightface.app.FaceAnalysis` → `.prepare(...)` → `.get(img)`
  - Minimal use:
    ```python
    import cv2
    from insightface.app import FaceAnalysis

    app = FaceAnalysis(name="buffalo_l")
    app.prepare(ctx_id=0, det_size=(640, 640))

    faces = app.get(cv2.imread("face.jpg"))
    for f in faces:
        print(f.bbox, f.embedding.shape)  # detection box + 512-d embedding
    ```
  - Docs: https://github.com/deepinsight/insightface
- **Gaps / risks:** ⚠️ **split license** — code is fine, but you must check each model's terms; some block commercial use
- **Gate result:** ✅ PASS (code) / ⚠️ license-gated on weights

---

### ✅ Recommendation
**Best pick:** **supervision + deepface** — supervision is the tracking/engine layer you explicitly wanted; deepface drops in MIT-licensed recognition with auto-downloaded weights. Together they cover all three core tasks with clean commercial licensing.
**Pick InsightFace instead if:** you need top accuracy *and* can satisfy its model licenses (or use it research-only).

### 🪂 Fallback (if nothing fully fits)
**Closest base:** supervision alone — missing: the recogniser. You'd wire any MIT face-embedding model onto its tracker output.
