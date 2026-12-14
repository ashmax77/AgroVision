# api/

FastAPI inference service (planned).

Intended surface:

- `POST /predict` — leaf image → disease class + confidence
- Grad-CAM overlay (image or base64) for explainability
- Health/model-metadata endpoints (name, version, latency budget)

Consumes exported weights from `artifacts/` (PyTorch or ONNX).
