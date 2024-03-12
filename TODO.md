For now, this will just be a notebook for things that are planned for implementation, in no particular order.

- a new ICC-plot function has been drafted but needs implementation as a function. May include option for illustrating DIF by showing two sets of curves.
- an option for `RIscoreSE()` to generate output based only on item parameters (no data needed) 
- an option for `RIitemparams()` to center item locations to 0
- an option to manually input category labels for `RItileplot()` and `RIbarstack()` 
- an option to show numbers in response categories in `RIbarstack()`, and maybe also to input/show response category labels?
- an automated (optional) solution for DIF-variable vectors containing missing values
- maybe an option to remove respondents with high person fit from LR DIF analysis? Could/should be based on different types of person fit metrics.
- add a check for `RIscoreSE()` whether there are identical values at the top/bottom of the scale, which should result in a warning/error message to change the theta_range option.
- add a check for `RItargeting()` whether there are theta values outside the xlim range (or auto-adjust?)