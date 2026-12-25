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


## Between-block breaks and final completion screen (2026-12-24)

The learner independently added an else branch to the block loop to show a final completion message. The condition b < numBlocks distinguishes intermediate blocks from the last block, so changing the number of blocks does not require rewriting the branch.

```matlab
% Inside for b = 1:numBlocks, after saving the current block:
if b < numBlocks
    % Present break instructions and wait for participant input.
else
    text(ExperimentScreenAxes,0.5,0.5, ...
        'Thank you! You have completed the experiment.', ...
        'FontSize',50);
    drawnow;
    pause(3);
end
% After the outer block loop ends:
close(ExperimentWindowScreen);
```

drawnow updates pending graphics before the deliberate display interval. close(fig) targets the specific figure, unlike close all, which can close unrelated figures. If the script already closes the experiment figure after the loop, avoid closing it again inside the final branch. This separates the control-flow decision (break versus finish), rendering, timing, and figure lifecycle. The snippet is illustrative and has not been executed in MATLAB; ensure the last trial's display is cleared before showing completion.

### Multiline completion text

In a MATLAB text call, `['THANK YOU! ' ... 'You have completed the experiment.']` horizontally concatenates character vectors into one line. The continuation marker `...` continues source code, not the displayed text. Use a cell array of character vectors such as `{'THANK YOU!', 'You have completed the experiment.'}` to display multiple lines. Set `HorizontalAlignment` to `center` and `VerticalAlignment` to `middle` for a centered message. Use `drawnow` before `pause(3)` and close the specific figure after the block loop. Illustrative, not run in MATLAB.
