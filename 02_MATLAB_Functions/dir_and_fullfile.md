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
