# Leakage-Audited Cross-Dataset Evaluation of DANN for Brain Tumor MRI Classification

Code and results for the IRIS 27 paper *Domain-Adversarial Training for Brain Tumor MRI Classification: Cross-Dataset Evaluation under Leakage Audit* (Sandra K S).

## Data
- Domain A: [Brain Tumor Classification (MRI)](https://www.kaggle.com/datasets/sartajbhuvaji/brain-tumor-classification-mri), 3,264 images
- Domain B: [Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset), 7,200-image version; 4,334 images after removing near-duplicates of A (r >= 0.90)

Images are not redistributed here.

## Results
All tables and figures come from the full run: 224 x 224 images, 15 epochs, seeds 0, 1 and 2 (`QUICKRUN = False`). CSV values have the precision printed in the notebook. Calibration, AUROC, t-SNE and Grad-CAM use seed 0 only.

| Arm | A test | B-clean test |
|---|---|---|
| ERM, trained on A | 0.932 | 0.975 |
| ERM + strong aug., trained on A | 0.903 | 0.941 |
| DANN, A to B | 0.926 | 0.952 |
| ERM, trained on B | 0.894 | 0.984 |
| ERM + strong aug., trained on B | 0.881 | 0.976 |
| DANN, B to A | 0.861 | 0.980 |
| Pooled ERM | 0.949 | 0.995 |
| Pooled DANN | 0.961 | 0.996 |

## Notes and corrections
- **Replaced files:** an earlier upload contained tables and figures from a small smoke test (`QUICKRUN = True`: 60 images per class, one seed). They did not correspond to the paper and have been replaced.
- **Correction to the paper's Discussion:** it says the overlap effect was "exactly zero" for DANN. The correct figure is 4.1 points (0.994 on B-twins, 0.952 on B-clean), as in Fig. 3 and `table5_leakage_inflation.csv`.
- **Metadata probe:** in the smoke test, a classifier using file metadata alone reached 65-70% accuracy (majority-class baseline 27.5%). It was not repeated on the full data and is not reported in the paper. Shortcut cues in these datasets therefore cannot be ruled out.
- **Audit limits:** flipped or rotated copies are not detected, and there are no patient identifiers, so residual overlap is possible.
- **Seeds:** intervals reflect test-image sampling, not training variation. The A to B difference between DANN and ERM varies by seed (-2.0, -0.4, -4.5 points).
