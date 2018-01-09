This tutorial will show how to run a MORPH bulk run using the `morph-bulk` command line interface (CLI).
We will use the data in the `example` directory of the github repository. Everything was tested on GNU/Linux Ubuntu (16.04) with Python3.5 and MORPH 1.0.6 (packaged within the `morph-bulk` distribution).

**Important note**: If you are using the Singularity container to run morph-bulk, replace
`morph-bulk` with `singularity exec morph-bulk.simg morph-bulk` in the examples below.

## Directory structure

As explained in the [[Data preparation]] section of this wiki, the input directory for `morph-bulk` has a dedicated structure.
The example directory is structured as such:
```
example/
├── clusterings
│   └── click
│       ├── all.click.cln
│       ├── female_flower.click.cln
│       ├── male_flower.click.cln
│       ├── root.click.cln
│       └── vegetative.click.cln
├── datasets
│   ├── all.count_table.txt
│   ├── female_flower.count_table.txt
│   ├── male_flower.count_table.txt
│   ├── root.count_table.txt
│   └── vegetative.count_table.txt
├── gene_descriptions.tsv
└── zosma.go.tsv
```

The directory contains gene expression data for *Zostera marina* (eelgrass) and clusterings thereof. As gene sets for MORPH bulk analysis we will use a GO annotation including 55 GO terms (as a small toy example), which can be found in the file `zosma.go.tsv`.

## Generating a MORPH configuration file

When referring to 'adding a species to MORPH' we mean generating a MORPH **configuration file**. This can be performed using the `morph-bulk add` command (note that for all subcommands, the `--help` flag can be used for usage instructions). To add the example directory to the MORPH configuration, run the following:

```
morph-bulk add -a zosma.go.tsv -gs go -c /tmp /home/arthur/morphdb/morph-bulk/_example/ zosma
```  

Which gives the following output: 

```
2017-08-25 18:31:34 arthur-Aspire-S7-392 root[6408] INFO Checking directory structure
2017-08-25 18:31:34 arthur-Aspire-S7-392 root[6408] INFO Writing configuration file for MORPH v1.0.6
2017-08-25 18:31:34 arthur-Aspire-S7-392 root[6408] INFO Processing functional annotation
2017-08-25 18:31:34 arthur-Aspire-S7-392 root[6408] INFO Writing jobs (gene sets). Gene sets will be in /your_path/gene_sets/go.
2017-08-25 18:31:34 arthur-Aspire-S7-392 root[6408] INFO Making new directory for gene sets (mkdir /your_path/gene_sets/go)
2017-08-25 18:31:34 arthur-Aspire-S7-392 root[6408] INFO Done
```

Which says exactly what it does. Now you should have a file named `morph_config.yaml`, and a directory `gene_sets` in the example directory.

**Note:** make sure you give absolute paths to `morph add` and also make sure the cache directory exists.

## Running a MORPH bulk run

To run a MORPH bulk run for the just created GO gene sets, use the `morph-bulk run` command:

```
morph-bulk run morph_config.yaml gene_sets/go bulk_output
```

This will spit a lot of messages to the screen. A directory `bulk_output` will be created where the result files can be obtained. A example of MORPH **output file** (`output/zosma__GO:0000148.txt`) for one of the gene sets (GO:0000148: 1,3-beta-D-glucan synthase complex) looks like this:

