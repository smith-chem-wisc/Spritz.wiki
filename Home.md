# Welcome to the Spritz wiki!

# Spritz
Software for RNA-Seq analysis on Windows, including creating sample-specific proteoform databases from genomic data

[![Build status](https://ci.appveyor.com/api/projects/status/p54yrm6iixqm8jsf?svg=true)](https://ci.appveyor.com/project/acesnik/spritz)
[![Release](https://img.shields.io/github/v/release/smith-chem-wisc/Spritz)](https://github.com/smith-chem-wisc/Spritz/releases/latest)
[![Github All Releases](https://img.shields.io/github/downloads/smith-chem-wisc/Spritz/total.svg)](https://github.com/smith-chem-wisc/Spritz/releases/)
[![Docker Pulls](https://img.shields.io/docker/pulls/smithlab/spritz)](https://hub.docker.com/r/smithlab/spritz/tags?page=1&ordering=last_updated)
[![Follow us on Twitter](https://img.shields.io/twitter/follow/smith_chem_wisc?label=Twitter&style=social)](https://twitter.com/smith_chem_wisc)

Spritz uses snakemake and Docker to install and run commandline tools for Next-Generation Sequencing (NGS) analysis.

Spritz can be downloaded [here](https://github.com/smith-chem-wisc/Spritz/releases).

![image](https://user-images.githubusercontent.com/16342951/93618988-a3b5be00-f99d-11ea-8be4-063395e24ce1.png)

## Wiki contents

GUI stuff
1. [How to allocate resources to Docker using WSL2 (recommended)](https://github.com/smith-chem-wisc/Spritz/wiki/Allocating-resources-to-Docker-using-WSL2-(recommended-method))
2. [How to allocate resources to Docker using Vmmem (alternate)](https://github.com/smith-chem-wisc/Spritz/wiki/Allocating-resources-to-Docker-using-Vmmem-(alternate-method))

Commandline stuff
1. [Running Spritz from the command line](https://github.com/smith-chem-wisc/Spritz/wiki/Running-Spritz-from-the-command-line) — the container route, which is what CI tests and what works on macOS and Linux as well as Windows
2. [Running Spritz on a cluster with Apptainer](https://github.com/smith-chem-wisc/Spritz/wiki/Running-Spritz-on-a-cluster-with-Apptainer)
3. [How to amend the config.yaml file for commandline usage](https://github.com/smith-chem-wisc/Spritz/wiki/Adapting-the-config.yaml-file-for-running-Spritz-on-the-commandline)
4. [Older notes, and setup for machines without network access](https://github.com/smith-chem-wisc/Spritz/wiki/Spritz-commandline-usage)