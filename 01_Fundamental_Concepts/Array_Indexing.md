# Array indexing

2026-12-24

## Personal interpretation（转述）
已经定义的 vector 后接括号时，数值 input 可以作为 indices，指导 MATLAB 依照指定位置与顺序提取元素，返回重新组织后的 vector。随机化的直觉是先处理索引，再操作实际数据。

## Refined understanding
A(I) retrieves elements at positions in I, in the supplied order. Numeric indices are positive integers starting at 1; logical indices select true positions. This is indexing, not a function call, when A is an existing array. A scalar passed to a function is not universally interpreted as an index range.

```matlab
A = [10 20 30 40 50];
I = [3 5 1 2 4];
B = A(I);       % [30 50 10 20 40]
A([2 4])       % [20 40]
A([1 1 3])     % [10 10 30]
A(A > 30)      % [40 50]
```

Reading A(I) does not change A. Indexing can select, repeat, or reorder. For a matrix, single-subscript indexing is column-major; A(rows,cols) uses two dimensions.

**Generalizable intuition:** A supplies actual data; I supplies extraction instructions. Apply one index permutation to all linked trial variables to preserve correspondence.


## Indexed assignment and preallocation (2026-12-24)

The other side of indexing: A(s) on the left of an assignment tells MATLAB where to **write**, whereas A(s) on the right tells MATLAB where to **read**.

```matlab
levels = [-3 -6 -9 -12];
values = zeros(1,numel(levels));
for s = 1:numel(levels)
    currentLevel = levels(s);  % read the condition at index s
    values(s) = abs(currentLevel); % illustrative computed value
end
% values = [3 6 9 12]
```

Preallocation reserves an output array before a loop. In the PSYC484 analysis, each SNR-specific summary CSV is read using readtable; table dot notation such as T.nHit extracts the corresponding named column. The summaries are expected to contain one row. The statement counts(s) = T.nHit writes its scalar value into the output position aligned with levels(s). The same pattern assembles correct counts, total counts, d-prime and criterion for each actor before curve fitting or plotting.

Transferable intuition: **preallocate → locate/read → extract → indexed assignment → aligned vectors.** Use the loop index to coordinate the source condition and destination position. Initial zeros are placeholders, not observed results; NaN can be a useful placeholder when distinguishing unfilled entries from genuine zero values. The example is illustrative, not executed in MATLAB.


## Parenthesis indexing versus table dot notation (2026-12-24)

### Personal interpretation（转述）
括号与点号的区别值得记住：括号指定 vector 中的位置；点号按照 table 的 column name 提取该变量的全部数据，再将提取值放到左侧 vector 对应的索引位置。