```
Best AUSR: 0.30
Average AUSR: 0.18
Gene expression data set: all.count_table.txt
Clustering: click
Genes of interest present in data set: zosma76g01110 zosma8g00950 zosma68g00420 zosma70g00390 zosma277g00230 zosma294g00260 zosma277g00210 zosma16g00810 zosma104g00370 zosma202g00330 zosma88g00580 zosma376g00050 zosma82g00490 
Genes of interest missing in data set: zosma430g00010 zosma617g00010 zosma134g00110 zosma504g00020 

Candidates:
Rank	Gene ID	Score	Annotation
1	zosma133g00710	1.99	Phosphatidylinositol 4-kinase
2	zosma172g00210	1.97	n/a
3	zosma313g00030	1.97	O-acyltransferase WSD1
4	zosma14g01140	1.95	Protein SEY1, putative
5	zosma114g01110	1.94	n/a
6	zosma240g00170	1.93	Vacuolar protein sorting-associated protein 32 homolog 1 
7	zosma24g00590	1.93	Brefeldin A-inhibited guanine nucleotide-exchange protein 5 
8	zosma29g01050	1.85	Universal stress protein
9	zosma43g00080	1.84	NAD-dependent aldehyde dehydrogenase
10	zosma19g00060	1.84	Histone-lysine N-methyltransferase
11	zosma317g00100	1.80	Protein kinase superfamily protein
12	zosma116g00150	1.80	S-adenosyl-L-methionine-dependent methyltransferases superfamilyprotein
13	zosma70g00550	1.75	Sister chromatid cohesion protein PDS5
14	zosma41g00340	1.75	Protein COBRA, putative
15	zosma1g00930	1.75	n/a
16	zosma8g01530	1.73	Calcium-dependent protein kinase 28 
17	zosma104g00280	1.73	Protein kinase
18	zosma68g00240	1.72	XH/XS domain-containing protein
19	zosma375g00220	1.72	Probable pyruvate, phosphate dikinase regulatory protein, chloroplastic
20	zosma122g00450	1.71	Vacuolar protein sorting-associated protein VTA1-like protein
21	zosma1g03380	1.71	n/a
22	zosma24g00980	1.70	Nuclear pore complex protein nup93, putative
23	zosma56g00470	1.70	Aldose 1-epimerase, putative
24	zosma235g00300	1.69	n/a
25	zosma27g00530	1.69	Protein DEK
26	zosma1g03390	1.68	Serine/threonine-protein kinase TEL1
27	zosma9g00980	1.68	WD-repeat protein, putative
28	zosma62g00350	1.68	n/a
29	zosma183g00290	1.68	n/a
30	zosma29g00930	1.67	Transcription factor HBP-1b(c1) (Fragment) 
```
The file gives some information about the MORPH performance for this gene set. The best AUSR (area under the self-rank curve) that was achieved across different data set - clustering combinations is 0.30, which is not spectacular, yet not worthless for a gene set of 13 genes (note, only genes that were present in the data set that resulted in the best AUSR should counted when evaluating performance, both informally (as now) and formally (using permutation test based *p*-values)). The output file further records the average AUSR across data set - clustering combinations, the genes that were missing and present in the data set, the data set and clustering that was used and lastly the candidates themselves, ranked based on their *z*-scores.

Once you have MORPH configuration file for your data (as acquired with `morph-bulk add`), you can easily run MORPH on your **custom gene sets**. To this end there are two options, either you have a directory with your gene sets of interest, with a **gene set file** (*e.g.* `/home/custom_gene_sets/my_awesome_gene_set`) looking as follows:

```
Zosma24g01500 Zosma44g00980 Zosma7g01050 Zosma216g00050 Zosma80g00160 Zosma42g01070 Zosma155g00310 Zosma197g00130 Zosma135g00080 Zosma121g00530 Zosma216g00210 Zosma376g00050 Zosma76g01110 Zosma16g00810 Zosma79g00550 Zosma66g00570 Zosma277g00210 Zosma134g00110 Zosma104g00370 Zosma70g00390 Zosma430g00010 Zosma8g01020 Zosma294g00260 Zosma504g00020 Zosma397g00090 Zosma8g00950 Zosma88g00580 Zosma185g00370 Zosma82g00490 Zosma277g00230 Zosma617g00010 Zosma88g00280 Zosma82g00520 Zosma68g00420 Zosma202g00330 Zosma225g00140 Zosma106g00190
```

Using the previously generated configuration file for MORPH we can quickly analyse this set using `morph-bulk run morph_config.yaml /home/custom_gene_sets/my_awesome_gene_set ./my_custom_gene_set_output`, which should give you this:

```
2017-08-25 18:21:12 arthur-Aspire-S7-392 root[1902] INFO Started chunk 1
2017-08-25 18:21:12 arthur-Aspire-S7-392 root[1902] INFO Started last chunk
zosma, my_awesome_gene_set, female_flower.count_table.txt, click: AUSR=0.18
zosma, my_awesome_gene_set, male_flower.count_table.txt, click: AUSR=0.07
zosma, my_awesome_gene_set, vegetative.count_table.txt, click: AUSR=0.07
zosma, my_awesome_gene_set, root.count_table.txt, click: AUSR=0.13
zosma, my_awesome_gene_set, all.count_table.txt, click: AUSR=0.10
```
 
Alternatively you can just use a functional **annotation-like file** analogous as we did before for the GO based gene sets for *Z. marina*. For example:

