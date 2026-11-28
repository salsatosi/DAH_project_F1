# DAH Project F1: Measurement of $\Upsilon$-Meson Masses and Differential Production Ratios in $pp$ Collisions with LHCb
This project consists of eight main tasks:
- Task 1: Read data file and plot six observables
- Task 2: Evaluate first peak using maximum likelihood fit
- Task 3: Evaluate peaks on entire range
- Task 4: Residual plot
- Task 5: Enhance the model with double-gaussian model and Crystal Ball function
- Task 6: Event Selection and Threshold Cut
- Task 7: Divide data into bins of $p_\perp$ and $y$
- Task 8: Estimate Systematic Uncertainties

**The Jupyter notebook data_analysis.ipynb is annotated. You can see analyses and interpretations of results and plots inside the notebook.**

Raw data files 'ups-15.bin' and 'mc.bin' can be downloaded in [Dropbox](https://www.dropbox.com/sh/gfnisnh4ntnum1d/AAAWtNL_AhcpR8PZ_QmqZpsja?n=112609310) (in 'datafiles' folder).

## How to run the cells in correct orders
Typically, you may run the code in the order of tasks. Always run the top cell with 'pip install iminuit' first. Then, run the cells in Task 1 to open the data file and initialise the dataframe. This project uses 'ups-15.bin' for main analysis and 'mc.bin' for model calibration. 

Specifically for Task 5.1 and 5.2, select the data file 'mc.bin' first and initialise the dataframe via Task 1 cells.

All output images are saved in the ./images folder.
