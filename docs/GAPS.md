# Translation results and remaining gaps

The initial pass on 8 December 2026 assessed 19,393 functions from the original Xbox 360 game. The totals cover only functions selected for that pass. They do not measure how much of the game is playable.

| Outcome | Functions |
| --- | ---: |
| Passed translation checks | 18,614 |
| Failed translation or validation | 82 |
| Refused or unjudged | 697 |

## Why 82 functions failed

| Reason | Functions |
| --- | ---: |
| Read from machine code during comparison | 28 |
| Build failed | 16 |
| Unexpected call target | 13 |
| Failed only on hidden test cases | 12 |
| No catalogue entry for translation | 7 |
| Call argument mismatch | 3 |
| Test timed out | 2 |
| Memory mismatch | 1 |

The 697 unjudged or refused cases included functions with too few valid test inputs and functions that exceeded the preparation time limit.

## Static shaders

The first build identified 137 shader containers. All 126 converted shaders compiled to bytecode. The converter could not handle 11 shaders. Seven used export register 63, three used vertex texture fetches and one used the boolean instruction `COND_EXEC_PRED_CLEAN`.
