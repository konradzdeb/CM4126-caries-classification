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
git clone https://github.com/konradzdeb/CM4126-caries-classification.git
cd CM4126-caries-classification
uv sync
# Optional run notebook
# uv run --with jupyterlab jupyter lab KZ-CM4126-assessment.ipynb
```

To run the notebook with pip on macOS or Linux, use Python 3.14 and install the packages from `requirements.txt` alongside JupyterLab.

```shell
git clone https://github.com/konradzdeb/CM4126-caries-classification.git
cd CM4126-caries-classification
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt jupyterlab
# Optional run notebook
# jupyter lab KZ-CM4126-assessment.ipynb
```

### Running in a fresh Docker container

Start the container from your host terminal:

```shell
docker run -it -p 127.0.0.1:8888:8888 -w /work python:3.14-slim-bookworm bash
```

Inside the container, install Git, the system libraries used by OpenCV, and uv. Then clone the repository and start JupyterLab:

```shell
apt-get update && apt-get install -y --no-install-recommends git ca-certificates libgl1 libglib2.0-0 libgomp1
python -m pip install uv
git clone https://github.com/konradzdeb/CM4126-caries-classification.git
cd CM4126-caries-classification
uv sync --locked
uv run --with jupyterlab jupyter lab --ip=0.0.0.0 --port=8888 --no-browser --allow-root KZ-CM4126-assessment.ipynb
```

Open the `http://127.0.0.1:8888/...` link printed by JupyterLab in your host browser, including the token.

## Dataset

Himel, G.M.S., Islam, M.M. and Hannan, U.H. (2023). *Caries-Spectra: A dataset of Enamel Caries*, version 2. Mendeley Data, CC BY 4.0. [Dataset record](https://doi.org/10.17632/9jnf2jvghy.2)
