# Matrix dimensions

2026-12-24

Personal interpretation: a row vector repeated horizontally stays a vector because the row dimension is repeated once.

```matlab
levels = [4 5 6];
A = repmat(levels,1,2); % 1 x 6
B = repmat(levels,2,1); % 2 x 3
C = repmat(1,4);        % 4 x 4 ones
D = repmat(1,1,4);      % 1 x 4 ones
size(A)
numel(A)
length(A)
```
length returns the largest dimension; numel counts all array elements. They coincide for vectors. height(T) counts rows in a table. For a stimulus table, repmat(T,n_reps,1) repeats rows, and T(order,:) rearranges rows while retaining columns.
