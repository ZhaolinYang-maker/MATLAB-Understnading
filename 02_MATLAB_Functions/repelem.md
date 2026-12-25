# repelem — repeat individual elements

2026-12-24

```matlab
repelem([4 5 6],3) % [4 4 4 5 5 5 6 6 6]
repmat([4 5 6],1,3) % [4 5 6 4 5 6 4 5 6]
```
Both produce the same counts in this example but different initial order. After global randomization, either can support balanced trial construction.
PSYC353 used repelem(cue,n_trials_per_combo) inside nested loops, then appended the values to corresponding trial vectors.
