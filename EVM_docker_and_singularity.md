<img src="https://raw.githubusercontent.com/wiki/trinityrnaseq/trinityrnaseq/images/docker_logo.svg" width=500 />

If you have [Docker](https://www.docker.com/) installed, you can pull [our image from DockerHub](https://hub.docker.com/repository/docker/brianjohnhaas/evidencemodeler/general) like so:

    % docker pull brianjohnhaas/evidencemodeler

Run EVM like so (eg. as shown where with a very small test data set):

    % docker run --rm  -v "$(pwd)":/data brianjohnhaas/evidencemodeler:latest \
       bash -c 'cd /data && EVidenceModeler --sample_id smalltest.docker \
                   --genome genome.fasta \
                   --weights ./weights.txt \
                   --gene_predictions gene_predictions.gff3 \
                   --protein_alignments protein_alignments.gff3 \
                   --transcript_alignments transcript_alignments.gff3 \
                   --segmentSize 100000 \
                   --overlapSize 10000 '


# Running EVM Using Singularity

<img src="images/singularity_logo.png" width=200 >

Singularity is easier and safer to use than Docker, and is our preferred method for running Trinity. All modern releases of Trinity have a Singularity image (.simg) offered for download from our [Trinity Singularity Image Archive](https://data.broadinstitute.org/Trinity/TRINITY_SINGULARITY/).  If you have [Singularity](https://sylabs.io/docs/) installed and the .simg file downloaded, you can run Trinity like so:

```
    %  singularity exec -e Trinity.simg  Trinity \
          --seqType fq \
          --left `pwd`/reads_1.fq.gz  \
          --right `pwd`/reads_2.fq.gz \
          --max_memory 1G --CPU 4 \
          --output `pwd`/trinity_out_dir
```

All downstream analyses can be accessed similarly to the Docker instructions above, but using the Singularity execution syntax.

# Running other Trinity-supported analyses using the Docker or Singularity images.

The Trinity software is unpacked at /usr/local/bin in the images, and hence $TRINITY_HOME=/usr/local/bin

To run other Trinity-supported analyses, you can reference the corresponding utilities by replacing the call to Trinity in the above commands with the path to the script as found in the container according to /usr/local/bin as the base path.  For example:
   
   % singularity exec -e Trinity.simg /usr/local/bin/util/TrinityStats.pl

