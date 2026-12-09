# Project 4 – Semantic Joins and Value Matching Operators

CS-GY 6513 Big Data (Fall 2026) · Group 12: Three of a Kind

## Overview

This project builds a semantic join operator that matches values referring to the same entity, such as *New Orleans Hornets* and *New Orleans Pelicans*. Since querying an LLM for every pair of values is too costly, we study which values should be sent to it.

For each value, the operator finds the closest match with string similarity and with embedding similarity. If both find the same match, it is accepted. Otherwise, the LLM chooses among the top five candidates or rejects them all.

On the 50 datasets of the [Auto-FuzzyJoin benchmark](https://github.com/chu-data-lab/AutomaticFuzzyJoin), this rule reached the highest mean F1 (0.714) while sending only 45% of the values to the LLM, compared with 0.699 without the LLM and 0.651 when querying it for every value. Most of the gain came from the LLM rejecting wrong candidates.

All results can be reproduced with the notebook in this repository.

## How to run

1. Download `semantic_join_experiments_Final.ipynb` from this repository.
2. Upload it to [Google Colab](https://colab.research.google.com) (**File → Upload notebook**).
3. Select a T4 GPU runtime (**Runtime → Change runtime type**) and click **Runtime → Run all**.

The notebook downloads this repository and the benchmark. It reuses the saved LLM responses in `results/llm_cache.csv`, so the LLM is not queried again. To query the LLM again, set `USE_CACHE = False` (about 30 minutes on a T4 GPU).

Models: `sentence-transformers/all-MiniLM-L6-v2` for embeddings and `Qwen/Qwen2.5-1.5B-Instruct` (greedy decoding) as the LLM.

## Files

| File | Content |
|---|---|
| `semantic_join_experiments_Final.ipynb` | Code and experiments |
| `results/main_results.csv` | Comparison of all rules |
| `results/routing_curve.csv`, `.png` | F1 versus the share of values sent to the LLM |
| `results/candidate_recall.csv` | Effect of the number of candidates |
| `results/per_dataset.csv` | F1 for each dataset |
| `results/report_numbers.csv` | All numbers used in the analysis |
| `results/llm_cache.csv` | Saved LLM prompts and responses |
| `results/environment.txt` | Library and model versions |
