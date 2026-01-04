Proposed default profiles for the production release

| Profile Name | Type | Order | #Threads | Samples | Blocks | Block Size |
| ------------ | ---- | ----- | -------- | ------- | ------ | ---------- |
| Quick Test | R&W | Sequential | 1 | 50 | 25 | 64 |
| Max Sequential | R&W | Sequential | 1 | 100 | 200 | 1024 |
| Random 4K (Q32T1) | R&W | Random | 32 | 200 | 100 | 4 |
| Random 4K (Q1T1) | R&W | Random | 1 | 150 | 50 | 4 |
| Max Write Stress | W | Sequential | 4 | 250 | 500 | 512 |