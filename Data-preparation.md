In order to use MORPH, you need one or more expression data sets and clusterings thereof.
The input for `morph-bulk add`, the utility for adding a new species to MORPH is a directory containing these data sets and clusterings. On this page the structure of the directory and required data formats are described. 

## Input directory

The structure of an input directory is shown below as output of a `tree` command.
```
.
├── clusterings
│   ├── click
│   │   ├── caros_all.click.clustering
│   │   ├── caros_hairy_roots.click.clustering
│   │   ├── caros_organs.click.clustering
│   │   ├── caros_smartcell.click.clustering
│   │   └── caros_suspension_culture.click.clustering
│   ├── IsDpOrtholog
│   │   ├── caros_all.IsDpOrtholog.clustering
│   │   ├── caros_hairy_roots.IsDpOrtholog.clustering
│   │   ├── caros_organs.IsDpOrtholog.clustering
│   │   ├── caros_smartcell.IsDpOrtholog.clustering
│   │   └── caros_suspension_culture.IsDpOrtholog.clustering
│   ├── IsEnzymeKEGG
│   │   ├── caros_all.IsEnzymeKEGG.clustering
│   │   ├── caros_hairy_roots.IsEnzymeKEGG.clustering
│   │   ├── caros_organs.IsEnzymeKEGG.clustering
│   │   ├── caros_smartcell.IsEnzymeKEGG.clustering
│   │   └── caros_suspension_culture.IsEnzymeKEGG.clustering
│   └── IsOrtholog_final
│       ├── caros_all.IsOrtholog_final.clustering
│       ├── caros_hairy_roots.IsOrtholog_final.clustering
│       ├── caros_organs.IsOrtholog_final.clustering
│       ├── caros_smartcell.IsOrtholog_final.clustering
│       └── caros_suspension_culture.IsOrtholog_final.clustering
├── datasets
│   ├── caros_all.expression_matrix
│   ├── caros_hairy_roots.expression_matrix
│   ├── caros_organs.expression_matrix
│   ├── caros_smartcell.expression_matrix
│   └── caros_suspension_culture.expression_matrix
└── gene_descriptions.tsv
```

These are the minimal requirements (namely a `datasets` subdirectory with expression matrices, a `clusterings` subdirectory with for each clustering type a subdirectory with clusterings, and a `gene_descriptions.tsv` file). 

**Importantly**: if the clusterings are dataset specific (as in the case of gene expression based clustering) the clustering file corresponding to a gene expression matrix should be named as follows: `dataset.clustering_type.suffix` (as in the example above). If the clustering is not specific to a data set, it should be named `clustering_type.suffix`. 

## Expression data

Expression data should be structured as plain matrices with header:
    
     gene	condition_1    condition_2	condition_3
     SL02G085950	12710.51	10259.24	122316.7
     SL10G075130	22209.16	46884	9.78
     SL04G071610	48800.03	2966.38	310.43

## Clusterings

The clusterings should be just a tab delimited file that looks as follows:

     SL02G085950	1
     SL10G075130	2
     SL04G071610	1

So structured as `<gene> TAB <cluster_ID>`. The cluster ID can be any literal.

## Gene descriptions

Gene descriptions should be provided as a tab delimited file `gene_descriptions.tsv`, e.g:

     Caros024876.1   50S ribosomal protein L27, partial
     Caros024876.2   No hits found
     Caros028421.1   unnamed product
     Caros005129.1   TPS1

Once you have all this data, arranged in a directory structured as above, you're good to go.