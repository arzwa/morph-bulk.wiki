In order to use MORPH, you need one or more expression data sets and clusterings thereof.
The input for `morphbulk add`, the utility for adding a new species to MORPH is a directory containing these data sets and clusterings. On this page the structure of the directory and required data formats are described. 

## Input directory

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
