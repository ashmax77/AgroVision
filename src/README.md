# src/

Core Python package for AgroVision (to be implemented).

| Subfolder | Responsibility |
|-----------|----------------|
| `data/` | Loaders, class alignment helpers, dataset adapters |
| `models/` | Custom CNN + ResNet50 / EfficientNet-B0 / MobileNetV3 wrappers |
| `training/` | Train loop, AdamW, schedulers, early stopping, regularization |
| `explainability/` | Grad-CAM generation and overlay helpers |
| `evaluation/` | Macro F1, per-class recall, latency, size, domain-gap reports |
| `export/` | ONNX conversion and optional quantization |

Keep experiment knobs in `configs/`; keep one-off scripts in `scripts/`.
