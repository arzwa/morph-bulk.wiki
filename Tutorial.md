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

When referring to 'adding a species to MORPH' we mean generating a MORPH configuration file. This can be performed using the `morphbulk add` command (note that for all subcommands, the `--help` flag can be used for usage instructions). To add the example directory to the MORPH configuration, run the following:

```
morphbulk add -a example/zosma.go.tsv -c /tmp/ /home/arthur/morphdb/morphbulk/example/ zosma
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

## Running a MORPH bulk run

To run a MORPH bulk run for the just created GO gene sets, use the `morphbulk bulk` command:

```
morphbulk bulk morph_config.yaml gene_sets/go bulk_output
```

This will spit a lot of messages to the screen. A directory `bulk_output` will be created where the result files can be obtained. A MORPH output file for GO:0000922 looks like this:

```
Best AUSR: 0.31
Average AUSR: 0.08
Gene expression data set: all.count_table.txt
Clustering: click
Genes of interest present in data set: zosma22g01460 zosma91g00640 zosma107g00830 zosma165g00350 zosma28g01070 zosma183g00010 
Genes of interest missing in data set: zosma128g00080 zosma250g00010 zosma99g00130 zosma88g00120 

Candidates:
Rank	Gene ID	Score	Annotation
1	zosma203g00160	2.19	Ceramide kinase
2	zosma66g00020	2.16	n/a
3	zosma56g01560	2.16	Putative potassium transporter 12 
4	zosma450g00020	2.03	n/a
5	zosma101g00280	2.03	Zinc finger family protein
6	zosma500g00020	2.02	n/a
7	zosma207g00090	1.99	Arginine/serine-rich-splicing factor RSP40 
8	zosma177g00400	1.98	WD-repeat protein, putative
9	zosma58g00290	1.95	n/a
10	zosma42g00030	1.93	ABC transporter B family member 20 
11	zosma231g00160	1.92	n/a
12	zosma241g00400	1.90	n/a
13	zosma200g00260	1.84	CoA ligase
14	zosma89g00400	1.82	Protein phosphatase methylesterase 1
15	zosma45g00570	1.82	Pentatricopeptide repeat-containing protein
16	zosma256g00110	1.82	Phosphatidylinositol 3-kinase-like protein
17	zosma31g01040	1.81	Glycosyltransferase
18	zosma97g00210	1.80	n/a
19	zosma288g00260	1.80	n/a
20	zosma34g00780	1.79	Metal-dependent hydrolase, beta-lactamase superfamily
21	zosma97g00100	1.75	unknown protein
22	zosma117g00570	1.75	Protein kinase, putative
23	zosma19g00060	1.74	Histone-lysine N-methyltransferase
24	zosma49g00930	1.74	GPI-anchored wall transfer protein
25	zosma97g00260	1.72	n/a
26	zosma25g00220	1.71	n/a
27	zosma29g01040	1.71	Translationally-controlled tumor protein homolog 
28	zosma16g00520	1.71	Mitochondrial carrier protein, putative
29	zosma170g00150	1.68	Chalcone isomerase
30	zosma54g00690	1.67	Nodulin-like / Major Facilitator Superfamily protein
```