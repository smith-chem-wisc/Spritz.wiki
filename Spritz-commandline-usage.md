# Older commandline notes, and setup for machines without network access

> **The container route is now the documented way to run Spritz.** See
> [Running Spritz from the command line](https://github.com/smith-chem-wisc/Spritz/wiki/Running-Spritz-from-the-command-line),
> or [Running Spritz on a cluster with Apptainer](https://github.com/smith-chem-wisc/Spritz/wiki/Running-Spritz-on-a-cluster-with-Apptainer)
> for HPC. Those are what CI exercises, and they work on macOS and Linux as well as Windows.
>
> The instructions that used to be at the top of this page ran snakemake directly on the host. Nothing
> tests that path, and it fails on native Windows because of how the workflow builds paths. They have
> been removed rather than left to mislead.
>
> One correction worth noting if you have older instructions saved: **do not pass
> `--conda-frontend mamba`.** Snakemake 9 uses mamba by default and the flag is gone.

The section below is kept because the pages above do not yet cover it: preparing Spritz on a machine
with network access and moving it to one without.

## External Spritz setup. Use on protected-access analysis machines without access to the URLs below.

Spritz requires access to these URLs to perform its setup:
```
http://www.uniprot.org
https://api.nuget.org
http://ftp.ensembl.org
https://ftp.ncbi.nih.gov/
https://github.com/
```
You can test whether your analysis machine can access these addresses by running `ping http://www.uniprot.org` and such.

1. Install or activate `conda`, such as by installing [miniconda3](https://docs.conda.io/en/latest/miniconda.html).
2. Install `git` with `conda install git`
3. Clone Spritz with `git clone https://github.com/smith-chem-wisc/Spritz.git; cd Spritz/Spritz/workflow/`
4. Create a `conda` environment for setting up spritz by running `conda env create --name spritzbase --file envs/spritzbase.yaml; conda activate spritzbase `.
5. Specify SRAs, organism, and gene model version in the `config/config.yaml` file [manually](https://github.com/smith-chem-wisc/Spritz/wiki/Adapting-the-config.yaml-file-for-running-Spritz-on-the-commandline). Briefly:
* Please place the data you intend to use in `sra`, `fq`, `fq_se`, `sra_se`. Leave empty the ones you don't intend to use; for example, `sra: [SRR629563]` specifies to download this SRA, and `sra: []` indicates you do not intend to use paired-end SRAs.
* Specify the organism, genome version, and gene model version.
* If you intend to use your own FASTQs, specify them in the next section after setting up Spritz and copying it to your analysis server.
5. Run `snakemake -j {threads} --use-conda ../resources/setup.txt` to set up Spritz with `{threads}` replaced with the number of threads on your machine. For example, use `snakemake -j 16 --use-conda ../resources/setup.txt` if 16 threads are available.
6. Run `cd ../../../` to exit the Spritz folder.
7. Bundle and compress Spritz with `tar cvzf Spritz.tar.gz Spritz`
8. Copy `Spritz.tar.gz` to the server for your analysis
9. Uncompress Spritz on the analysis server with `tar xvzf Spritz.tar.gz`

After this setup, you can follow the steps [above](https://github.com/smith-chem-wisc/Spritz/wiki/Spritz-commandline-usage/_edit#running-spritz), starting at step 5. Some notes:
* You may need to run `module load conda` instead of downloading and installing miniconda. 
* You may need to run `snakemake` using a SLURM command, such as `srun -A sens2020### -t 2-0 -c 16 snakemake -j 16 --resources mem_mb=112000`