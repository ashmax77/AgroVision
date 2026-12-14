# AgroVision

**Explainable crop leaf disease classification — with a focus on real-world generalization.**

AgroVision trains computer vision models to classify leaf diseases, then measures how well those models hold up when images leave the lab and enter the field. Predictions are paired with Grad-CAM explanations so a grower (or reviewer) can see *what* the model attended to, not only the class label.

---

## Why this project exists

Many plant-disease benchmarks (notably **PlantVillage**) were captured under relatively controlled conditions: plain backgrounds, consistent lighting, close framing. Field images introduce cluttered backgrounds, uneven light, and varied camera angles. That **domain shift** is a known failure mode for leaf disease classifiers — and the interesting research problem.

AgroVision is not “download a Kaggle set, train a CNN, report 99% accuracy.” The core experiment asks:

> How does performance change between **controlled** images and **previously unseen field** images when disease classes are carefully aligned and duplicates are removed?

---

## Research scope (v1)

| Axis | Choice |
|------|--------|
| Crops | Tomato and potato (limited class set first) |
| Controlled domain | PlantVillage |
| Field / in-the-wild domain | PlantDoc (and aligned field imagery) |
| Prep | Class alignment across datasets; deduplication before evaluation |
| Explainability | Grad-CAM heatmaps over leaf regions |

Later crops (e.g. rice) can join once labelled field data and class maps are solid.

---

## What we measure

- **Macro F1-score** — primary classification quality across classes  
- **Per-class recall** — which diseases the model misses  
- **Model size** — parameters / disk footprint  
- **Inference latency** — practical deployability  
- **Domain gap** — controlled-test vs field-test performance delta  

---

## Technical stack

| Component | Technology |
|-----------|------------|
| Deep learning | PyTorch, TorchVision |
| Image processing | OpenCV, Albumentations |
| Baseline | Custom CNN trained from scratch |
| Transfer learning | ResNet50, EfficientNet-B0, MobileNetV3 |
| Training | Augmentation, regularization, early stopping |
| Optimization | AdamW, learning rate scheduling |
| Explainable AI | Grad-CAM |
| Experiment tracking | MLflow |
| Model optimization | ONNX (optional quantization later) |
| Inference API | FastAPI |
| Application | Next.js |

---

## Repository map

```
data/           Datasets, class alignment, controlled vs field splits
notebooks/      EDA and domain-gap exploration
src/            Models, training, evaluation, Grad-CAM, ONNX export
configs/        Experiment configurations
experiments/    MLflow runs and experiment notes
api/            FastAPI inference + explanation endpoints
web/            Next.js client for upload → predict → Grad-CAM
scripts/        Download, train, evaluate, export entrypoints
docs/           Methodology, domain-shift notes, references
artifacts/      Checkpoints and ONNX outputs (not committed)
```

Each folder has a short README describing what belongs there.

---

## Status

**Skeleton / portfolio layout.** Folder structure and documentation are in place. Implementation (data pipelines, training, API, UI) follows as concepts are learned and experiments are run.

### Roadmap

1. Data acquisition + class alignment + dedup + domain splits  
2. Baseline custom CNN on controlled data  
3. Transfer learning (ResNet50 / EfficientNet-B0 / MobileNetV3)  
4. Domain-gap evaluation (controlled vs field) + Grad-CAM review  
5. FastAPI inference service  
6. Next.js demo UI  
7. ONNX export and latency / size reporting  

---

## Non-goals (for now)

- Full multi-crop production SaaS  
- Treating high accuracy on controlled-only test sets as success  
- Shipping large datasets or model weights in git  

---

## License

To be decided. Dataset licenses (PlantVillage, PlantDoc) must be respected independently of this repository’s license.
