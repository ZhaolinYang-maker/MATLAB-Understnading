# randsample — sampling from a population

2026-12-24

```matlab
index = 1:6;
rnd_index = randsample(index,numel(index));
rnd_trials = trials(rnd_index);
```
Default sampling is without replacement. Sampling the entire explicit population 1:n produces a randomized permutation, equivalent in purpose to randperm(n) (output orientation can differ). randsample belongs to Statistics and Machine Learning Toolbox.
Personal intuition: explicitly generate indices, randomize them, then reorganize the underlying data. randperm combines the first two conceptual steps.
