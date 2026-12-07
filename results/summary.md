# Kết quả bước 3 · đường tự do

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-custom-zero | custom | zero | 0.00 | 0.00 | — | 136 | — | live |
| base-custom-few | custom | few | 0.10 | 0.05 | — | 523 | 5676 | live |
| base-sql-few | sql | few | 0.07 | 0.00 | 0.30 | 678 | 12460 | live |
| adapted-custom-zero | custom | zero | 0.03 | 0.00 | — | 136 | 5486 | live |
| adapted-sql-few | sql | few | 0.02 | 0.00 | 0.72 | 678 | 43843 | live |

```json
{
 "track": "free",
 "trained_contract": "custom",
 "bench": "data/custom/dev.jsonl",
 "data": "data/custom/train.jsonl",
 "model": "HuggingFaceTB/SmolLM2-135M-Instruct",
 "best_base_prompt": "few",
 "k": 3,
 "n_items": 20,
 "shots": 4,
 "pass_k": {
  "base_best": 0.05,
  "adapted": 0.0
 },
 "mean_score": {
  "base_best": 0.1,
  "adapted": 0.0333
 },
 "tokens_per_solved": {
  "base_best": 5676,
  "adapted": 5486
 },
 "regression": {
  "contract": "sql",
  "base": 0.0,
  "adapted": 0.0,
  "delta": 0.0
 },
 "overlap": {
  "items": 20,
  "exact": 0,
  "near": 0,
  "same_group": 0,
  "examples": []
 }
}
```
