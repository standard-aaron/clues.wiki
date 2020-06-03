**NOTE**: This step requires Relate v.1.1. Please check you are using that version.

To estimate selection at your SNP of interest, `clues` relies on MCMC samples of the gene tree at the SNP. (1) We perform this using the `SampleBranchLengths.sh` module of `Relate`. (2) Then we extract coalescence times from this tree, which are the input for `clues`. Here we will demonstrate both steps in a short tutorial.

## Running `Relate` and `SampleBranchLengths.sh`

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
        --format -b \   
        --num_samples 100 \
        --first_bp 500000 --last_bp 500000
```

Please consult the Relate documentation for detailed descriptions of all of these options!

Note that `--first_bp` and `--last_bp` must both refer to the site of interest, which must be polymorphic in the `.haps` file.

At the end of all of this, you should end up with an output file titled `relate_resample.timeb`. That is a binary file containing information on the SNP coalescence times and other metadata (e.g. position, ancestral/derived alleles, etc)
