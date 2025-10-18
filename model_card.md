# DRXAI Final Ensemble (Day 17)

**Backbones:** EfficientNet-B3 + ResNet-50  
**Image size:** 384  
**Folds:** 5 (OOF-based tuning)  
**Ensemble weight (α for B3):** 0.50  
**Calibration:** Temperature scaling T=1.121  
**Class thresholds:** 0.45, 0.50, 0.50, 0.35, 0.45  
**TTA:** True

**Artifacts**
- Predictions: `outputs/preds/final_predictions.csv`
- Manifest: `outputs/ensemble_manifest.json`
- Calibration: `outputs/calibration.json`
- OOF confusion: `outputs/figures/oof_confusion_final.png`
- Per-class AP: `outputs/logs/oof_class_AP_final.csv`

> Reproduce: load ckpts listed in the manifest, blend with α, scale logits by T,
> then apply class-wise thresholds to calibrated probabilities.
