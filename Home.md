# Welcome to the RNAseq wiki for the Campeau lab! 

This is the manual to use the RNAseq pipeline to analyze RNAseq data. You will be able to go from an original file downloaded from the sequencing platform (FASTQ or BAM) to differential analysis. Software needed on Windows: PuTTY for ssh connection to Compute Canada servers, WinSCP for easy file transfer from your computer to the servers, Rbase and RStudio for Differential Expression Analysis.

If you are stuck on any point, send an email to campeaupipelines@gmail.com, or go to the C3G open house ([register](http://www.computationalgenomics.ca/open-door/) first)


## I. Generation of read count matrix
First, we need to align reads to a reference genome, then count how many reads correspond to each gene. 

1. Download original files from nanuq. They can either be in FASTQ or BAM format. FASTQ files are files containing read sequences, BAM are reads aligned to a reference genome.

2. Make sure the original files are copied onto a hard-drive for safekeeping. 

3. Copy the files to a Compute Canada server onto your scratch space (~/scratch). Cedar, Graham, or Beluga can be used. On Windows, WinSCP can be used to drag and drop files for transfer. 

4. Connect onto Compute Canada into your scratch space and copy the RNAseq pipeline using git:
```
git clone https://github.com/CampeauPipelines/RNAseq
```
   You should now have a directory called RNAseq with all the files necessary for using the pipeline. 

5. Run the pipeline according to the instruction (open the READ.ME file with a text editor such as vim or nano).

You should now have count matrices for each of the samples.


## II. Quality Control
1. Before doing anything, you need to make sure everything is correct for downstream analysis. The pipeline runs [RNASe-QC](https://software.broadinstitute.org/cancer/cga/rna-seqc), which gives you information on sequencing quality, and alignment metrics. Download the zipped metrics file onto your own computer, and unzip it. Then open the .html file and look at the stats. Alignment should be >90% of reads, and there shouldn't be too many duplicate reads, reads not passing vendor QC, etc... If there is low alignment, possible problems could be:
- Wrong reference genome (i.e. wrong species)
- Contamination
- Bad Quality RNA (should not happen with RNA QC before library preparation)


2. Download the new BAM files for your samples onto your computer and copy them onto a hard-drive. Using [IGV](https://software.broadinstitute.org/software/igv/), lookup the position of the mutation you are expecting and verify its presence. Opening a BAM file with IGV requires a BAM index file (.bai). If you do not have it, open IGV then go to _Tools>run IGV tools_. Select your BAM file and run the Index function. 


## III. Differential Gene Expression Analysis
Now that you have created files with read counts for each sample, you want to compare your samples. This analysis is done using R. 