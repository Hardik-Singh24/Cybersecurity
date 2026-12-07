# Detecting Vulnerable C Code with Transformers

Can a model read a C function and tell whether it contains a security vulnerability? This project fine-tunes code-specific transformer models (CodeBERT and GraphCodeBERT) to classify functions as **vulnerable** or **safe**. It compares them with a general-purpose LLM asked the same question with no training.

It was our MSc in Computing (Artificial Intelligence) practicum at Dublin City University, 2026.

## Highlights

- Merged four public vulnerability datasets into **514,348 unique C functions** (73,716 vulnerable).
- Fine-tuned CodeBERT reached **0.87 F1 and 0.75 MCC** on a held-out test set (5K-function dataset).
- Performance held at **0.82–0.87 F1** on datasets of 5K to 20K functions, and cross-validation broadly agreed with the held-out results.
- A zero-shot LLM (Phi-3-mini) scored **0.72 F1 but only 0.37 MCC**. It flagged most code as vulnerable, so its recall was high and its precision low.

## Results

### Fine-tuned CodeBERT, by dataset size

Every dataset is balanced (50% vulnerable). "Cross-val" is the average of 2-fold cross-validation on the training set. "Held-out test" is a final model trained on the full training set and scored once on the unseen 20%.

| Functions | Train / test | Cross-val F1 | Cross-val MCC | Test accuracy | Test precision | Test recall | Test F1 | Test MCC |
|---|---|---|---|---|---|---|---|---|
| 1,000 | 800 / 200 | 0.794 | 0.618 | 0.815 | 0.794 | 0.850 | 0.821 | 0.632 |
| 5,000 | 4,000 / 1,000 | 0.826 | 0.666 | **0.873** | 0.901 | 0.838 | **0.868** | **0.748** |
| 10,000 | 8,000 / 2,000 | 0.834 | 0.684 | 0.847 | 0.946 | 0.735 | 0.827 | 0.711 |
| 15,000 | 12,000 / 3,000 | 0.839 | 0.704 | 0.841 | 0.880 | 0.790 | 0.832 | 0.686 |
| 20,000 | 16,000 / 4,000 | 0.781 | 0.643 | 0.837 | 0.924 | 0.734 | 0.818 | 0.688 |
| 25,000 | 20,000 / 5,000 | 0.837 | 0.712 | — | — | — | — | — |

**Note on the 25K held-out test.** The final 25K model failed to train. It predicted "vulnerable" for every function, which gives accuracy 0.50, recall 1.0 and MCC 0.0, with a loss of 0.693, the value for random guessing. Its cross-validation folds trained normally (MCC 0.71), so this is a failed training run, not a property of the model. The raw output is kept in `CodeBERT/Results/25K/` for transparency.

The raw per-fold, summary and test results for each size are in [`CodeBERT/Results/`](CodeBERT/Results).

### Zero-shot LLM baseline

| Model | Functions | Accuracy | Precision | Recall | F1 | MCC |
|---|---|---|---|---|---|---|
| Phi-3-mini-4k-instruct (no fine-tuning) | 150 (137 valid replies) | 0.664 | 0.612 | 0.882 | 0.723 | 0.367 |

13 of the 150 replies weren't a valid `0` or `1`, so they were left out of the metrics.

**Why MCC matters here:** F1 rewards a model that labels almost everything "vulnerable" on a balanced dataset. MCC uses all four cells of the confusion matrix: 0 means no better than chance, and 1 means perfect. The fine-tuned CodeBERT models reach 0.63–0.75 MCC, close to double the LLM's score.

## Data

| Source | What it contains |
|---|---|
| DiverseVul | Real vulnerable and fixed functions from open-source C/C++ projects |
| CodeXGLUE defect detection (Devign) | Functions from FFmpeg and QEMU, labelled vulnerable or not |
| Juliet test suite (C) | Synthetic test cases for specific vulnerability types (CWEs) |
| CVEfixes (C only) | Code from commits that fixed published CVEs |

The datasets are not included in this repository because of their size. Download them and place them under `Data/` as described in [`data_preparation/datasetCreator.ipynb`](data_preparation/datasetCreator.ipynb).

After merging and removing 24,976 duplicates, the combined set has **514,348 functions (440,632 safe, 73,716 vulnerable)**. Each experiment uses a balanced random sample (seed 42) drawn from it.

## Method

- **Models:** [`microsoft/codebert-base`](https://huggingface.co/microsoft/codebert-base), [`microsoft/graphcodebert-base`](https://huggingface.co/microsoft/graphcodebert-base), and a CodeBERT checkpoint already fine-tuned on Devign ([`mahdin70/codebert-devign-code-vulnerability-detector`](https://huggingface.co/mahdin70/codebert-devign-code-vulnerability-detector)), each fine-tuned as a binary classifier.
- **Evaluation:** a stratified 80/20 train/test split, then 2-fold stratified cross-validation on the training set, then a final model trained on the full training set and scored once on the test set.
- **Settings:** 3 epochs, batch size 4, maximum 128 tokens per function, seed 42.
- **LLM baseline:** the model is asked to reply `0` (safe) or `1` (vulnerable) using greedy decoding. Results are checkpointed every 10 samples.

## Repository structure

```
├── data_preparation/
│   ├── datasetCreator.ipynb          # merge the 4 datasets, remove duplicates
│   └── miniDatasetCreator.ipynb      # draw balanced 1K–25K samples
├── CodeBERT/
│   ├── CodeBERT_finetune_KFold.ipynb            # main experiment
│   ├── CodeBERT_devign_pretrained_KFold.ipynb   # start from a Devign-trained checkpoint
│   └── Results/{1K,5K,10K,15K,20K,25K}/          # fold, summary and test CSVs
├── GraphCodeBERT/
│   └── GraphCodeBERT_finetune_KFold.ipynb
├── LLM/
│   └── llm_zero_shot.ipynb           # Phi-3-mini / Qwen2.5-Coder baseline
└── Data/                             # datasets go here (not committed)
```

## How to run

```bash
pip install -r requirements.txt
```

1. Put the four datasets under `Data/` (see the first cell of `data_preparation/datasetCreator.ipynb` for the exact file names).
2. Run `data_preparation/datasetCreator.ipynb`, then `miniDatasetCreator.ipynb` with the sample size you want.
3. In a model notebook, set `DATASET_PATH` to that sample and run it from inside its folder.

A GPU is strongly recommended. Cross-validation on the 25K dataset took about 3.5 hours.

## Limitations

- **Juliet function names can give away the label.** Juliet's synthetic test cases often name functions `..._bad` or `good...`, which a model could learn instead of the code itself. Scores on real-world projects alone are likely to be lower.
- **The Devign-trained checkpoint may have seen test data.** Devign is also part of our dataset, so treat that model's scores as an upper bound.
- **Long functions are truncated.** Only the first 128 tokens of each function are used, so a vulnerability later in a long function can be missed.
- **Small-scale evaluation:** 2-fold cross-validation with a single seed. The LLM baseline was tested on 150 functions.
- **GraphCodeBERT and Devign-checkpoint results aren't saved here yet.** Only the CodeBERT results are stored in this repository.

## Authors

**Hardik Singh Turna** and **Sergio Arroyo Martin**. MSc in Computing (Artificial Intelligence), Dublin City University.