```
Zosma277g00210  my_awesome_gene_set
Zosma277g00230  my_awesome_gene_set
Zosma277g00230  my_awesome_gene_set
Zosma294g00260  my_awesome_gene_set
Zosma376g00050  my_awesome_gene_set
Zosma430g00010  my_awesome_gene_set
Zosma504g00020  my_awesome_gene_set
Zosma617g00010  my_awesome_gene_set
Zosma68g00420   my_awesome_gene_set
Zosma70g00390   my_awesome_gene_set
Zosma76g01110   my_awesome_gene_set
Zosma82g00490   my_awesome_gene_set
Zosma88g00580   my_awesome_gene_set
Zosma8g00950    my_awesome_gene_set
Zosma185g00370  my_awesome_gene_set
Zosma216g00050  my_awesome_gene_set
Zosma225g00140  my_awesome_gene_set
Zosma24g01500   my_awesome_gene_set
Zosma66g00570   my_awesome_gene_set
Zosma79g00550   my_awesome_gene_set
Zosma80g00160   my_awesome_gene_set
Zosma106g00190  my_other_gene_set
Zosma106g00190  my_other_gene_set
Zosma121g00530  my_other_gene_set
Zosma121g00530  my_other_gene_set
Zosma42g01070   my_other_gene_set
Zosma42g01070   my_other_gene_set
Zosma7g01050    my_other_gene_set
Zosma7g01050    my_other_gene_set
Zosma8g01020    my_other_gene_set
Zosma8g01020    my_other_gene_set
Zosma228g00100  my_other_gene_set
Zosma216g00210  my_other_gene_set
```

If your now run `morph-bulk add` with this annotation file, the gene set files (as above) will be automatically generated.

## Permutation based significance testing
It is meaningful for multiple reasons to combine the AUSR performance metric with the gene set size to achieve a single performance metric that is comparable across gene sets. Indeed since the chances to observe a high AUSR are much higher for small gene sets than for larger ones, some correction for gene set size is needed. Therefore, in the MORPH bulk approach, permutation based *p*-values are computed through so-called **random runs**, which basically involves running MORPH on random gene set of different sizes. A random run can be performed using the `morph-bulk random` command.

```
morph-bulk random -r1 5 -r2 10 -nt 100 ./morph_config.yaml ./datasets ./rr_out.csv
```

This will run random runs for gene sets from size 5 to 10, with 100 gene sets per gene set size. The output will be stored in the `rr_out.csv` file. Note that this is a way too limited random run for significance assessment purposes, however for this toy example we don't want to wait too long of course. Suggested parameter settings are at least `-r1 5 -r2 35 -nt 1000` for real-life applications.

## Post processing

To get some nice **summary files** the `morph-bulk post` command can be used. Running the following:
```
morph-bulk post --go -p ./rr_out.csv bulk_output ./
```
will result in this printed to the screen and
```
2017-08-24 22:06:53 arthur-Aspire-S7-392 root[24468] WARNING Directory ./ already exists, files may be overwritten!
2017-08-24 22:06:53 arthur-Aspire-S7-392 root[24468] INFO Found p-values
2017-08-24 22:06:57 arthur-Aspire-S7-392 root[24468] INFO Applying FDR correction at gene set level (Benjamini & Hochberg method, FDR-level = 0.05)
2017-08-24 22:06:57 arthur-Aspire-S7-392 root[24468] INFO Evaluating GO_0000148
2017-08-24 22:06:57 arthur-Aspire-S7-392 root[24468] INFO ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
2017-08-24 22:06:57 arthur-Aspire-S7-392 root[24468] INFO                          Total number of gene sets: 24                          
2017-08-24 22:06:57 arthur-Aspire-S7-392 root[24468] INFO           Number of significant scoring gene sets (FDR controlled): 1           
2017-08-24 22:06:57 arthur-Aspire-S7-392 root[24468] INFO                      Number of genes with new annotation: 3                     
2017-08-24 22:06:57 arthur-Aspire-S7-392 root[24468] INFO                             Number of annotations: 3                            
2017-08-24 22:06:57 arthur-Aspire-S7-392 root[24468] INFO ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
```
will generate a summary file `summary.csv` and some other files listing transporters, signaling genes, transcription factors and unknown genes that were predicted as significant candidates. Note that only one gene set (GO_0000148) is found significant in this small toy example (also the random run performed here on which the *p*-values are based is way too limited). The post processing program also creates a so-called **extended annotation**. The extended annotation file  generated here looks like this:

```
,rank,gene_set,p-value,gene,desc,genes_in_data,score,set_description,ausr
0,3,GO_0000148,0,ZOSMA313G00030,O-acyltransferase WSD1,13,1.97,"1,3-beta-D-glucan synthase complex",0.3
1,2,GO_0000148,0,ZOSMA172G00210,n/a,13,1.97,"1,3-beta-D-glucan synthase complex",0.3
2,1,GO_0000148,0,ZOSMA133G00710,Phosphatidylinositol 4-kinase,13,1.99,"1,3-beta-D-glucan synthase complex",0.3
```

