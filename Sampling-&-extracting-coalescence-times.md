To estimate selection at your SNP of interest, `clues` relies on MCMC samples of the gene tree at the SNP. (1) We perform this using the `SampleBranchLengths.sh` module of `Relate`. (2) Then we extract coalescence times from this tree, which are the input for `clues`. Here we will demonstrate both steps in a short tutorial.

## 1. Running `Relate` and `SampleBranchLengths.sh`

(We recommend the reader first consult the [documentation for `Relate`](https://myersgroup.github.io/relate/). We use the same data formats (e.g. `.haps`, `.coal`, `genetic_map.txt`) as `Relate`, and descriptions of these can be found on their site.)

First, you should run `Relate` on your phased data (e.g. `relate.haps`):


```
$ PATH_TO_RELATE/bin/Relate --mode All \
        --haps example/example.haps \
        --sample example/example.sample \
        --map example/genetic_map.txt \
        --coal example/example.coal -m 1e-8 \
        -o example/relate
```

Note that you should make sure your genetic map, .sample file, .coal file, and mutation rate are designed/tuned appropriately to your data! By no means should you just use the files/default numbers in this tutorial!

Next, run `SampleBranchLengths.sh` (a `Relate` 'add-on' module; [docs here](https://myersgroup.github.io/relate/modules.html#SampleBranchLengths))

```
$ PATH_TO_RELATE/scripts/SampleBranchLengths/SampleBranchLengths.sh \
        -i example/relate \
        -o example/relate_resample \
        -m 1e-8 --coal example/example.coal \
        --num_samples 100 \
        --first_bp 500000 --last_bp 500000
```

This creates an output file `relate_resample.newick`. 

Please consult the Relate documentation for detailed descriptions of all of these options!

Note that `--first_bp` and `--last_bp` must both refer to the site of interest, which must be polymorphic in the `.haps` file.

## 2. Extracting coalescence times using `extract_coals.py`

After step 1, run the following script found in `clues/`:

`python extract_coals.py --tree example/relate_resample.newick --haps example/example.haps --posn 500000 --derivedAllele T --out example/example`

where `--posn` and `--derivedAllele` are the position and derived allele of the SNP of interest (Note: you can actually set either allele as derived, but this will polarize the sign of the selection coefficient.)

This will create two output files, `example/example.der.npy` and `example/example.anc.npy`, which are used as input to `inference.py`.

Note that `extract_coals.py` can take some time to run -- you may want to use the `--thin` option if in the previous step (sampling branch lengths) you set `--num_samples` to be large. *I recommend using ≥20 MCMC samples*, at least as a first pass. 