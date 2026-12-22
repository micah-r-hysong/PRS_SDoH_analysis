1. Under the section, set up list, you will want to replace the disease and sdoh_var names with the ones you have for your analysis.
2. Similarly in both effect modification functions there are assignments called covariates and sex_terms you may need to replace variable names in.
3. The PRS columns I am using are paste0(disease name, “_adjusted_score”) - you may need to update these to match yours
4. The code creates quintile cut offs for each SDoH variable and then does three main things: calculates and graphs main effects in the whole populations, calculates and graphs multiplicative genetic effect modification between Q1 and Q5, calculates and graphs additive genetic effect modification between Q1 and Q5.
