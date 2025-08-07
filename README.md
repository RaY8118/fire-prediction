# Fire Prediction Project

This project aims to predict fires using various data sources.

## Installation

To set up the project, you can use `pip` or `uv` to install the required dependencies.

### Using pip

It is recommended to use a virtual environment.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Using uv

If you have `uv` installed, you can use it for faster dependency resolution.

```bash
uv venv
source .venv/bin/activate
uv pip install -r requirements.txt
```

## Running the Project

### Running `main.ipynb` (Jupyter Notebook)

To run the Jupyter Notebook, you need to have Jupyter installed. If you installed dependencies using `pip` or `uv`, Jupyter should be available in your virtual environment.

```bash
jupyter notebook main.ipynb
```

This will open the Jupyter Notebook in your web browser, where you can run the cells.
