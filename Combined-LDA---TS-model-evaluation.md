We would like to be able to evaluate the fit of an _entire_ LDATS model to a dataset, instead of first optimizing the LDA model and then fitting a TS model to those topics.

We are trying to calculate the likelihood of the observations given a model.

To do this we want the _term - by - document_ probabilities predicted by an LDA_TS model. For this we need the _term-by-topic_ probabilities, which are the _Beta_ matrix, and the _topic-by-document_ probabilities, which are the _Theta_ matrix. 

We can access the _Beta_ matrix directly from an LDA object.

We can generate the _Theta_ matrix from the _Eta_ estimates in a TS model object. Because the TS model fits are Bayesian, the TS model fit is not a single set of parameters but many estimates of the parameters. We will compute likelihood/AIC using all, or a representative sample of, these estimates of _Etas_ to account for model uncertainty.

We can use the `sim_TS_data` function in the newest updates (8/2019) of `LDATS` to generate a _Theta_ matrix given _Eta_ and _rho_ estimates from the model fit, and covariates and times from the data. The `sim_TS_data` has the option `err` to add noise to simulated data, but we will _not_ use this because we are only interested in the uncertainty from the model fit. 