By default all candidate genes predicted for a gene set which has an AUSR with corresponding adjusted *p*-value < 0.05 that have a *z*-score > 1.96 are 'annotated' with the corresponding gene set. These cut off values can evidently be modified (see `morph-bulk post --help` for info regarding parameter settings).

## Pipeline mode

For the above analysis workflow, a pipeline mode is also provided. For a correctly structured data directory and a tab delimited functional annotation file a MORPH bulk run with permutation testing and summary output can be performed using the command `morph-bulk pipeline`. For example using the example data:

```
morph-bulk pipeline /path_to/morph-bulk/example/ zosma ./example/zosma.go.tsv ./example/pipeline
```

Will perform the full analysis described in the above tutorial (your reaction: why didn't you show this earlier?).
However, performing the commands separately was more thoroughly tested and provides you with more control over the workflow and is therefore the recommended practice.

## Making an RDF graph

The `morph-bulk rdf` command enables the generation of an <a href="https://www.w3.org/2001/sw/wiki/RDF">RDF</a> graph. An RDF graph can be used as a graph database when loading in a <a href="https://en.wikipedia.org/wiki/Triplestore">Triplestore</a> and such RDF graphs form the basis of the <a href="http://bioinformatics.psb.ugent.be/webtools/morphdb/morphDB/index/">MorphDB</a> database. This will probably not be of interest for more users, however since the functionality is included it is shown here anyway. 

After executing the previous steps in this tutorial, an RDF graph can be easily generated using following command from within the `example` directory.

```
morph-bulk rdf -p rr.csv -t go --go -s zosma ./output/ graph.ttl
```
Which should print something like this on your terminal:

```
2017-08-26 11:00:41 arthur-Aspire-S7-392 root[5659] INFO /---\  Start processing  MORPH output  /---\
2017-08-26 11:00:41 arthur-Aspire-S7-392 root[5659] INFO \---/ processed   10 of   24 gene sets \---/
2017-08-26 11:00:41 arthur-Aspire-S7-392 root[5659] INFO  \-/  processed   20 of   24 gene sets  \-/ 
2017-08-26 11:00:41 arthur-Aspire-S7-392 root[5659] INFO   X       Adding gene descriptions       X  
2017-08-26 11:00:41 arthur-Aspire-S7-392 root[5659] INFO  /-\         Serializing  graph         /-\ 
```

Note that the default RDF serialization is the Turtle format (`.ttl`). The resulting turtle file `graph.ttl` can now be loaded in a triplestore, such as for example Apache Jena Fuseki (<http://jena.apache.org/>). If you have downloaded Apache Jena Fuseki, you can easily load the RDF graph in a database server, just run 

```
/path/to/apache-jena-fuseki_directory/fuseki-server --file graph.ttl /zosma
```

and now you should be able to navigate to <http://localhost:3030/index.html> in your browser (or check if another port would be used). Now navigate to the `dataset` > `info` and click `count triples in all graphs`, which should give you 2128 triples.
Now navigate to the `dataset` > `query` tab. Here you can perform SPARQL queries, hcih is not that interesting for this small data set, but can be very interesting for addressing questions in larger datasets. Try out the example query:

```
SELECT ?subject ?predicate ?object
WHERE {
  ?subject ?predicate ?object
}
LIMIT 25
```
Which selects the first 25 Triples in the graph. A more meaningful query would be 'give me all genes that are candidates for GO:0000148 that are also candidate for some other gene set and give the AUSR of that gene set'. The query below will suffice for that purpose:

```
PREFIX m:<http://morph.org/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?g ?s ?d ?a
WHERE {
  ?g m:is_candidate_of m:gene_set_sp\#zosma_GO_0000148 ;
     m:is_candidate_of ?s ;
  ?s rdfs:label ?d ;
     m:has_ausr ?a .
  FILTER (?s != m:gene_set_sp\#zosma_GO_0000148)
}
```

Now we find that the gene ZOSMA19G00060 is the sole gene that is among the top 30 candidates for both GO:0000148 (1,3-beta-D-glucan synthase complex) and another bait gene set, namely GO:0000922 (spindle pole) with AUSR = 0.31. Queries with SPARQL can be arbitrarily complex, however to get acquainted with SPARQL and RDF, please consult a tutorial on these matters.
