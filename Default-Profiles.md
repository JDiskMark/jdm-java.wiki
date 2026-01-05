Proposed default profiles for the production release

| Profile Name | Type | Order | #Threads | Samples | Blocks | Block Size |
| ------------ | ---- | ----- | -------- | ------- | ------ | ---------- |
| Quick Test | R&W | Sequential | 1 | 50 | 25 | 64 |
| Max Sequential | R&W | Sequential | 1 | 100 | 200 | 1024 |
| Random 4K (Q32T1) | R&W | Random | 32 | 200 | 100 | 4 |
| Random 4K (Q1T1) | R&W | Random | 1 | 150 | 50 | 4 |
| Max Write Stress | W | Sequential | 4 | 250 | 500 | 512 |

## Quick Test

<img width="895" height="615" alt="image" src="https://github.com/user-attachments/assets/61ac33f0-6b8c-4fdb-adf6-8327a93da1b3" />

## Max Sequential

<img width="895" height="615" alt="image" src="https://github.com/user-attachments/assets/5eca5673-d582-4a45-9ddd-24bdf0a9ef8e" />

## Random 4K (Q32T1) > (T32)

Alternatively I'm thinking to rename this to `Random 4K (T32)` as we don't have explicit control of queue.

<img width="895" height="615" alt="image" src="https://github.com/user-attachments/assets/cb14651e-a033-4c70-b5a5-eabbdfc59e1b" />

## Random 4K (Q1T1) > (T1)

<img width="895" height="615" alt="image" src="https://github.com/user-attachments/assets/9834394a-683e-4be6-8f99-0a538bd8bf00" />

## Max Write Stress

<img width="895" height="615" alt="image" src="https://github.com/user-attachments/assets/2bc5c0d5-ca3b-49de-9205-8b7be030f1a8" />
