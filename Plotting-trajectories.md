## `clues` output

`inference.py` will save three files: (1) `out.epochs.npy`, (2) `out.freqs.npy`, (3) `out.post.npy`. These files are discrete sets of (1) timepoints and (2) allele frequencies, as well as (3) the posterior distribution on allele frequency as a function of time. The posterior is saved in log space. All of these files can be loaded in python using `np.load()`. To get the max-marginal estimate of the allele frequency trajectory, simply load the posterior and take the maximum at each slice along the time axis (columns). To get the posterior mean, simply take the mean of `freqs` with respect to these slices. 

## Plotting trajectories

Please use/modify the script `plot_traj.py` to plot the posterior allele frequency trajectory.

This takes two required arguments:

`python plot_traj.py <out_from_clues> <fig_name>`

e.g.

`python plot_traj.py example/out example/example_fig`

And you can use the `--ext` option to specify the file extension of the figure (e.g. pdf, eps, png)

Here is an example plot (example_fig.png):

![Example figure](https://github.com/35ajstern/clues/blob/master/example/example_fig.png)