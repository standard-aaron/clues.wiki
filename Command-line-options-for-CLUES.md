### Output

By default, `clues` does not save any output files. To specify output, use `--out <OUTFILE>`. See [`clues` output and Plotting trajectories](https://github.com/35ajstern/clues/wiki/CLUES-output-&-Plotting-trajectories) for more details on the format/content of the output files.

### Population size changes

Usage: `python inference.py --times example/example -N <DIPLOID_POPSIZE>`, 
or `python inference.py --times example/example --coal example/example.coal`

While `clues` assumes a panmictic population, there is an option to modify constant population size (`-N`) or population size changes (`--coal`). See the example folder for an example .coal file. The .coal file is the same format as outputted by `Relate`: https://myersgroup.github.io/relate/modules.html#PopulationSizeScript_FileFormats. **Note**: while the `-N` option assumes diploid Ne, the `--coal` option assumes haploid Ne (as in `Relate`). 

### Derived allele frequency (DAF)

Usage: `--popFreq 0.3` 

Sets the present-day DAF.

### Timing of selection

#### Time bins

This option can allow you to specify (a) specific time(s) to test for selection:

Usage: `python inference.py --times example/example --timeBins example/timeBins.txt`

`timeBins.txt` is a file that denotes epochs (e.g. 0-50 gens before present) during which selection is allowed to differ from 0 during optimization. Note that you can set arbitrarily many time bins (e.g., 0,50,100,150...), but the estimator error will increase drastically, and optimization duration will also increase. E.g. `example/timeBins3.txt` will tell the program to test for selection jointly in 3 different epochs: 0-50, 50-100, and 100-150 gens bp. 

#### Cutoff time

This option specifies the time to 'cut off' the coalescence process. (Default 1000 gens before present). Note this must exceed the oldest edge of the time bins.

Usage: `python inference.py --times example/example --tCutoff 2000`

### Dominance

Currently, you can hard set the dominance coefficient of the allele using the `--dom` option. The default is 0.5 (additive). 

### Importance sampling options

Usage: `python inference.py --times example/example --burnin <LEN_BURNIN>` and `--thin <LEN_THIN>` 

Burnin and thinning are used to modulate which MCMC samples (from `Relate/SampleBranchLengths.sh`) to include in the importance sampling estimate.

### Ancient samples

Usage: `python inference.py --times example/example --ancientSamps example/exampleAncientSamps.txt`

`exampleAncientSamps.txt` is a file listed ancient genotype likelihoods (set likelihoods to 0/-inf if hard-called)

**Note**: you can use ancient samples AND/OR coal times! I.e. it is valid to run the HMM on only aDNA samples, if you want.
