# Multitask CodeBERT for joint vulnerability and SATD detection (NLBSE'27 tool competition)

One model reads a C/C++ function with its comments and predicts two binary labels, **[vulnerability, SATD]**.
Data: [`NLBSE/nlbse27-code-comment-classification`](https://huggingface.co/datasets/NLBSE/nlbse27-code-comment-classification) (derived from MADE-WIC, CC BY 4.0; not redistributed here).

## Approach
Same architecture as the official baseline (CodeBERT, shared encoder, two sigmoid outputs, 124.6M parameters) with:
1. **Comments first:** comments are fed before the code, `<s> comments </s></s> code </s>`, truncating code before comments at 512 tokens.
2. **Class-weighted loss:** positives weighted by `sqrt(N_neg / N_pos)` (1.43 vulnerability, 7.72 SATD).
3. **Per-label thresholds** tuned on a validation subset (reported as a sensitivity analysis; the submitted model uses 0.5 / 0.5).

## Results on the public test split (30,655 functions)
| Approach | Vuln. F1 | SATD F1 | Mean F1 | GFLOPs/func | ms/func (T4) | Score* |
|---|---|---|---|---|---|---|
| TF-IDF + LR (tuned t) | 0.748 | 0.795 | 0.772 | n/a | 0.07 | n/a |
| Official baseline (t=0.5, re-scored) | 0.939 | 0.881 | 0.910 | 38.50 | 7.23 | 0.9443 |
| **Ours (t=0.5, submitted)** | 0.926 | 0.932 | **0.929** | 39.34 | 7.24 | **0.9554** |
| Ours (tuned t = 0.44 / 0.10) | 0.925 | 0.931 | 0.928 | 39.34 | 7.24 | 0.9550 |

\*Score = 0.6 * meanF1 + 0.2 * (5 - runtime_s)/5 + 0.2 * (5000 - GFLOPs)/5000, with runtime per function measured as batched prediction time (batch 64, fp16) over the test split / 30,655. Verify against the official evaluator.

The gain comes from SATD (+0.049 F1; 46 vs 3 discordant pairs vs the baseline); vulnerability F1 is 0.014 lower after one epoch. Full tables, McNemar tests and bootstrap intervals: `results/`.

## Repository layout
```
notebook/   NLBSE27_multitask_revised_protocol.ipynb  (executed, with outputs; Colab T4)
results/    every output of the notebook (CSV/JSON/PNG) and cached test/validation probabilities (*.npy)
paper/      LaTeX source (IEEEtran, anonymized) and figures
data/       how to obtain the dataset (not stored here)
```

## Reproducing
**Without retraining:** `results/*.npy` hold the predicted probabilities (columns: vulnerability, SATD) for validation (`*_val.npy`, 5,000-function threshold-selection subset) and test (`*_test.npy`) of `main` (ours), `baseline` and `tfidf`. All metrics in `results_main.csv` follow from these and the dataset labels.

**From scratch:** open the notebook in Colab, select a T4 GPU and run all cells. The notebook mounts Google Drive and caches the checkpoint (`nlbse27_model_clean_v2`) and results (`nlbse27_results_clean_v2`); training the main model takes about 79 min, each ablation run (4 variants x 3 seeds on 10% of the data) is cached and resumable. Seeds: split 42, ablation 42-44. Environment: `results/environment.json`.

## Protocol notes
- 10% of train held out for validation (stratified, seed 42), split into a 5,000-function threshold-selection subset and a 16,459-function development subset (used only for the ablation).
- Exact duplicates in train and any overlap with validation/test are removed from training; every approach is also scored on a clean test subset (`Split = clean test` in `results_main.csv`).
- The public test split is not used for choosing thresholds, variants or hyperparameters.
- `error_analysis_sample.csv`: 30 sampled errors; the manual category column is `PENDING_MANUAL_ANNOTATION` in the raw output.

## Attribution and license
Dataset, task definition and baseline come from the official NLBSE'27 repository (<https://github.com/nlbse2027/code-comment-classification>). Code: MIT (see `LICENSE`). Data: MADE-WIC, CC BY 4.0, not redistributed.
