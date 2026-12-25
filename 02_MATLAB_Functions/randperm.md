# randperm — randomized indices

2026-12-24

## Personal interpretation（转述）
randperm takes a scalar n and conceptually creates 1:n, then shuffles these indices. Use the result as an input to an existing vector to reorder that vector.

```matlab
trials = [4 5 6 4 5 6];
rnd_index = randperm(numel(trials)); % e.g. [5 3 1 6 2 4]
rnd_trials = trials(rnd_index);     % [5 6 4 6 5 4] for that example
```
randperm(n) returns a permutation of 1:n without replacement; randperm(n,k) returns k distinct indices. It does not receive the data itself. The indexing step rearranges the data without changing its multiset.
See also randsample and array indexing.
