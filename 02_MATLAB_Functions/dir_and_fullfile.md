# dir and fullfile — file discovery

2026-12-24

```matlab
files = dir(fullfile(stimulusFolder,'*.wav'));
for i = 1:numel(files)
    filename = fullfile(files(i).folder,files(i).name);
    [audio,fs] = audioread(filename);
end
```
dir returns a structure array containing matching file/folder metadata (name, folder, date, bytes, isdir, datenum). It does not read file contents. fullfile builds paths using appropriate separators; *.wav is a wildcard pattern. audioread loads the waveform and sample rate.
Generalizable intuition: discover files → construct paths → read contents.

## Dimensions of dir output (2026-12-26)

Personal intuition: dir creates a vector whose number of elements corresponds to the number of matching directory entries. More precisely, for N matching entries the usual output is an N-by-1 structure array, not a 1-by-N numeric row vector. Each element represents one entry and contains named fields such as name, folder, bytes and isdir. The fields are not separate array columns. Use size(Files) to inspect dimensions and numel(Files) to count entries; Files(i).name selects an entry and then its name field. Directory matches may include folders, so the count is of matching entries rather than necessarily regular files.