### Refined understanding
`T.nHit` extracts the contents of the named table variable (all rows, in the variable's native type). `A(s) = T.nHit` writes into index s of A; this is indexed assignment, not reordering. In the current analysis T has one row and nHit is a numeric scalar, so the assignment is valid. If T.nHit contains multiple values, assigning it to one numeric array element generally causes a size mismatch; select a row, aggregate, or use a matching set of destination indices as appropriate.

```matlab
T = table([6;7;5], 'VariableNames', {'nHit'});
T.nHit       % [6;7;5] numeric column
T.nHit(2)    % 7: named variable, then positional indexing
T(:, 'nHit') % one-variable table, not a numeric array
T{2,'nHit'}  % 7: extract contents by row and variable
A = zeros(1,4);
A(2) = T.nHit(2);
% A = [0 7 0 0]
```

Generalizable intuition: dot notation chooses the variable by name; parentheses choose positions (read on the RHS, write on the LHS). In tables, parentheses retain the table container and braces extract contents. The same loop index aligns each SNR with its stored statistic. Dot notation is also used by structs and objects, not exclusively tables. Illustrative examples, not executed in MATLAB.


## Expression evaluation, return values and assignment destinations (2026-12-24)

### Personal interpretation（转述）
重要的不只是某个 function 执行什么操作，还要理解它的 return value 最终储存在哪里。作为另一个操作的 argument 时，function 的输出可以直接成为下一层的 input；作为赋值目标的变量或索引位置则接收右侧产生的结果。

### Refined understanding
In an ordinary assignment, MATLAB evaluates the right-hand-side expression and assigns its result to the left-hand-side target. The target may be a variable or an indexed part of an array. Function calls and indexing expressions can both produce values, but array indexing is not itself a function call. An intermediate value need not be assigned to a named variable; it can directly feed another operation. A function may also have side effects or multiple outputs, so not every call requires an assignment.

```matlab
trials = [4 5 6 4 5 6];
order = randperm(numel(trials));
rnd_trials = trials(order);
% Equivalent in purpose (a new random draw):
rnd_trials = trials(randperm(numel(trials)));

A = zeros(1,4);
A(2) = sqrt(36); % output 6 assigned to position 2
```

Generalizable intuition: distinguish value-producing expressions (source), intermediate inputs, and assignment targets (destination). Parentheses alone do not tell whether the expression is a function call or array indexing. In experimental programming this helps trace the flow from index generation to stimulus reordering and from extracted statistics to preallocated result arrays. Examples illustrative, not executed in MATLAB.


## Colon indexing and dimension selection (2026-12-24)

A(row_indices,column_indices) specifies positions along two dimensions. A standalone colon (:) in an index position selects every element along that dimension. This differs from 1:n, which generates a numeric index vector.

```matlab
A = [10 20 30; 40 50 60; 70 80 90];
A(2,:)       % [40 50 60], row 2 and all columns
A(:,2)       % [20;50;80], all rows and column 2
A([3 1],:)   % reorder/select rows, retain all columns
A(:)         % all elements as a column vector in column-major order

currentTrials = BlockTotalTrialTableRandomized(t,:);
currentStimulusEmotion = currentTrials.Emotion;
```

For a table T, T(t,:) returns a one-row table retaining all variables; T(:,2) returns a table with the second variable. T.VariableName extracts the named variable's contents. In the PSYC484 trial loop, select the current trial by row, retain all its associated experimental variables, then use dot notation to extract emotion, stimulus path, etc.

Transferable intuition: parentheses specify positions independently across dimensions; a colon means no restriction on the corresponding dimension. The same syntax allows table-wide row permutation T(order,:) without breaking correspondence across variables. Examples illustrative, not executed in MATLAB.

### Omitting a colon is not selecting all (2026-12-24)

For a numeric matrix, `A(t)` is single-subscript linear indexing in column-major order; it is not shorthand for `A(t,:)`. For a table T, `T(t)` with only one parenthesis subscript is unsupported; specify both row and variable subscripts, e.g. `T(t,:)` for one row and all variables or `T(:,2)` for all rows and one variable. `T.VariableName` retrieves the named variable's contents across all rows. A colon explicitly selects the entire dimension, whereas omitting a dimension changes the indexing syntax. Example: for A = [10 20 30;40 50 60;70 80 90], A(2) is 40 and A(2,:) is [40 50 60]. Illustrative, not executed in MATLAB.


## Vectorized indexing and explicit dimensions (2026-12-24)

### Personal interpretation（转述）
随机化本质仍然是索引信息：randperm 返回一组随机 indices，外层 trials() 同时提取多个指定位置的元素，依照索引的顺序重新组织为整体 vector，再储存到目标变量。倾向于在多维数据操作中明确写出索引维度，便于检查。

### Refined understanding
Vectorized indexing retrieves multiple elements with a single indexing expression, without an explicit for loop. Generate the permutation once; generating a fresh permutation on every iteration would not necessarily preserve a balanced trial list.

```matlab
trials = [10 20 30 40 50 60];
n_trials = numel(trials);
order = randperm(n_trials);
rnd_trials = trials(order);
% Equivalent for this numeric row vector:
out = zeros(1,n_trials);
for i = 1:n_trials
    out(i) = trials(order(i));
end
% Explicit two-subscript form for a row vector:
out = trials(1,order);
% For a column vector B, use B(order,1).
% For a trial table T, use T(order,:).
```

Explicit dimensions are often helpful when row/column meaning matters, but single-subscript indexing is valid and idiomatic for vectors; writing two subscripts is not automatically safer unless the actual dimensions are known. The central idea is indexed retrieval followed by assignment, not a special randomization operation on data values. Examples illustrative, not executed in MATLAB.
