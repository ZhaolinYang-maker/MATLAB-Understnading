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


## Comparison with save() and load() (2026-12-24)

### Personal interpretation（转述）
writetable 承担了 save 的一部分广义功能（将内存数据持久化到文件），但更专门服务于表格数据的储存。

### Refined understanding
Both are file I/O / data persistence operations, but they are not interchangeable. save primarily persists MATLAB variables to MAT files (and supports limited ASCII export); writetable serializes a table to interoperable formats such as CSV or Excel. Merely changing the filename extension of save does not convert a table into CSV. MAT files preserve the original table type, variable name and metadata more faithfully; a CSV round trip may infer different variable types or names.

```matlab
save('SDTResults.mat','SDTEstimatesSummaryTable');
load('SDTResults.mat'); % restores the saved variable
writetable(SDTEstimatesSummaryTable,'SDTResults.csv');
T = readtable('SDTResults.csv'); % reconstructs a table
```

### Generalizable intuition
Choose a persistence method based on the object and intended downstream use: save/load for MATLAB-native state; writetable/readtable for portable tabular results. Both can be useful in the same experiment, for example retaining a MAT backup and exporting CSV summaries for R or Excel. Examples are illustrative, not executed.

## Argument order: save versus writetable (2026-12-24)

Both can receive two arguments specifying what to persist and where, but their order differs. `save(filename, 'variableName')` takes the destination first and the variable name as text second; `writetable(T, filename)` takes the actual table object first and the destination second. `save(filename, 'A', 'B')` can persist several named variables; `save(filename)` saves all variables in the current workspace. Do not assume complementary I/O functions share argument order.

```matlab
save('Results.mat', 'Results');
writetable(Results, 'Results.csv'); % Results must be a table
```

## Default file location and working directory (2026-12-24)

`save('Results.mat')` saves all variables in the current workspace to a file in the current working directory (Current Folder). A filename alone is a relative path. `pwd` returns the current working directory; `cd(folder)` changes it. The current directory need not be the folder containing the executing script. `save('results/Results.mat')` refers to a subfolder relative to the current directory, which must already exist. An absolute path explicitly specifies the destination. The same relative-path principle applies to `writetable` when writing files. For script-relative output, use `fileparts(mfilename('fullpath'))` inside a saved script and `fullfile` to construct the destination, creating output directories if needed.

```matlab
pwd
save('Results.mat')
scriptFolder = fileparts(mfilename('fullpath'));
save(fullfile(scriptFolder,'Results.mat'))
```

Programming intuition: distinguish the data to be saved, its filename, and the directory used to resolve that filename.
