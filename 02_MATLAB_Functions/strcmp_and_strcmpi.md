# strcmp and strcmpi — text comparison

2026-12-24

## Personal interpretation（转述）
strcmpi(A,B) 接收两个 inputs，进行比较并返回 0 或 1；概念上类似于 A == B。

## Refined understanding
strcmpi compares text for equality ignoring case; strcmp compares text case-sensitively. For two individual texts the return value is a logical scalar (true/false), not a numeric double. Array inputs can produce logical arrays. The equality operator == is case-sensitive and compares character arrays element by element, while comparing string scalars as whole strings.

```matlab
strcmpi('SAD','sad') % true
strcmp('SAD','sad')  % false
'SAD' == 'sad'     % [false false false]
"SAD" == "sad"     % false
```

## Research application
```matlab
pressedKey = get(ExperimentWindowScreen,'CurrentCharacter');
if strcmpi(pressedKey,SignalKey)
    currentResponse = string(emotions_labels{1});
end
accuracy = strcmpi(currentResponse,currentStimulusEmotion);
```
The first comparison controls a branch, and the second produces a correctness indicator. The return value can be consumed directly by if or assigned to a variable. Case-insensitive comparison is useful for accepting f/F and j/J equivalently.

## Generalizable intuition
Comparison expressions convert inputs into logical results. Separate how values are compared (whole text, case sensitivity, element-wise comparison) from where the result flows (assignment, conditional branching, or logical indexing). Examples illustrative, not executed in MATLAB.
