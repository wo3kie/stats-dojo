# Statistical Dojo

A set of short Jupyter notebooks that build the statistics needed for data analysis step by step.
The notebooks derive formulas, illustrate them with simulations and, where useful, check the results
with numerical experiments and visualizations.

The notebooks use only a few ideas at a time and explain new concepts with the ones introduced earlier,
so they are best read in the order below.

## Notebooks

### 1. Foundations

| Notebook | What it is about |
| --- | --- |
| [probability.ipynb](probability.ipynb) | Events, marginal and joint distributions, conditional probability, the product rule and Bayes' rule |
| [expected.ipynb](expected.ipynb) | Expected value, its properties and the relationship between $E[XY]$ and $E[X]E[Y]$ |
| [variance.ipynb](variance.ipynb) | Variance, its properties and the variance of a sum |
| [covariance.ipynb](covariance.ipynb) | Covariance, its properties and correlation |

### 2. Random sampling

| Notebook | What it is about |
| --- | --- |
| [random_sampling.ipynb](random_sampling.ipynb) | Population and sample statistics, the sampling distribution of the mean, $\text{Var}(\bar X)=\sigma^2/n$ and Bessel's correction |

### 3. Linear regression

| Notebook | What it is about |
| --- | --- |
| [linear_regression.ipynb](linear_regression.ipynb) | Least-squares lines with and without an intercept, $\hat{a}=\text{Cov}(x,y)/\text{Var}(x)$, residual orthogonality and centering |

### 4. Hypothesis testing

| Notebook | What it is about |
| --- | --- |
| [hypothesis_testing.ipynb](hypothesis_testing.ipynb) | Testing a population mean with known $\sigma$ and with an estimated standard deviation, using the normal and Student's $t$ distributions |

### Helper

| Notebook | What it is about |
| --- | --- |
| [utils.ipynb](utils.ipynb) | Shared display, comparison, histogram and random-population helpers |

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install numpy scipy matplotlib import_ipynb jupyter
```

`import_ipynb` lets one notebook import another (for example, `from utils import compare`), so run
the notebooks from the repository root.
