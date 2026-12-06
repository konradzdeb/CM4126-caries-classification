# CM4126 · Enamel caries classification

The [assessment notebook](KZ-CM4126-assessment.ipynb) explores how well image classifiers can distinguish three enamel conditions in intraoral photographs from the Caries-Spectra dataset.

- Healthy enamel (no caries)
- Early-stage enamel caries
- Advanced enamel caries

I compare a convolutional neural network trained from scratch with two models pre-trained on EfficientNet-B0 and Swin-T. Swin-T achieved the highest validation macro-F1. On the held-out test set, it correctly classified 89 of 102 early-stage images, labelled 12 as advanced caries and one as healthy enamel.

## Reproducing the results

The analysis is delivered through a Jupyter Notebook utilising a common set of popular Python packages.

### Packages

The notebook uses a set of standard packages that are installable via [UV](https://docs.astral.sh/uv/) (recommended):

```shell
uv sync
```

For convenience, `requirements.txt` is also available and can be used to set up the environment

```shell
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## Dataset

Himel, G.M.S., Islam, M.M. and Hannan, U.H. (2023). *Caries-Spectra: A dataset of Enamel Caries*, version 2. Mendeley Data, CC BY 4.0. [Dataset record](https://doi.org/10.17632/9jnf2jvghy.2)
