# SNR implementation — audio processing

2026-12-24

PSYC353 applied white noise online within the trial loop:
```matlab
wn = randn(length(x),1);
wn = wn/max(abs(wn));
SNR = trial_snr(i);
xn = mix_together(x,wn,SNR);
```
The earlier shared mix_together implementation fixes the noise waveform and scales signal RMS to RMS(noise)*10^(SNR/20), then adds the two. A shared scaling of the mixture to prevent clipping preserves component SNR, but can change playback level. The external function is where SNR math happens, not in the trial list itself.
PSYC484 uses offline preprocessed babble-mixed audio. Verify actual component RMS, clipping, and playback consistency. Code examples assume nonzero RMS and suitable mono waveforms.
