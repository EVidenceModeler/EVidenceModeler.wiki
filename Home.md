# EVidenceModeler (EVM)

<img src="https://raw.githubusercontent.com/wiki/EVidenceModeler/EVidenceModeler/logo/evm.jpg" height=200 />

## Introduction to EVM

The EVidenceModeler (aka EVM) software combines ab intio gene predictions and protein and transcript alignments into weighted consensus gene structures.  EVM provides a flexible and intuitive framework for combining diverse evidence types into a single automated gene structure annotation system. 

Inputs to EVM include the genome sequence, gene predictions and alignment data in GFF3 format, and a list of numeric weight values to be applied to each type of evidence.  The weights can be configured manually.

## Obtaining and Installing EVM


EVM can easily be obtained from the [GitHub EVM Release site](https://github.com/EVidenceModeler/EVidenceModeler/releases).  

After downloading the software, untar-gunzip at its permanent location, ie. /usr/local/bin  This location will be referred to below as $EVM_HOME.

Run 'make' in the software base directory to compile the included ParaFly plugin for parallel command execution.

- To fully leverage high quality transcript alignments, you should download and install [PASA](http://pasa.sf.net) - more on use of PASA included below.

## Preparing Inputs to EVM


EVM requires genome sequences in Fasta format and all gene structures and alignment evidences described in [GFF3](http://www.sequenceontology.org/gff3.shtml) format. Note the gff3 format for spliced alignments and gene structures are very different - see examples in the [included test data](https://github.com/EVidenceModeler/EVidenceModeler/tree/master/testing) and as shown below.

- example of Gene structure gff3 formatting:

```
Contig1	genemark	gene	26023	29114	.	+	.	ID=1.tPRED000024;Name=genemark model 1.m000024
Contig1	genemark	mRNA	26023	29114	.	+	.	ID=1.m000024;Parent=1.tPRED000024
Contig1	genemark	exon	26023	26402	.	+	.	ID=1.e153;Parent=1.m000024
Contig1	genemark	CDS	26023	26402	.	+	0	ID=cds_of_1.m000024;Parent=1.m000024
Contig1	genemark	exon	26872	26978	.	+	.	ID=1.e154;Parent=1.m000024
Contig1	genemark	CDS	26872	26978	.	+	2	ID=cds_of_1.m000024;Parent=1.m000024
Contig1	genemark	exon	27082	27137	.	+	.	ID=1.e155;Parent=1.m000024
Contig1	genemark	CDS	27082	27137	.	+	1	ID=cds_of_1.m000024;Parent=1.m000024
Contig1	genemark	exon	27227	27475	.	+	.	ID=1.e156;Parent=1.m000024
Contig1	genemark	CDS	27227	27475	.	+	0	ID=cds_of_1.m000024;Parent=1.m000024
...
```

>Special requirements for EVM GFF3: The structure of the gene prediction format is gene->(mRNA->(exon->cds(?))(\+) )(\+) . What is meant by this is that more than one mRNA can link to a gene, and each mRNA has one or more exons, each exon having at most one CDS segment but perhaps no CDS segment if it's entirely untranslated (UTR).   The child/parent relationships between the features are indicated by the Parent= part in the 9th field.  The identifiers for gene's, mRNA's, and exon's need to be unique.  The CDS identifier does not need to be unique.  Also, if an exon is shared among two different transcripts, be sure to duplicate them and present them as distinct exon features with unique ids.  EVM doesn't consider evidence for alternative splicing.  Validate your gene predictions gff3 file using the included script: $EVM_BASE_DIR/EvmUtils/gff3_gene_prediction_file_validator.pl .  Recommended genefinders for eukaryotic genefinding include [GlimmerHMM](http://www.cbcb.umd.edu/software/GlimmerHMM), [SNAP](http://homepage.mac.com/iankorf/), [Augustus](http://augustus.gobics.de/), [GeneMarkHMM](http://exon.biology.gatech.edu/hmmchoice.html), and [FGeneSH](http://linux1.softberry.com/berry.phtml?topic=fgenesh&group=programs&subgroup=gfind).

- example of spliced alignment gff3 formatting:
```
Contig1	gap2-plant_gene_index.11282006.fasta	EST_match	3052	3229	71.35	+	.	ID=match.gap2.plant_gene_index.11282006.fasta.5;Target=ZMGI:TC311907 128 294
Contig1	gap2-plant_gene_index.11282006.fasta	EST_match	2882	2931	84.00	+	.	ID=match.gap2.plant_gene_index.11282006.fasta.5;Target=ZMGI:TC311907 295 344
Contig1	gap2-plant_gene_index.11282006.fasta	EST_match	2740	2794	83.64	+	.	ID=match.gap2.plant_gene_index.11282006.fasta.5;Target=ZMGI:TC311907 345 399
Contig1	gap2-plant_gene_index.11282006.fasta	EST_match	2528	2587	88.33	+	.	ID=match.gap2.plant_gene_index.11282006.fasta.5;Target=ZMGI:TC311907 400 459
Contig1	gap2-plant_gene_index.11282006.fasta	EST_match	2353	2412	90.00	+	.	ID=match.gap2.plant_gene_index.11282006.fasta.5;Target=ZMGI:TC311907 460 519
Contig1	gap2-plant_gene_index.11282006.fasta	EST_match	2164	2262	83.00	+	.	ID=match.gap2.plant_gene_index.11282006.fasta.5;Target=ZMGI:TC311907 520 619
Contig1	gap2-plant_gene_index.11282006.fasta	EST_match	1868	1935	95.59	+	.	ID=match.gap2.plant_gene_index.11282006.fasta.5;Target=ZMGI:TC311907 620 687
Contig1	gap2-plant_gene_index.11282006.fasta	EST_match	1698	1747	90.00	+	.	ID=match.gap2.plant_gene_index.11282006.fasta.5;Target=ZMGI:TC311907 688 737
Contig1	gap2-plant_gene_index.11282006.fasta	EST_match	1486	1603	78.81	+	.	ID=match.gap2.plant_gene_index.11282006.fasta.5;Target=ZMGI:TC311907 738 855
Contig1	gap2-plant_gene_index.11282006.fasta	EST_match	987	1130	69.86	+	.	ID=match.gap2.plant_gene_index.11282006.fasta.5;Target=ZMGI:TC311907 856 998
Contig1	gap2-plant_gene_index.11282006.fasta	EST_match	179	201	60.87	+	.	ID=match.gap2.plant_gene_index.11282006.fasta.5;Target=ZMGI:TC311907 999 1021
...
```


>Alignments (EST or protein) provided to EVM should be spliced alignments, and not simple blast results.  Spliced alignments will provide intron-aware alignments, with evidence for intron and exon structures.  Blast will not do this.  Recommended programs for generating spliced alignments of ESTs or proteins include AAT, Exonerate, and GeneWise.   In the above format, the link between individual alignment segments of a single alignment chain are implied by all rows sharing the same identifier (ID='').  No parent/child relationships are explicitly indicated here, as is done with the gene prediction formats.

[Format converters for popular gene predictors and alignment utilities](EVM_format_converters) are available in EVM.  If it's missing one, just [ask and provide an example](https://groups.google.com/forum/#!forum/evidencemodeler-users).


>Larger sample data corresponding to the Rice genome are available and can be downloaded as [EVM_sample_data](https://github.com/EVidenceModeler/EVM_sample_data) by running 'make large_sample_data' in the EVM software base directory.


## The Evidence Weights File

  
The weights file has three columns including the evidence class, type, and weight.  The class parameter can be one of the following: ABINITIO_PREDICTION, OTHER_PREDICTION, PROTEIN, or TRANSCRIPT.  These are the only input types accepted by EVM currently.  An example weight file looks like so (tab-delimited):

```
   ABINITIO_PREDICTION      augustus                        1
   ABINITIO_PREDICTION      twinscan                        1
   ABINITIO_PREDICTION      glimmerHMM                      1
   PROTEIN                  spliced_protein_alignments      1
   PROTEIN                  genewise_protein_alignments     2
   TRANSCRIPT               spliced_transcript_alignments   1
   TRANSCRIPT               PASA_transcript_assemblies      10
   OTHER_PREDICTION         PASA_transdecoder               5
```

### Evidence types

- ABINITIO_PREDICTION : gene predictions derived from ab initio gene predictors.  These provide evidence for predicted gene structures (introns and exons), coding regions, and intergenic non-coding regions (regions devoid of ab initio predictions). Uses GFF3-gene-structure input formatting.

- OTHER_PREDICTION : gene predictions derived from transcript or protein alignments. These provide gene structure components (exons and introns), contribute to coding region identification, but DO NOT contribute to intergenic non-coding region identification (unlike the ABINITIO_PREDICTION type). Uses GFF3-gene-structure input formatting.

- PROTEIN : contributes gene structures (exons and introns) and contributes to coding region identification.  Does not contribute to non-coding intergenic region scoring. Uses GFF3-alignment input formatting.

- TRANSCRIPT : contributes gene structures (exons and introns) but NOT coding or intergenic region scoring. Uses GFF3-alignment input formatting.

### Weights

The weights can be set intuitively (ie. weight(pasa) >> weight (protein) >= weight(prediction)).

You can choose weights such as:

  ab initio predictions, weight = 1

  protein alignments, weight = 1

If you have high quality genewise alignments, perhaps weight that between 2 and 5.

  alignments of ESTs from related species, weight = 1

  PASA alignment assemblies, weight = 10 



## Incorporating RNA-Seq data

If you have RNA-Seq data and have reconstructed transcripts using a method such as [Stringtie](https://ccb.jhu.edu/software/stringtie/) or [PASA](http://pasapipeline.github.io), you can use [TransDecoder](http://transdecoder.github.io) to identify likely coding regions and to prepare a GFF3 file corresponding to the corresponding protein-coding gene structures.  This GFF3 file (with the genome as the reference coordinate system) should be provided to EVM as the evidence type 'OTHER_PREDICTION'.

If using PASA, this can be done simply by running the [ORF extraction utility](https://github.com/PASApipeline/PASApipeline/wiki/PASA_abinitio_training_sets) subsequent to the standard PASA alignment assembly pipeline. The resulting 'pasa.assemblies.fasta.transdecoder.genome.gff3' GFF3 file can be used with EVM as the 'OTHER_PREDICTION' type.


## Running EVM

Now that you have generated all the required inputs to EVM, you are ready to execute the system.  Running EVM involves the following steps: partitioning the inputs into smaller data sets, creating a series of commands to execute (for grid or local execution), executing EVM on each of the partitioned data sets, and finally combining the outputs.  Each of these steps is described below.

### Partitioning the Inputs


The genome sequences and gff3 files are partitioned based on individual contigs, and large contigs are segmented into smaller overlapping chunks.  Partition the data like so:

```
   $EVM_HOME/EvmUtils/partition_EVM_inputs.pl --genome genome.fasta \
        --gene_predictions gene_predictions.gff3 --protein_alignments protein_alignments.gff3 \
        --transcript_alignments transcript_alignments.gff3 \
        --segmentSize 100000 --overlapSize 10000 --partition_listing partitions_list.out
```

    
To reduce memory requirements, the *--segmentSize* parameter should be set to less than 1 Mb.  The *--overlapSize* should be set to a length at least two standard deviations greater than the expected gene length, to minimize the likelihood of missing a complete gene structure within any single segment length.  

A separate directory is created for every contig which houses the corresponding contig-specific subset of the data, and additional subdirectories will exist where long contigs were further processed into overlapping chunks.

A summary of the partitions is provided in the *partitions_list.out* file (parameter to *--partition_listing*).  This file is used by subsequent scripts to identify all the partitioned inputs.


### Generating the EVM Command Set

To run EVM on each of the data partitions, first create a list of commands to be executed.  Why do we create this command list instead of just executing the commands?  By creating the list of commands to be executed, we provide the ability to subsequently run these commands either locally or on the computing grid.  The choice of execution is described further below.  First, create the list of commands as follows:

```    
     $EVM_HOME/EvmUtils/write_EVM_commands.pl --genome genome.fasta --weights `pwd`/weights.txt \
           --gene_predictions gene_predictions.gff3 --protein_alignments protein_alignments.gff3 \
           --transcript_alignments transcript_alignments.gff3 \
           --output_file_name evm.out  --partitions partitions_list.out >  commands.list

Use -h with this script to examine all the various options.  Additional options of interest includes:
      
    --stop_codons        :list of stop codons that provide valid stops (default: TAA,TGA,TAG)   

For organisms such as Tetrahymena, where only a single stop codon is used as 'stop', you would define that single stop codon with the above option.  The others are read thru.

	--RECURSE               :recurse into long introns to find genes that are nested within introns of other genes

    --forwardStrandOnly
    --reverseStrandOnly
```

The *evm.out* parameter value above indicates the name of the output file to be written during each of the EVM executions.

The commands are written to the *commands.list* file as stdout.  These commands can be executed locally or on a computing grid.  To run the commands in parallel on the grid (fastest, usually), run all the commands in the 'commands.list' file using whatever mechanism you have for running commands on your computing grid.

If you would must run the commands serially and locally, run the following:

```
     $EVM_HOME/EvmUtils/execute_EVM_commands.pl commands.list | tee run.log
```

The exit value (0 for success) for each command is reported by stdout and captured in the *run.log* file above.

Whichever method you choose, be sure that the jobs all execute successfully before proceeding.  

### Combining the Partitions

The data sets corresponding to single contigs partitioned into overlapping segments must be joined into single outputs, and redundant or discrepant predictions in the overlapping regions of segments must be resolved.  This operation is performed by the following utility run like so:

```
   $EVM_HOME/EvmUtils/recombine_EVM_partial_outputs.pl --partitions partitions_list.out --output_file_name evm.out
```

### Convert to GFF3 Format

The raw output provided by EVM describes the consensus gene structures in a tab-delimited format, listing each exon with the set of evidences that fully support each exon structure. An example gene structure in this raw format is shown below:
 
``` 
  # EVM prediction: 80081-81514 orient(+) score(5464) noncoding_equivalent(442) raw_noncoding(2193) offset(1751)
  80081   80104   initial+        1       3       glimmerA_ID=cds_of_1954.m01308;Parent=1954.m01308
  80463   80561   internal+       1       3       genemarkHMM_ID=cds_of_1954.m00088;Parent=1954.m00088,glimmerA_ID=cds_of_1954.m01308;Parent=1954.m01308
  80656   80853   internal+       1       3       gap2-GUDB.arab/arab:NP169299/match.gap2.GUDB.arab.14861313,genemarkHMM_ID=cds_of_1954.m00088;Parent=1954.m00088,genscan+_ID=cds_of_1954.m00156;Parent=1954.m00156,glimmerA_ID=cds_of_1954.m01308;Parent=1954.m01308,nap-nraa/PIR:C84824/match.nap.nraa.48729919
  81026   81170   internal+       1       1       gap2-Ceres.arab.cdna/32440./match.gap2.Ceres.arab.cdna.24436708,gap2-GUDB.arab/arab:NP169299/match.gap2.GUDB.arab.14861314,genemarkHMM_ID=cds_of_1954.m00088;Parent=1954.m00088,genscan+_ID=cds_of_1954.m00156;Parent=1954.m00156,nap-nraa/GP:20198307/match.nap.nraa.48729935,nap-nraa/PIR:C84824/match.nap.nraa.48729925
  81258   81514   terminal+       2       3       genemarkHMM_ID=cds_of_1954.m00088;Parent=1954.m00088,glimmerA_ID=cds_of_1954.m01308;Parent=1954.m01308
```
                                                                                                                               
This output is found as the *evm.out* (*--output_file_name* value above) in each contig directory.  The raw outputs can be converted to the standard GFF3 format like so:

```
   $EVM_HOME/EvmUtils/convert_EVM_outputs_to_GFF3.pl  --partitions partitions_list.out --output evm.out  --genome genome.fasta
```

After running the above script, an *evm.out.gff3* file will exist in each of the contig directories.


You can combine these gff3 files into a single output file like so:

```
     find . -regex ".*evm.out.gff3" -exec cat {} \; > EVM.all.gff3
```


## Referencing EVM

Haas et al. Automated eukaryotic gene structure annotation using EVidenceModeler and the Program to Assemble Spliced Alignments.  [Genome Biology 2008, 9:R7doi:10.1186/gb-2008-9-1-r7.](http://genomebiology.com/2008/9/1/R7)


## Google forum for EVM discussion and technical support

- Visit and use our Google group: [https://groups.google.com/forum/\#!forum/evidencemodeler-users](https://groups.google.com/forum/#!forum/evidencemodeler-users) for assistance and subscribe for announcements of new releases.




