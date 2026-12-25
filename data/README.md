# Benchmark data

The saved questions, model answers and AI judge scores behind the results in `results/`. The models have been retired, so these files are the only way to recompute the numbers.

| Path | Contents |
|---|---|
| `calibration/` | 60 questions, 180 answers, judge scores and tier labels used to set the grading thresholds |
| `full/` | 600 questions, 1,800 answers (3 models), judge scores and tier labels |
| `splits/` | The frozen train and test splits (371 and 121 questions) |
| `memo_bench/` | 40 memo questions, 119 memos, judge scores, and the search queries and source links used |
| `public/mmlu_pro/responses.jsonl` | 900 model answers to 300 MMLU-Pro questions. The questions are not copied here; they come from [TIGER-Lab/MMLU-Pro](https://huggingface.co/datasets/TIGER-Lab/MMLU-Pro) |

**Left out:** the web page text the memo agent read (page titles and links are kept), because it belongs to the original publishers, and the separate pass/fail label files used to check the AI judge.

The questions, answers and memos were written by AI models, apart from 15 hand-written memo questions. They contain errors and invented figures. Do not use them as business facts.

## Recompute the results

This makes no model calls. The scripts expect a key to be set, but any placeholder works.

```bash
pip install -r requirements.txt
export PYTHONPATH=src NEBIUS_API_KEY=placeholder TAVILY_API_KEY=placeholder
python scripts/evaluate.py --full --yes
python scripts/evaluate_memos.py --full --yes
git diff --stat -- results/*.md results/*.csv   # no output means identical
```
