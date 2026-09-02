# Sleep apnea detection using EEG and respiratory signals: A multimodal signal fusion multiscale transformer model

MSc thesis project — detecting sleep-disordered-breathing events and estimating apnea severity
from **EEG + respiratory signals** on the UCD Sleep Apnea Database.

The work replicates the multimodal multiscale Transformer of Zhang et al. (2025) and asks a
substitution question: can EEG replace ECG as the physiological input to that architecture?

## Dataset

**UCDDB** — St. Vincent's University Hospital / University College Dublin Sleep Apnea Database
(PhysioNet), 25 full-night PSG recordings.

| Signal | Channel(s) | Native rate |
|---|---|---|
| EEG | `C3A2`, `C4A1` | 128 Hz |
| SpO₂ | `SpO2` | 8 Hz |
| Airflow | `Flow` | 8 Hz |
| Respiratory effort | `ribcage`, `abdo` | 8 Hz |
| Sleep stage | `ucddb0XX_stage.txt` | per 30 s epoch |
| Event labels | `ucddb0XX_respevt.txt` | onset + duration |

**Labels.** A segment is positive if an apnea/hypopnea overlaps it. Only AASM AHI-defining classes
are used (`APNEA-O/-C/-M`, `HYP-O/-C/-M`); periodic breathing (`PB`, n=91) and `POSSIBLE` (n=19)
are excluded as non-AHI-defining / low-confidence — 3.2 % of annotations.

## Experiments

| # | Tag | Signals | Cohort | Evaluation |
|---|---|---|---|---|
| **Ex1** | `*_rep` | EEG + SpO₂ | 21 | 4:1 leave-out × 5 random repeats (paper's protocol) |
| **Ex2** | `*_exp21hr` | + high-resolution respiratory branch | 21 | 4:1 leave-out, 5 disjoint blocks |
| **Ex3** | `*_win30` | 30 s window / 50 % overlap / ≥10 s label | 21 | 4:1 leave-out |
| **Ex4** | `*_eff41` | + effort | 21 | 4:1 leave-out |

Every experiment runs in two EEG modes: `filtered` (broadband, 2 ch) and `subband`
(δ/θ/α/β/γ × 2 ch = 10 ch).


## Repository layout

```
masters_dissertation/
├── Thesis.ipynb                      # main notebook: preprocessing → model → Ex1–4 → figures → SHAP
├── sleep_apnea_thesis.code-workspace # VS Code workspace (pairs this repo with the local UCDDB folder)
│
├── checkpoints/                      # per-fold weights + loss logs from the 10-fold baseline run
│   ├── {filtered,subband}_fold<k>.pt
│   └── {filtered,subband}_fold<k>_loss_log.csv
│
├── kaggle_out/                       # everything pulled back from the Kaggle runs
│   ├── results/                      #   cv_<tag>.csv (12 tags) + oof_<tag>_fold<k>.npz (80 folds)
│   ├── figs/                         #   <tag>_results.png as emitted by each run
│   ├── thesis_fig/                   #   Experiment<N>_{filtered,subband}_{results,training}.png
│   ├── RESULTS_MASTER_v2.csv         #   consolidated table: every experiment × EEG mode
│   ├── ANALYSIS_pooled.csv           #   pooled AUC/Sen/Spe/F1 + severity @0.5 / @best / CV
│   ├── ANALYSIS_per_recording.csv    #   AHI bias, MAE, LoA, Pearson, ordinal AUCs
│   ├── SEVERITY_CALIBRATED.csv       #   severity at 0.5, at best threshold, and leakage-free CV
│   ├── recording_<tag>.csv           #   per patient: pred_AHI vs official_AHI, severity match
│   ├── final_results.csv             #   per-fold metrics of the baseline run
│   ├── final_summary_eff10.csv       #   Ex4 headline numbers per EEG mode
│   ├── threshold_sweep_filtered_exp21hr.csv   # severity accuracy / AHI MAE vs decision threshold
│   ├── CHANNEL_IMPORTANCE_filtered_eff10.csv  # SHAP share + permutation AUC drop per resp channel
│   ├── shap_filtered_eff10_folds.csv          #   per-fold SHAP shares behind the above
│   ├── perm_filtered_eff10_folds.csv          #   per-fold permutation AUC drops behind the above
│   ├── X_eeg_filtered_win30.npy      #   cached 30 s EEG feature memmap (~1.2 GB)
│   └── *.log                         #   raw Kaggle run logs
│
├── dataset_fig/                      # dataset-level figures: class / stage distribution, sub-bands
├── sub_exploration_003/              # single-subject deep dive: ucddb003_explore.ipynb + PNGs
├── paper/                            # reference literature (PDFs) + extracted notes
└── .kaggle/                          # Kaggle API token — local only, never committed
```


## Outputs

| File | Contents |
|---|---|
| `results/cv_<tag>.csv` | one row per fold: `acc, sen, spe, f1, auc, n_test, test_subj` |
| `results/oof_<tag>_fold<k>.npz` | raw out-of-fold predictions: `prob`, `true`, `subj` — the source for all re-analysis |
| `recording_<tag>.csv` | per patient: `pred_AHI`, `official_AHI`, `pred_sev`, `actual_sev`, `sev_match` |
| `MASTER_SUMMARY.csv` | all experiments × both EEG modes, mean ± sd |
#| `SEVERITY_CALIBRATED.csv` | severity at 0.5, at the best threshold, and **leakage-free CV** |
| `figs/<tag>_results.png` | 6 panels: ROC, confusion, per-fold bars, severity confusion, ordinal ROC, Bland–Altman |
| `figs/<tag>_training.png` | training curves + Bland–Altman by severity group |


## Results


| Experiment | Acc | **Sen** | Spe | **AUC** |
|---|---|---|---|---|
| Ex1 Replication (EEG + SpO₂) | .775 | .621 | .840 | .840 |
| Ex2 + airflow | .811 | .664 | .862 | **.841** |
| Ex3 30 s / 50 % overlap | **.842** | .451 | **.916** | .812 |
| **Ex4 + resp effort** | .826 | **.707** | .856 | .832 |
| *Zhang et al., ECG + SpO₂* | *.906* | *.692* | *.962* | *–* |


## Reference

Zhang, Y. *et al.* (2025). *Deep Learning for Obstructive Sleep Apnea Detection and Severity
Assessment: A Multimodal Signals Fusion Multiscale Transformer Model.*
**Nature and Science of Sleep**, 17:1–15. UCD results: Acc 90.56 / Sen 69.22 / Spec 96.21.

Dataset: St. Vincent's University Hospital / University College Dublin Sleep Apnea Database,
PhysioNet — <https://physionet.org/content/ucddb/1.0.0/>

** AI tools were used to assist with code development and debugging. All generated code was reviewed, modified where necessary, and tested by the author.