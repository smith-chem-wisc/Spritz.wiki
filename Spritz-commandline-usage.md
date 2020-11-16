# Spritz commandline usage

## Internet access needed to set up Spritz

First, note that you will need to set up Spritz in a location that has access to the following servers:
```
http://www.uniprot.org
https://api.nuget.org
http://ftp.ensembl.org
https://ftp.ncbi.nih.gov/
https://github.com/
```
You can test whether your server can access these addresses by running `ping http://www.uniprot.org` and such.

## Set up Spritz in a place with access to these URLs

* Please perform the [external Spritz setup](https://github.com/smith-chem-wisc/Spritz/wiki/Spritz-commandline-usage#external-spritz-setup-use-if-analysis-machine-doesnt-have-access-to-urls-above) if there is no access to one or more of these URLs on the analysis server, such as on protected-access servers for patient data.
* Otherwise, proceed to [Running Spritz](https://github.com/smith-chem-wisc/Spritz/wiki/Spritz-commandline-usage#running-spritz), which has an integrated setup, if your analysis machine has access to these URLs.

## External Spritz Setup (use if analysis machine doesn't have access to URLs above)

Perform this separate setup step on a machine with access to the above URLs if the analysis server is protected and does not have access to those websites. Otherwise, skip this step and proceed to Running Spritz, which has this setup integrated.

1. Install or activate `conda`, such as by installing [miniconda3](https://docs.conda.io/en/latest/miniconda.html).
2. Install `git` with `conda install git`
3. Clone Spritz with `git clone https://github.com/smith-chem-wisc/Spritz.git; cd Spritz/Spritz`
4. Create a `conda` environment for setting up spritz by running `conda env create --name spritzsetup --file environments/setup.yaml; conda activate spritzsetup`.
5. Specify SRAs, organism, and gene model version in the `config.yaml` file [manually](https://github.com/smith-chem-wisc/Spritz/wiki/Adapting-the-config.yaml-file-for-running-Spritz-on-the-commandline). Briefly:
* Please place the data you intend to use in `sra`, `fq`, `fq_se`, `sra_se`. Leave empty the ones you don't intend to use; for example, `sra: [SRR629563]` specifies to download this SRA, and `sra: []` indicates you do not intend to use paired-end SRAs.
* Specify the organism, genome version, and gene model version.
* If you intend to use your own FASTQs, specify them in the next section after setting up Spritz and copying it to your analysis server.
5. Run `snakemake -j {threads} data/setup.txt` to set up Spritz with `{threads}` replaced with the number of threads on your machine. For example, use `snakemake -j 16 data/setup.txt` if 16 threads are available.
6. Run `cd ../..` to exit the Spritz folder.
7. Bundle and compress Spritz with `tar cvzf Spritz.tar.gz Spritz`
7. Copy `Spritz.tar.gz` to the server for your analysis
9. Uncompress Spritz on the analysis server with `tar xvzf Spritz.tar.gz`

## Running Spritz

1. Install or activate `conda`, such as by installing [miniconda3](https://docs.conda.io/en/latest/miniconda.html).
2. Install `git` with `conda install git`
3. Clone Spritz with `git clone https://github.com/smith-chem-wisc/Spritz.git; cd Spritz/Spritz`
4. Create a `conda` environment for spritz by running `conda env create --name spritz --file environment.yaml; conda activate spritz`.
5. [Adapt the `config.yaml` file manually.](https://github.com/smith-chem-wisc/Spritz/wiki/Adapting-the-config.yaml-file-for-running-Spritz-on-the-commandline) Briefly:
* Specify your analysis directory, which should have any input FASTQ files, and which will be used for saving output. If you downloaded SRAs externally in **Spritz setup**, make sure the SRA 
* Please place the data you intend to use in `sra`, `fq`, `fq_se`, `sra_se`. Leave empty the ones you don't intend to use; for example, `sra: []` indicates you do not intend to use paired-end SRAs.
* Please note that FASTQ filenames should be located in the specified analysis directory. Input FASTQs must have a filename with the format {prefix}_1.fastq, and the prefixes should be listed in the `fq` or `fq_se` fields, respectively. The filenames themselves should not be listed, just the prefixes.
* Specify the organism, genome version, and gene model version.
6. Run Spritz with `snakemake -j {threads} --resources mem_mb={memory_megabytes}`, where `{threads}` and `{memory_megabytes}` are replaced with your specifications. For example, this would be `snakemake -j 24 --resources mem_mb=100000` if using 24 threads and 100 GB of RAM.