To estimate selection at your SNP of interest, `clues` relies on MCMC samples of the gene tree at the SNP. (1) We perform this using the `SampleBranchLengths.sh` module of `Relate`. (2) Then we extract coalescence times from this tree, which are the input for `clues`. Here we will demonstrate both steps in a short tutorial.

## 1. Running `Relate` and `SampleBranchLengths.sh`

(We recommend the reader first consult the documentation for `Relate` already available at https://myersgroup.github.io/relate/. We use the same data formats (e.g. `.haps`, `.coal`) as `Relate`, and descriptions of these can be found on their site.)

First, you should run `Relate` on your phased data (e.g. `relate.haps`):


```
$ relate_v1.0.11_x86_64_static/bin/Relate --mode All --haps example/relate.haps --sample example/relate.sample --map example/genetic_map.txt -N 20000 -m 1e-8 -o example/relate

$ relate_v1.0.11_x86_64_static/scripts/SampleBranchLengths/SampleBranchLengths.sh -i example/relate -o example/relate_resample -m 1e-8 --coal example/example.coal --num_samples <M> --first_bp <posn> --last_bp <posn>
```



