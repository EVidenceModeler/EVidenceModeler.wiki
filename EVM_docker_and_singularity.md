<img src="https://raw.githubusercontent.com/wiki/trinityrnaseq/trinityrnaseq/images/docker_logo.svg" width=500 />

If you have [Docker](https://www.docker.com/) installed, you can pull [our image from DockerHub](https://hub.docker.com/repository/docker/brianjohnhaas/evidencemodeler/general) like so:

    % docker pull brianjohnhaas/evidencemodeler

Run EVM like so (eg. as shown where with a very small test data set):

    % docker run --rm  -v "$(pwd)":/data brianjohnhaas/evidencemodeler:latest \
       bash -c 'cd /data && EVidenceModeler \
                   --sample_id smalltest.docker \
                   --genome genome.fasta \
                   --weights ./weights.txt \
                   --gene_predictions gene_predictions.gff3 \
                   --protein_alignments protein_alignments.gff3 \
                   --transcript_alignments transcript_alignments.gff3 \
                   --segmentSize 100000 \
                   --overlapSize 10000 '


# Running EVM Using Singularity

<img src="https://raw.githubusercontent.com/wiki/trinityrnaseq/trinityrnaseq/images/singularity_logo.png" width=200 >

Singularity is easier and safer to use than Docker, and is our preferred method for running EVM.  If you have [Singularity](https://sylabs.io/docs/) installed and the [.simg Singularity image](https://data.broadinstitute.org/Trinity/CTAT_SINGULARITY/MISC/EVidenceModeler/) file downloaded, you can run EVM like so:

```
    %  singularity exec ../Docker/EVidenceModeler.latest.simg EVidenceModeler \
                   --sample_id smalltest.singularity \
                   --genome genome.fasta \
                   --weights ./weights.txt \
                   --gene_predictions gene_predictions.gff3 \
                   --protein_alignments protein_alignments.gff3 \
                   --transcript_alignments transcript_alignments.gff3 \
                   --segmentSize 100000 \
                   --overlapSize 10000
```

>Small sample data for the above examples can be found [here](https://github.com/EVidenceModeler/EVidenceModeler/tree/master/testing).
