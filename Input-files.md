# Fasta files

During pipeline execution, only the first part of the sequence headers is retained. It is therefore important that the sequence identifier is unique. Sequences in the fasta file can be single or multi-line.

```text
>sequenceID_1
IQKQITERKKASKGQDKCEDLVAEEDLV
>sequenceID_2
QDKCEDLVAEKDAFAAKIEEQKKLADEL
KGGEAAGHRGYYLTGPGEDSVAQHDAMI
>sequenceID_3
CCLVENYQTDAGVRVPKALQPYMMGIEF
>sequenceID_4
EEQKKLADELLVTRDNKLHYIGNIVHPQ
DSVPVSNDEDKAPPQANPFQAEGKGQWR
>sequenceID_5
TTPEDSVAQHDAMIETAQEFYESLELPYQTVCIVSAELNDAASKKF
>sequenceID_6
TTPEDSVAQHDAMIETAQEFYESLELPYQTVCIVSAELNDAASKKF
```

# Annotation files

You must provide one file for each type of annotation/information. If you have Pfam and CATH/Gene3D annotations, you will need to provide two separate files. If you have taxonomic information about sequences, you should provide one file for each taxonomic level. (e.g. a file for class, a file for phylum, a file for family, a file for genus and a file for species)

Files must be in TSV (tabulation-separated values) format, with two columns. The first column contains the sequence identifier, the second column must contain the annotation (if a sequence has several annotations, they must be present on several lines). **Files must not have headers**.

Example for a CATH/Gene3D annotation file (gene3d.tsv):

```{python}
#| echo: false

from IPython.display import Markdown
from tabulate import tabulate

table = [
    ["sequenceID_1", "1.25.10.10"],
    ["sequenceID_2", "1.25.10.10"],
    ["sequenceID_3", "3.40.50.300"],
    ["sequenceID_3", "1.20.1560.10"],
    ["sequenceID_3", "3.40.50.300"],
    ["sequenceID_4", "3.40.50.460"],
    ["sequenceID_4", "1.10.10.480"],
    ["sequenceID_4", "3.40.50.450"],
    ["sequenceID_5", "1.20.990.10"],
    ["sequenceID_6", "2.40.30.10"]
]

print(tabulate(
    table, tablefmt="grid"
    )
)
```

Example for a taxonomic file (species.tsv):

```{python}
#| echo: false

from IPython.display import Markdown
from tabulate import tabulate

table = [
    ["sequenceID_1", "Gymnodinium_catenatum"],
    ["sequenceID_2", "Gymnodinium_catenatum"],
    ["sequenceID_3", "Gymnodinium_catenatum"],
    ["sequenceID_1", "Alexandrium_pacificum"],
    ["sequenceID_2", "Alexandrium_pacificum"],
    ["sequenceID_3", "Alexandrium_pacificum"]
]

print(tabulate(
    table, tablefmt="grid"
    )
)
```

::: {.callout-note}
It's important that file names are self-explanatory (e.g. pfam.tsv, gene3d.tsv, species.tsv).
:::

# BLASTp alignment

If you already have an even alignment file (e.g. obtained with BLASTp), you can supply it to the pipeline, thus avoiding the need to recalculate the alignment. The file must consist of 3 columns separated by a tab: \
- column 1 query \
- column 2 subject \
- column 3 evalue

This table will be given to MCL.

```{python}
#| echo: false

from IPython.display import Markdown
from tabulate import tabulate

table = [
    ["query1", "subject1", "1.98e-77"],
    ["query1", "subject2", "2.24e-168"],
    ["query2", "subject3", "6.86e-18"],
    ["query3", "subject1", "1.78e-40"],
    ["query4", "subject4", "6.05e-37"],
    ["query5", "subject5", "2.64e-07"]
]

print(tabulate(
    table, tablefmt="grid"
    )
)
```