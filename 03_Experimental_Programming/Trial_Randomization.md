# Factorial design and trial randomization

2026-12-24

## Personal understanding
Repetitions determine how many times each condition appears; randomization determines the order. Generate a common index permutation and apply it to all linked vectors.

## PSYC353 example
The supplied script enumerates 3 SNR levels × 2 visual cues × 2 auditory categories × 3 repetitions = 36 trials. Each SNR has 6 Same and 6 Different trials.
```matlab
trials = (trial_cue == trial_audio);
order = randperm(numel(trials));
trial_cue = trial_cue(order);
trial_audio = trial_audio(order);
trial_snr = trial_snr(order);
trials = trials(order);
```
The equality operation generates ground truth, not participant response. Global randomization preserves each trial's variable correspondence and total condition counts; it does not guarantee balance within every block.

## PSYC484 example
Construct a stimulus table of unique conditions, repeat rows, then globally randomize:
```matlab
T = repmat(stimulusTable,repetitions,1);
T = T(randperm(height(T)),:);
```
4 actors × 2 sentences × 2 emotions × 4 SNRs × 4 repetitions = 256 trials; 64 per actor, 16 per actor × SNR (8 per emotion). Four mixed-actor blocks of 64 with breaks after the first three. Actor and block are distinct.
