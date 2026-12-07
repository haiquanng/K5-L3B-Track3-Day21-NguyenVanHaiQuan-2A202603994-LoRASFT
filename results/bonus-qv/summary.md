# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.09 | 0.07 | 1.00 | 947 | 18775 | live |
| base-tool-few | tool | few | 0.28 | 0.25 | 1.00 | 1917 | 14243 | live |
| base-sql-few | sql | few | 0.30 | 0.17 | 0.72 | 471 | 1682 | live |
| adapted-tool-zero | tool | zero | 0.98 | 0.93 | 1.00 | 1055 | 3465 | live |
| adapted-sql-few | sql | few | 0.28 | 0.18 | 0.95 | 471 | 1809 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.25,
  "adapted": 0.9333
 },
 "tokens_per_solved": {
  "base_best": 14243,
  "adapted": 3465
 },
 "regression": {
  "contract": "sql",
  "base": 0.1667,
  "adapted": 0.1833,
  "delta": 0.0166
 }
}
```
