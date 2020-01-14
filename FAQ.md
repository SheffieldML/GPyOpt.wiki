## Optimization termination
### My optimization run terminates early!
* Try increasing the `initial_design_numdata` parameter.
* You can try setting `eps` to 0 - but in general, duplicate suggestions are rare.

## Accessing model contents
### How do I access the raw data in the model?
* `bo.X` and `bo.Y` store the `np.ndarray`s containing the regression data used to fit the model.