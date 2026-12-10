# Pediatric pneumonia classification from chest X-rays

**Ashok Rai** · Biomedical Image Analysis · M.Sc. Applied Data Science & AI · SRH University Munich

I found **170 patient IDs in both the official training and test sets**. I removed 457 training images, split the remaining development data by patient, and compared random forests with pretrained ResNet-18 models on the original 624 test images.

The selected model correctly classified **380 of 390 pneumonia images** and **172 of 234 normal images**. That left 10 missed pneumonia images and 62 false positives. This single-center study is for research only.

[Patient audit](results/own/01_overlap.md) · [Results](results/own/04_final_table.md) · [Threshold analysis](results/own/04_threshold.md) · [Full report](report.md)

## Test results

| Model | Sensitivity | Specificity | Accuracy | ROC AUC |
|---|---:|---:|---:|---:|
| Always predict pneumonia | 100% | 0% | 62.5% | 0.500 |
| Random forest on histograms and 8×8 thumbnails | 96.9% | 67.5% | 85.9% | 0.927 |
| Frozen ResNet-18 | 97.2% | 66.7% | 85.7% | **0.954** |
| Fine-tuned ResNet-18 (selected) | **97.4%** | **73.5%** | **88.5%** | 0.943 |

I selected the CNN configuration by mean validation ROC AUC, then chose the highest threshold that kept validation sensitivity at or above 95%. The selected model achieved **86.0% precision** and a test ROC AUC of **0.943** (95% bootstrap CI 0.922–0.961).

### What changed when I moved the threshold?

At 0.5, the fine-tuned model flagged all 390 pneumonia images and 140 normal images. At the validation-selected threshold of approximately 0.996, it produced **78 fewer false positives** and **10 additional false negatives**.

The frozen model ranked images slightly better on the test set. The paired bootstrap interval for the AUC difference included zero (+0.011, 95% CI −0.006 to +0.028). The higher accuracy of the fine-tuned model at the selected threshold therefore gives limited evidence about which model ranks images better.

## Data quality and limitations

- **Patient overlap.** I inferred patient IDs from filenames in the [Kermany et al. dataset](https://doi.org/10.17632/rscbjbr9sj.2) (Mendeley Data V2, CC BY 4.0). Of 5,856 images, 4,043 went to training, 732 to validation and 624 to testing. The [split manifest](splits/patient_split.csv) also records the 457 exclusions. No inferred ID appears in more than one retained split.
- **Image shortcuts.** With only the borders visible, the model still achieved 0.762 AUC. [Masking the outer 15%](results/own/04_masking.md) reduced AUC to 0.924. These results warrant further investigation into which visual cues the model uses.
- **Generalization.** The images came from one hospital and children aged 1–5. Validation AUC reached 0.999, but the model was overconfident on test images. The threshold needs independent evaluation before any clinical use.

## Reproduce the analysis

To review the numbers without training, open the [saved predictions](results/own/04_probs.csv). Filter to `split=test`, use `logit_diff_B` for ROC AUC and compare `p_B` with the full [saved threshold](results/own/03_final_choice.json) for classification.

For a local run with Python 3.11 on macOS or Linux, start from a fresh clone. Rerunning notebooks writes to `results/own/`.

```bash
git clone https://github.com/ashok-rai/bia-pediatric-pneumonia-cxr.git
cd bia-pediatric-pneumonia-cxr
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt jupyterlab
python -m jupyterlab
```

Run the notebooks in order. They download the dataset if needed.

1. [Audit patient IDs](notebooks/01_patient_split_audit.ipynb) and generate the split manifest.
2. [Train random forests](notebooks/02_baselines.ipynb) on intensity, thumbnail and texture features.
3. [Train ResNet-18 variants](notebooks/03_cnn_finetune.ipynb) and save the selected checkpoint, threshold and predictions.
4. [Evaluate the checkpoint](notebooks/04_evaluation_shortcuts.ipynb) with bootstrap intervals, calibration plots, Grad-CAM sanity checks and border masking.

I ran notebook 03 on a Google Colab Tesla T4 and the others locally. The checkpoint is excluded from Git. If using Colab, extract `nb03_outputs.zip` into the repository root before running 04 so that `data/models/03_final.pt` and the matching results are available together.

The archived `before_split/` experiment documents the original image-level split. The comparison above uses only the corrected splits.

[Environment](requirements.txt) · [AI usage log](AI_USAGE_LOG.md)

