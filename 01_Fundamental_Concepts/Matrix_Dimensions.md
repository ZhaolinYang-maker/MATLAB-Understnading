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


## Vector versus matrix: shared indexing rules (2026-12-24)

### Personal question
Vector 和 matrix 的区别是否只是括号？为什么两者的 indexing 风格看起来不一样？

### Refined understanding
A vector is a special case of a two-dimensional MATLAB array: a row vector is 1-by-N, and a column vector is N-by-1. A general matrix may have multiple rows and columns. Both use the same indexing rules. A single subscript invokes linear indexing in column-major order; two subscripts select row and column independently. For a vector, one dimension is singleton, so linear indexing is usually intuitive. For a matrix, linear index 2 is not necessarily row 1, column 2.

```matlab
A = [10 20 30];
A(2)      % 20
A(1,2)    % 20
B = [10;20;30];
B(2)      % 20
B(2,1)    % 20
C = [10 20 30;40 50 60;70 80 90];
C(2)      % 40
C(1,2)    % 20
C(2,:)    % [40 50 60]
C(:,2)    % [20;50;80]
```

A MATLAB table is a different container, with named variables and potentially heterogeneous types; T(r,:) retains the table and all its variables for the selected rows. Unlike numeric matrices, tables do not support single-subscript parenthesis indexing T(i).

Generalizable intuition: distinguish data structure and dimensionality from the choice of indexing syntax. The number of subscripts determines how positions are interpreted. A colon explicitly selects an entire dimension. Examples illustrative, not executed in MATLAB.
