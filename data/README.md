# data/

Dataset workspace for AgroVision’s domain-shift experiments.

## Layout

| Path | Purpose |
|------|---------|
| `raw/` | Original downloads (PlantVillage, PlantDoc). Not committed. |
| `processed/` | Class-aligned, deduplicated images ready for training. |
| `splits/` | Train / val / **controlled_test** / **field_test** manifests or folders. |

## Rules

- Align disease class names across sources before any training or eval.
- Remove duplicate or near-duplicate images before reporting metrics.
- Keep large binaries out of git (see root `.gitignore`).
- Document crop/class maps used for tomato and potato in `docs/` when ready.
