Proposed default profiles for the production release

| Profile Name | Type | Order | #Threads | Samples | Blocks | Block Size |
| ------------ | ---- | ----- | -------- | ------- | ------ | ---------- |
| Quick Test | R&W | Sequential | 1 | 50 | 25 | 1024 |
| Max Sequential Speed | R&W | Sequential | 1 | 100 | 200 | 1024 |
| Random 4K (T32) | R&W | Random | 32 | 200 | 100 | 4 |
| Random 4K (T1) | R&W | Random | 1 | 150 | 50 | 4 |
| Max Write Stress (T4) | W | Sequential | 4 | 250 | 500 | 512 |

## Quick Test

<img width="895" height="615" alt="image" src="https://github.com/user-attachments/assets/5ca184f9-6023-4e91-bb73-4130de75ccfe" />

## Max Sequential Speed

<img width="895" height="615" alt="image" src="https://github.com/user-attachments/assets/e19aa76e-d685-44c5-bdbe-933018fb485a" />

## Random 4K (T32)

Updated from `Random 4K (Q32T1)` as we don't have explicit control of queue atm.

<img width="895" height="615" alt="image" src="https://github.com/user-attachments/assets/846d34a3-4403-4709-8e2e-44d693e5fb21" />

## Random 4K (T1)

<img width="895" height="615" alt="image" src="https://github.com/user-attachments/assets/f50bb3e6-4f9d-4077-84e8-7adb85d6ffb0" />

## Max Write Stress (T4)

<img width="895" height="615" alt="image" src="https://github.com/user-attachments/assets/34f58a73-eff8-44f1-84c3-b41f1fd9de68" />
