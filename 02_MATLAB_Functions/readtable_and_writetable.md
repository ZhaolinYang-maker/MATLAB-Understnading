# readtable and writetable — complementary table I/O

2026-12-24

## Personal interpretation（转述）
readtable() 和 writetable() 是方向相反的孪生函数：writetable 将 MATLAB 中的 table 作为 CSV 文件储存到指定文件夹和路径；readtable 将这个表格文件重新导入 MATLAB，作为 table 进行后续操作。

## Refined understanding
writetable(T, filename) serializes a MATLAB table to a supported external file format. T = readtable(filename) parses a supported external file and returns a MATLAB table in memory. CSV is a text representation of tabular data, not a MATLAB table object. A CSV round trip need not preserve all types, metadata, or variable names exactly. Both functions support other tabular formats such as spreadsheets. The destination folder must exist; writing may overwrite an existing file.

```matlab
FilePath = fullfile(OutputFolder,'Summary.csv');
writetable(SDTEstimatesSummaryTable,FilePath);
SNRsSpecificMeasure = readtable(FilePath);
nHit = SNRsSpecificMeasure.nHit;
```

## Programming intuition
Separate in-memory data manipulation from persistent file storage (file I/O). Writing makes intermediate results available across sessions; reading reconstructs a usable table for subsequent analysis. The same path and file naming convention must be used on both sides. For exact MATLAB data persistence consider save/load with MAT files.

## Research application
In PSYC484, each actor × SNR summary is saved independently, then read back and aggregated into aligned vectors for fitting and plotting. Saving intermediate estimates permits analysis without rerunning the experiment, provided necessary configuration and files are retained. Example is illustrative, not executed in MATLAB.
