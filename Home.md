<h2 align="center">Presentation</h2>

LAGOON-MCL has been designed to process large sets of protein sequences and their annotations using sequence similarity networks and clustering, while requiring as few resources as possible (CPUs and RAM) for each process.

Sequence similarity networks (or graphs) can be used to visualize the relationships between proteins. We can then apply graph clustering algorithms to build protein clusters. Because of the relationship that exists between proteins (similarity), the resulting clusters can be putative protein families, i.e. clusters made up of sequences with a similar function. LAGOON-MCL builds clusters in two steps (1) pairwise alignment of all sequences with [Dimond BLASTp](https://github.com/bbuchfink/diamond/wiki), construction of the SSN, (2) clustering of the network with [Markov CLustering algorithm](https://micans.org/mcl/).

LAGOON-MCL then links the annotations (e.g. functional, taxonomic, etc.) of the sequences to the clusters. A homogeneity score is calculated (more information [here](./output.qmd#homogeneity-score)). This is an indication of the consistency of annotations within a cluster. For this, annotations can either be supplied by the user or determined by the pipeline using the [Pfam](https://www.ebi.ac.uk/interpro/download/Pfam/) database.

To start using LAGOON-MCL, please consult [1. Usage]().

<h2 align="center">Pipeline</h2>

![](https://github.com/jroussea/lagoon-mcl/blob/dev/assets/pipeline.svg)
