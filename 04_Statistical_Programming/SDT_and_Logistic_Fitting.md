# SDT and logistic fitting in piloting

2026-12-24

Per participant × actor × SNR: count hits and false alarms, with each emotion treated as one of two objective states. The yes/no SDT formulation for two category responses uses d' = z(H)-z(FA), C = -0.5*(z(H)+z(FA)).
```matlab
H = (nHit+0.5)/(n_signal+1);
FA = (nFalseAlarm+0.5)/(n_noise+1);
[dp,C] = PAL_SDT_1AFC_PHFtoDP([H FA]);
```
Log-linear correction avoids infinite z values; raw accuracy remains uncorrected.

Pilot decision: four repetitions give 8 trials per emotion per actor × SNR (16 for d'). PSYC353's supplied script had 12 trials per SNR (6+6), and group-level trends were reported as useful. This is empirical motivation, not proof of adequate precision. Compare participants before making stimulus refinement decisions.

For descriptive accuracy curves, binomial logistic regression can estimate positive, negative, or flat slopes. Use counts and denominators, not rounded proportions. Standard MLE can fail under separation or all-correct/all-incorrect outcomes. Firth/Jeffreys penalization is an option in MATLAB versions supporting it; check installed documentation. A smooth fit does not guarantee goodness of fit.
```matlab
b = glmfit(SNRs_levels(:),[correct(:),total(:)], ...
    'binomial','link','logit','LikelihoodPenalty','jeffreys-prior');
x = linspace(min(SNRs_levels),max(SNRs_levels),500);
p = glmval(b,x(:),'logit');
```
Illustrative code, not tested in the user's MATLAB installation. Keep observed points, d', and criterion visible; diagnose across participants rather than rejecting an actor based on one noisy estimate.
