# notebooks/

Exploratory notebooks — not the training source of truth.

Typical uses:

- Class balance and sample counts (PlantVillage vs PlantDoc)
- Visualizing domain shift (backgrounds, lighting, framing)
- Spot-checking Grad-CAM overlays after early runs
- Prototyping augmentations before locking them in `configs/`

Production training and evaluation live under `src/` and `scripts/`.
