# The pharaoh builds a pyramid: hierarchical Bayesian analysis with PyMC

[![View on nbviewer](https://img.shields.io/badge/view-nbviewer-orange)](https://nbviewer.org/github/sczesla/hierarchical-bayes-pyramid/blob/main/pharaohs_pyramid.ipynb)
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sczesla/hierarchical-bayes-pyramid/blob/main/pharaohs_pyramid.ipynb)

A worked example of **hierarchical Bayesian modeling** in [PyMC](https://www.pymc.io), told as a story.

A pharaoh's pyramid is supplied by one quarry, and transport crews haul the stones to stocks at
different distances. An inspection counts the deficient stones in a small sample at each stock. Some
stones leave the quarry flawed, others are damaged on the way, and every crew has its own damage rate.
The treasury can pay to retrain either the quarry workers or a third of the crews. The builders have to
answer the pharaoh's questions:

1. What fraction of the stones leave the quarry flawed?
2. What fraction are damaged during transport, and how much do the crews differ?
3. How should the training effort be organized?

Each stock provides only a handful of inspected stones, so the individual crew damage rates are poorly
determined on their own. The notebook shows how a hierarchical model, in which the crews are *similar
but not identical*, lets every stock inform the estimates for all crews (**partial pooling**), and how
this carries through to a decision under uncertainty.

## What the notebook covers

- **Generative model:** a noisy-OR model for quarry defects and distance-dependent transport damage,
  with a Gamma population distribution for the crew damage rates
- **Simulation** of the data from known true values, so that every estimate can be checked
- **The model in PyMC:** model graph, prior predictive check, and why the MAP estimate fails
  (the posterior density is unbounded)
- **Empirical Bayes (type-II maximum likelihood):** a closed-form marginal likelihood, its maximization,
  a profile likelihood for the crew-to-crew variation, and the overconfidence of a plug-in prior
- **Full Bayesian inference with NUTS:** the funnel geometry of hierarchical models, convergence
  diagnostics, posterior predictive checks, and parameter recovery
- **No, partial and complete pooling** compared on the crew damage rates
- **The decision:** posterior probabilities for the training options, and a reassignment of the crews
- **Appendices:** derivation of the closed-form marginal likelihood and its numerical precision

## Running the notebook

The notebook is [`pharaohs_pyramid.ipynb`](pharaohs_pyramid.ipynb). GitHub shows it with all outputs, but
the links within the notebook (to the references and appendices) work best on
[nbviewer](https://nbviewer.org/github/sczesla/hierarchical-bayes-pyramid/blob/main/pharaohs_pyramid.ipynb).

To run it locally, install the versions of the reference run:

```
pip install -r requirements.txt
```

The `graphviz` Python package also needs the Graphviz program (`dot`) for the model graph. To run the
notebook in [Colab](https://colab.research.google.com/github/sczesla/hierarchical-bayes-pyramid/blob/main/pharaohs_pyramid.ipynb) instead, first install the
packages in a cell, e.g. `!pip install pymc arviz mpmath`; the pinned versions may not be available for
Colab's Python version. The notebook
uses the API of **ArviZ 1.x**, which differs from ArviZ 0.x. The numbers quoted in the text come from a
reference run with Python 3.14, PyMC 6.5 and ArviZ 1.3; the notebook prints the exact versions. A full
run takes a few minutes.

## References

The notebook cites its sources in a reference section. The standard textbook on the topic is
Gelman, A., Carlin, J. B., Stern, H. S., Dunson, D. B., Vehtari, A., & Rubin, D. B. (2013).
*Bayesian Data Analysis* (3rd ed.). Chapman & Hall/CRC.

## License

- **Code:** [MIT License](LICENSE)
- **Text and figures:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

Please credit the author when reusing the explanations, the pyramid example or the figures.
