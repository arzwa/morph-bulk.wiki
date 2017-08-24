This tutorial will show how to run a MORPH bulk run using the `morphbulk` command line interface (CLI).
We will use the data in the `example` directory of the github repository.

## Directory structure

As explained in the [[Data preparation]] section of this wiki, the input directory for `morphbulk` has a dedicated structure.
The example directory is structured as such:
```
example/
├── clusterings
│   └── click
│       ├── all.click.cl
│       ├── female_flower.click.cl
│       ├── male_flower.click.cl
│       ├── root.click.cl
│       └── vegetative.click.cl
├── datasets
│   ├── all.count_table.txt
│   ├── female_flower.count_table.txt
│   ├── male_flower.count_table.txt
│   ├── root.count_table.txt
│   └── vegetative.count_table.txt
├── gene_descriptions.tsv
└── zosma.go.tsv
```

The directory contains gene expression data for *Zostera marina* (eelgrass) and clusterings thereof. As gene sets for MORPH bulk analysis we will use a GO annotation including 55 GO terms (as a small toy example), which can be found in the file `zosma.go.tsv`.

## Generating a MORPH configuration file

When referring to 'adding a species to MORPH' we mean generating a MORPH configuration file. This can be performed using the `morphbulk add` command. To add the example directory to the MORPH configuration, run the following:

```
morphbulk add -a example/zosma.go.tsv -t go -c /tmp/ /home/arthur/morphdb/morphbulk/example/ zosma
```  

Which gives the following output: 

```
2017-08-24 19:57:57 arthur-Aspire-S7-392 root[1012] INFO Checking directory structure
2017-08-24 19:57:57 arthur-Aspire-S7-392 root[1012] INFO Writing configuration file for MORPH v1.0.6
2017-08-24 19:57:57 arthur-Aspire-S7-392 root[1012] INFO Processing functional annotation
2017-08-24 19:57:57 arthur-Aspire-S7-392 root[1012] INFO Writing jobs
```

Which says exactly what it does. Now you should have a file named `morph_config.yaml`, and a directory `gene_sets` in the example directory.

**Note:** make sure you give absolute paths to `morph add` and also make sure the cache directory exists.