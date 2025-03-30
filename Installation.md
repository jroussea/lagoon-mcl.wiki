# Introduction

LAGOON-MCL uses [Nextflow](https://www.nextflow.io/docs/latest/install.html) as workflow manager, and [Singlularity](https://docs.sylabs.io/guides/4.2/user-guide/quick_start.html#quick-installation-steps) as container manager. If you're using it on a cluster, Nextflow handles job submission (SLURM, PBS, ...). To use LAGOON-MCL on Windows, you need [WSL](https://en.wikipedia.org/wiki/Windows_Subsystem_for_Linux).

# How to install the pipeline ?

## Local installation

Check that [Singularity](https://docs.sylabs.io/guides/4.2/user-guide/quick_start.html#quick-installation-steps) and [Nextflow](https://www.nextflow.io/docs/latest/install.html) are installed on your system.

```bash
git clone https://github.com/jroussea/lagoon-mcl.git
```

## Building containers


Containers of the tools used by LAGOON-MCL are available at [BioContainers](https://biocontainers.pro/).

* [SeqKit2](https://biocontainers.pro/tools/seqkit) (v2.9.0) \
* [Diamond](https://biocontainers.pro/tools/diamond) (v2.1.10) \
* [MCL](https://biocontainers.pro/tools/mcl) (v22.282) \ 
* [MMseqs2](https://biocontainers.pro/tools/mmseqs2) (v15.6f452)

LAGOON-MCL container containing R, Python, Quarto as well as packages and modules must be built from a container available on [Docker Hub](https://hub.docker.com/r/jroussea/lagoon-mcl). The Dockerfile is available [here](./assets/Dockerfile).

```bash
# SeqKit2 v2.9.0
wget -O containers/seqkit/2.9.0/seqkit.sif https://depot.galaxyproject.org/singularity/seqkit:2.9.0--h9ee0642_0

# Diamond v2.1.10
wget -O containers/diamond/2.1.10/diamond.sif https://depot.galaxyproject.org/singularity/diamond:2.1.10--h43eeafb_2

# MCL v22.282
wget -O containers/mcl/22.282/mcl.sif https://depot.galaxyproject.org/singularity/mcl:22.282--pl5321h031d066_2

# MMseqs2 v15.6f452
wget -O containers/mmseqs2/15.6f452/mmseqs.sif https://depot.galaxyproject.org/singularity/mmseqs2:15.6f452--pl5321h6a68c12_3

# LAGOON-MCL v1.1.0
singularity build --fakeroot containers/lagoon-mcl/1.1.0/lagoon-mcl.sif docker://jroussea/lagoon-mcl:latest
```

Containers can be found in: `containers/`

## Download databases [optional]

It is possible to download, build and index the databases before running the pipeline for the first time.

Database used by LAGOON-MCL :

* [Pfam](https://www.ebi.ac.uk/interpro/download/Pfam/)

```bash
singularity shell containers/mmseqs2/15.6f452/mmseqs.sif

# Pfam database
mmseqs databases Pfam-A.full database/pfamFull/pfamFull database/pfamFull/tmp
```

## Cluster configuration

If you are using LAGOON-MCL on a computing cluster, you will need to provide Nextflow with a configuration file specific to your system. Information on executors (SLURM, PBS, AWS, ...) can be found in the [executor section of the Nextflow documentation](https://www.nextflow.io/docs/latest/executor.html). For some institutes, this file is already referenced in [nf-core/configs](https://github.com/nf-core/configs/tree/master/docs). If this is the case, you can download the file and use it with `-c path/to/your/institute/config/file/institute_file.config` when executing the pipeline.

# Test the pipeline

```bash
nextflow run main.nf -profile test,singularity
```

This command line will use the FASTA files in `test/fasta` and the Pfam and ESM Metagenomic Atlas databases.

For more information on running the pipeline, please see the [tutorial](./tutorial.qmd).
