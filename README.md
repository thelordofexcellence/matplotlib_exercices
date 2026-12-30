# Jupyter Matplotlib Training

A practice notebook for learning the basics of [Matplotlib](https://matplotlib.org/) in Jupyter, with NumPy and pandas for the data.

Open [main.ipynb](main.ipynb) to see the code and the charts directly on GitHub.

## What it covers

- **Line charts:** single and multiple lines, line styles, markers and legends
- **Bar charts:** simple and grouped bars
- **Scatter plots:** color, size, transparency and colorbars
- **Histograms:** single and overlapping distributions
- **Box plots:** comparing the spread and outliers of several groups
- **Stairs charts:** step values between edges
- **Heatmaps:** colored grid with a colorbar and a value in each cell

The data is either made up or randomly generated, so there is nothing to download.

## Installation

Tested with Python 3.13.

```bash
git clone https://github.com/thelordofexcellence/matplotlib_exercices.git
cd jupyter_matplotlib_training
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

On Windows, activate the environment with `venv\Scripts\activate` instead.

## Usage

**In VS Code:** install the Jupyter extension, open `main.ipynb`, select the `venv` kernel and choose **Run All**.

**In the browser:** install JupyterLab, which is not included in `requirements.txt`, then open the notebook:

```bash
pip install jupyterlab
jupyter lab main.ipynb
```
