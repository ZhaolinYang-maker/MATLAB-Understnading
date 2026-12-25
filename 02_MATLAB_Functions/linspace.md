# linspace — linear spacing

2026-12-24

`linspace(a,b,n)` generates n evenly spaced values including the endpoints (for n >= 2). Default n is 100.
```matlab
levels = linspace(0,10,6); % [0 2 4 6 8 10]
x = linspace(-12,-3,500);
```
Spacing = (b-a)/(n-1). Unlike a:step:b, linspace specifies the number of points rather than the step.
Research application: define stimulus levels, or evaluate a fitted psychometric curve on a dense grid. A plotting grid does not add observations or improve the fit itself.
