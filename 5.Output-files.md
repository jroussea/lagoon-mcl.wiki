# Sequence Similarity Network

# Clustering

# Homogeneity score

The homogeneity score is calculated for each annotation (e.g. functional, taxonomic, ...).

This homogeneity score is calculated according to the following equations:

$$
N_{annot} > 1 => hom_{score} = \frac{N_{annot}}{N_{protein}} 
$$
$$
N_{annot} = 1 => hom_{score} = 1
$$

Si *hom~score~ > 1*: \
This can happen when the number of different annotations exceeds the number of proteins in a cluster. In this case, the annotations that best explain the cluster are selected.

*hom~score~* : homogeneity score. *N~annot~* : number of different annotations in a cluster. *N~protein~* : number of proteins in a cluster.

# LAGOON-MCL reports

# Nextflow reports