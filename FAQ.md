## Optimization termination
### My optimization run terminates early!
* Try increasing the `initial_design_numdata` parameter.
* You can try setting `eps` to 0 - but in general, duplicate suggestions are rare.

## Accessing model contents
### How do I access the raw data in the model?
* `bo.X` and `bo.Y` store the `np.ndarray`s containing the regression data used to fit the model.

## Plotting
### My plot shows weird Y values!
* Your `Y` data is being normalized by default. See e.g. [this issue](https://github.com/SheffieldML/GPyOpt/issues/295). Try `bo=BayesianOptimization(f=myfun, domain=domain, X=X_step, Y=Y_step, normalize_Y=False`.
![normalized-plot](https://user-images.githubusercontent.com/13124532/73681507-79242880-468c-11ea-9560-0c81ed2b7513.png)