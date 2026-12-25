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
