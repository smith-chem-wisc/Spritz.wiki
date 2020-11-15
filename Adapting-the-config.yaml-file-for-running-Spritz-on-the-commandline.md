## Finding the config.yaml file

To run Spritz on the commandline, the [`Spritz/config.yaml`](https://github.com/smith-chem-wisc/Spritz/blob/master/Spritz/config.yaml) file needs to be adapted for your experiment. The filename and location should not be changed.

This is not to be confused with the file named `_config.yml`, which is used to format the GitHub webpage!

The following text discusses the fields in `Spritz/config.yaml` file with some notes on how to edit them.

## Analysis Directory

First, change the analysis directory to a useful location for your analysis. The default is just `AnalysisDirectory`, which is used for the Docker container, so that's probably not too useful for your purposes.

You can specify a folder path as such:
* `analysisDirectory: ["/mnt/c/AnalysisFolder"]`
> This implies that the folder `/mnt/c/AnalysisFolder` is the target location for finding inputs and outputs

## Paired-end FASTQs
To add custom fastq files that are paired-end, they must be 
1. Located in the analysisDirectory specified above
2. Have the same prefix preceeding *_1.fastq and *_2.fastq 

Some examples are presented below:
* `fq: [TestPairedEnd]`
> This implies that these files are present in the analysisDirectory, e.g. /mnt/c/AnalysisFolder above: 
> * TestPairedEnd_1.fastq
> * TestPairedEnd_2.fastq
* `fq: [TestPairedEnd1, TestPairedEnd2]`
> This one implies that these files are present in the analysisDirectory, e.g. /mnt/c/AnalysisFolder above:  
> * TestPairedEnd1_1.fastq
> * TestPairedEnd1_2.fastq
> * TestPairedEnd2_1.fastq
> * TestPairedEnd2_2.fastq
* `fq: []`
> No paired-end FASTQs specified

## Single-end FASTQs
To add custom fastqs that are single-end, they must be 
1. Located in the analysisDirectory 
2. Have the suffix *_1.fastq

Some examples are presented below:
* `fq_se: [TestSingleEnd]`
> This implies that these files are present in the analysisDirectory, e.g. /mnt/c/AnalysisFolder above
> * TestSingleEnd_1.fastq
* `fq_se: []`
> No single-end FASTQs specified


## Sequence Read Archives (SRAs)

To add SRAs that will be automatically downloaded and analyzed.

Please list them in the `sra` category if they are paired-end or in `sra-se` if they're single-end. 

Some examples are presented below.
* `sra: [SRR629563]`
> Specifies to download the paired-end SRA, SRR629563
> Multiple SRAs should be comma-separated
* `sra: []`
> No paired-end SRAs should be downloaded
* `sra_se: [SRR8070095]`
> Specifies to download this single-end SRA, SRR8070095
* `sra_se: []`
> No single-end SRA should be downloaded.

## Specifying the gene model references to use
* `species: "Homo_sapiens"`
> Based on Ensembl, accepted species are listed in this file https://github.com/smith-chem-wisc/Spritz/blob/master/Spritz/GUI/genomes.csv

* `genome: "GRCh38"`
> Ensembl genome reference 

* `release: "100"`
> Ensembl gene model version

* `organism: "human"`
> This is the common name from uniprot that is used to specify which UniProt proteome to download

* `analyses: [isoform,variant]`
> * Specifies which analyses to perform
> * `[variant]` specifies to generate a proteome with variations
> * `[isoform]` specifies to generate a proteome using the ProteomeGenerator isoform pipeline
> * `[variant,isoform]` specifies to generate a proteome with isoforms and variants
> * `[]` specifies to generate a proteome based just on the reference genome and gene model

* `spritzversion: "0.2.3"`
> This should not be changed. It is used to ensure that the GUI and snakemake workflow are based on the same version.