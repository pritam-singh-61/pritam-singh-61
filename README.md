I am finishing an M.S. in Physics at Wichita State University (December 2026), where I work with Prof. Jason Ferguson on low-temperature opacities in MESA models of thermally pulsing AGB stars. I am applying to PhD programs in computational stellar astrophysics for Fall 2027.

M.S. thesis: *Stellar Modeling with Composition-Dependent Low-Temperature Opacities in Thermally Pulsing AGB Stars*. 121 MESA TP-AGB models (1.5 to 4.0 M☉, Z = 0.001 to 0.014), each run with three opacity treatments, including tables rebuilt during the run as dredge-up raises surface C/O. With rebuilt tables, carbon-rich models are about 45 K warmer at C/O 1 to 2.5 and about 100 K warmer above C/O 2.5 than with fixed-composition tables, and their fundamental periods are 6 to 16 percent shorter (medians over grid).

Repositories are listed with prerequisites first. agbtools comes first because next four build on it, and thesis comes after tools it uses. jupyter-launcher is separate.

| repository | what it is | needs |
|---|---|---|
| [agbtools](https://github.com/pritam-singh-61/agbtools) | reading MESA output and opacity tables, a radial pulsation solver, plotting helpers | none |
| [mesa-adaptive-opacity](https://github.com/pritam-singh-61/mesa-adaptive-opacity) | rebuilds MESA's low-temperature opacity tables during a run when surface C/O changes | agbtools |
| [mesa-opacity-diff](https://github.com/pritam-singh-61/mesa-opacity-diff) | compares sets of opacity tables composition by composition | agbtools |
| [agb-radial-modes](https://github.com/pritam-singh-61/agb-radial-modes) | periods, mode shapes and animations of radial pulsation modes | agbtools |
| [tpagb-lowT-opacity](https://github.com/pritam-singh-61/tpagb-lowT-opacity) | my thesis: MESA setup for 121 models and code for every figure and table | agbtools; adaptive runs also need mesa-adaptive-opacity |
| [jupyter-launcher](https://github.com/pritam-singh-61/jupyter-launcher) | desktop launcher that starts Jupyter in any Python environment and folder | none |

Talks: "An Asteroseismic Inversion Framework Using Physics-Informed Neural Networks to Estimate Mixing Length Parameters in Evolved Stellar Grids", contributed talk, Fast Machine Learning for Science Conference, UC San Diego, August 2026. "Impact of Molecular Opacities on Asteroseismology of AGB Stars", GRASP, Wichita State University.

Contact: fxpritamsingh@shockers.wichita.edu, [LinkedIn](https://www.linkedin.com/in/pritam-singh00)
