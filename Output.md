This document describes the output produced by the nf-core-uno pipeline. 

The directories listed below will be created in the results directory (provided on the command line by the user) after the pipeline has finished:
***

## MIDAS2
Taxonomic classification output by MIDAS2
> combined_midas2_report.yaml
>> Combined MIDAS2 taxonomic classification of all input reads formatted for MultiQC

> midas2_species_ID_mqc.tsv
>> Combined MIDAS2 taxonomic classification of all input reads

> midas2_output
>> Directory containing read specific midas2 output


***

## FastQC
FastQC metrics for filtered sequencing reads with host contamination, low-quality sequences, and adapter sequences removed
> trimmed_(1,2)_fastqc.zip

> trimmed_(1,2)_fastqc.html

***

## Trimmomatic
Trimmomatic output and filtered sequencing reads with host contamination, low-quality sequences, and adapter sequences removed

> .log

> paired_trim(1,2).fastq.gz

> unpaired_trim(1,2).fastqc.gz

>.summary

***
## QC_shortreads
Bowtie2 logs for reads aligning to host genome
>remove_host
>>host_removed.bowtie2.log


***
## Assembly
Outbreak co-assembly file, binning preparation read mapping files, and their respective log files. 
>MEGAHIT
>> contigs.fa.gz
>> .log

> QC 
> > >.bam
> > >.bam.bai
> > > bowtie2.log


***
## GenomeBinning
Output from MaxBin2, MetaBat2, and DASTool which includes bins (MAGs) and their respective log files. Read depth summary and heatmap from read mapping to bins. CheckM bin evaluation. 
>DASTool
> > .eval

> > contig2bin.tsv 

> > .log

> > .summary.tsv

> > .seqlength

> > bins

> > unbinned

>depths
> >bins
> > >bin_depth_summary.tsv

> > >heatmap.png

> >contig


>MaxBin2
> > bins

> > discarded


>MetaBat2
>> .fa.gz

> >discarded

> >unbinned

>QC
>>checkm_report.qc.yaml

>>checkm_summary.qc.tsv

>>CheckM
>>>_qa.txt

>>>_wf.tsv

***

## Taxonomy
Output from GTDB-tk for MaxBin2, MetaBAT2, and DASTool bins for archeal and bacterial taxonomy along with their respective log files and warnings. 
>GTDB-Tk
>> gtdbtk.ar53.markers_summary.tsv

>> gtdbtk.bac120.filtered.tsv

>> gtdbtk.bac120.markers_summary.tsv

>> gtdbtk.bac120.msa.fasta.gz

>> gtdbtk.bac120.summary.tsv

>> gtdbtk.bac120.user_msa.fasta.gz

>> gtdbtk.backbone.bac120.classify.tree.gz

>> gtdbtk.failed_genomes.tsv

>> gtdbtk.log

>> gtdbtk.warnings.log

***
## multiqc
Output data generated and compiled MultiQC report.  

>multiqc_data

>multiqc_plots

>mutliqc_report.html 

***

## pipeline_info
Nextflow outputs of pipeline run including run reports, parameters used, and software versions
>execution_report.html

>execution_timeline.html

>execution_trace.txt

>params.json

>pipeline_dag.html

>software_versions.yml