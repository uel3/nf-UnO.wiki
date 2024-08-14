![General nf-uno workflow and output](https://github.com/uel3/nf-core-uno/blob/master/images/nf-uno_diagram.pdf)This document describes the output produced by the nf-core-uno pipeline. 

The directories listed below will be created in the results directory (provided on the command line by the user) after the pipeline has finished:
***

## MIDAS2
midas2_output
> Read set (name)

> > species

> > > midas_run_species log (.log)

> > > profile of species in read set from uhgg database (.tsv)

> > snps

> > > species pileup (.lz4)

> > > midas_run_snps log (.log)

> > > summary of species in reads from species profile (.tsv)
***

## FastQC
output for each read (.html, .zip)

***

## Trimmomatic
Trimmomatic log for each read set (.log)
Paired reads for each read set (.fasta.gz)
Unpaired read for each read set (fasta.gz)

***
## QC_shortreads
remove_host
>bowtie2 logs for reads aligning to host genome (.log)

***
## Assembly
MEGAHIT
> Co-Assembly(.fa.gz)
> MEGAHIT Co-Assembly (.log)
> QC
> > group-_group_
> > > bowtie2.log for each read set

> > > reads mapped to assembly index for each read set (.bam,.bai)

***
## GenomeBinning
DASTool

> DAStool bin evaluations (.eval)

> Merged contig2bin file for MaxBin2 and MetaBat2 (.tsv)

> DASTool log (.log)

> DASTool refined bins (.tsv)

> contig sequence lengths (.seqlength)

bins
> refined bins (.fa)

unbinned 
> unbinned contigs (.fa)

depths
> bins
> > summary of bin depths (.tsv)

> > heatmap of depths for each read set across refined bins (.png)

> contig

> > merged contigs depths from MaxBin2 contig2bin and MetaBat2 contig2bin (.txt.gz)

MaxBin2
> bins
> > MaxBin2 bins (fa.gz)
> discarded
> > MaxBin2 contigs that we too short (.gz)
> unbinned
> > discarded
> > > discarded contigs (fa.gz)

MetaBat2
> MetaBat2 bins (fa.gz)
discarded
> contigs of low depth and short length (.fa.gz)
> unbinned
> > discarded
> > > discarded contigs (fa.gz)

QC
>checkm_summary (.tsv)

>CheckM
>>refined bins QA (.txt)

>>refined bins lineage_wf (.tsv)

>>unbinned QA (.txt)

>>unbinned lineage_wf (.tsv)

>>refined bins lineage_wf
>>>lineage_wf files

>>unbinned lineage_wf
>>>lineage_wf files

***

## multiqc

multiqc_data

> multiqc plots of fastqc output

multiqc_plots
> pdf (pdf plots from fastqc)

> png (png plots from fastqc)

> svg (svg plots from fastqc)

mutliqc_report.html 

***

## pipeline_info
execution report of run (.html)

execution timeline of run (.html)

execution trace of run (.txt)

params (.json)

pipeline dag (.html)

software versions (.yml)