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
