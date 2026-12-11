# digital-chiral-assays

Code accompanying the paper

> J. Tanadi, N. Byrnes and M. R. Foreman, "Statistical limits for the estimation of enantiomeric excess in digital chiral assays", https://arxiv.org/abs/2612.12432.

The notebook `reproduce_figures.ipynb` reproduces every plotted figure of the paper, Figures 2 to 5 of the main text and Figures S1 to S7 of the Supporting Information. Figure 1 is a schematic and not included.

## Contents

| File | Description |
| --- | --- |
| `reproduce_figures.ipynb` | Notebook that computes and plots every figure |
| `figures/` | Output of the notebook, one PNG file per figure |

The notebook is organised in three parts.

1. **Exact model.** The Skellam distribution of the imbalance in a well, the outcome probabilities of the chiral and joint readouts, the Fisher information and the information efficiency.
2. **Normal approximation.** The heavy-loading forms, the matched loading and the per-well optimum.
3. **Figures.** One section per figure, each preceded by a short description of what is plotted.

## Requirements

Python 3 with `numpy`, `scipy`, `matplotlib` and `tqdm`, together with Jupyter to run the notebook.

```
pip install numpy scipy matplotlib tqdm jupyter
```

The notebook was tested with Python 3.14.7, numpy 2.5.3, scipy 1.18.1, matplotlib 3.11.1 and tqdm 4.70.1.

## Usage

Open the notebook and run all cells,

```
jupyter notebook reproduce_figures.ipynb
```

or execute it from the command line,

```
jupyter nbconvert --to notebook --execute --inplace reproduce_figures.ipynb
```

Each figure is drawn in the notebook and saved to `figures/`.

Most cells run in seconds. The Monte Carlo simulations for Figure 5 use a large number of simulated assays per point and account for most of the run time, approximately 15 minutes on a laptop for a million realisations. Reducing `n_realisations` gives a quicker check. The simulations use a fixed random seed.

## Licence

This code is licensed under the GNU General Public License v3.0. See [LICENSE](LICENSE).
