# Transformer Classification of Central Bank Statements

Academic NLP project at FEUP. Explores full fine-tuning of FinBERT and BERT-base, LoRA parameter-efficient fine-tuning and a separate historical prompted baseline on monetary-policy language.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Lucasalf21/PLN-transformer-classification/blob/main/project2.ipynb)

[View the notebook with saved outputs](project2.ipynb)

## Historical results (Macro F1)

| Model | Stance | Temporal | Certainty |
|---|---:|---:|---:|
| FinBERT (full) | 0.710 | 0.865 | 0.770 |
| FinBERT + LoRA | Not recorded | 0.866 | 0.780 |
| BERT-base (full) | 0.692 | 0.866 | 0.771 |

The notebook preserves the original experimental output. LoRA certainty achieved 0.780 Macro F1 against 0.770 for full FinBERT, training approximately 0.27% of model parameters. No final LoRA stance score was recorded, so it is not reported.

## Reproduce in Colab

1. Open the notebook (while this repository is private, sign into GitHub and authorize Colab's access if prompted).
2. Choose Runtime → Change runtime type → GPU.
3. Run the setup cell. It installs dependencies and retrieves the original dataset with a SHA-256 integrity check.
4. Run the preprocessing and model sections in order. Each experiment trains and evaluates a model; checkpoints are generated in the temporary runtime. Full reproduction is expensive and may require more than one free Colab session.

The optional hosted-model section is historical and disabled by default. The results are archived from coursework; the adapted notebook has not been retrained on Colab. The original split uses task-specific stratification, so use caution comparing with the classical project's split. The original source notebook remains unchanged.

## Data

WCB dataset, *Words That Unite The World*, available on [Hugging Face](https://huggingface.co/datasets/gtfintechlab/all_annotated_sentences_25000) (CC BY-NC-SA 4.0). The setup retrieves the same CSV from a pinned commit of [the classical classification project](https://github.com/Lucasalf21/PLN-text_classification). Data licensing remains separate from the notebook code.
