# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.09 | 0.08 | 1.00 | 947 | 18592 | live |
| base-tool-few | tool | few | 0.28 | 0.27 | 1.00 | 1916 | 13883 | live |
| base-sql-few | sql | few | 0.28 | 0.15 | 0.76 | 471 | 1783 | live |
| adapted-tool-zero | tool | zero | 0.98 | 0.98 | 1.00 | 1056 | 3454 | live |
| adapted-sql-few | sql | few | 0.39 | 0.32 | 1.00 | 471 | 1316 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.2667,
  "adapted": 0.9833
 },
 "tokens_per_solved": {
  "base_best": 13883,
  "adapted": 3454
 },
 "regression": {
  "contract": "sql",
  "base": 0.15,
  "adapted": 0.3167,
  "delta": 0.1667
 }
}
```
