# configs/

Experiment configuration files (YAML/JSON once training starts).

Expected knobs:

- Model name (custom CNN, ResNet50, EfficientNet-B0, MobileNetV3)
- Input size, batch size, epochs, early-stopping patience
- AdamW learning rate and schedule
- Augmentation presets
- Paths to controlled vs field splits

One config per reproducible run; pair with MLflow in `experiments/`.
