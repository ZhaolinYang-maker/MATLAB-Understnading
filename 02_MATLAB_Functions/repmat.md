# repmat — replicate an array

2026-12-24

```matlab
levels = [4 5 6];
trials = repmat(levels,1,3); % [4 5 6 4 5 6 4 5 6]
```
repmat(A,m,n) tiles the entire array m times vertically and n times horizontally. For a row vector, m=1 preserves one row. repmat(1,4) creates a 4-by-4 array of ones, not consecutive indices.
Personal intuition: repeat the conditions first, then globally randomize their indices. Repeating a single already randomized sequence would preserve the same repeated order.
