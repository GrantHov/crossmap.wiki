Welcome to the Crossmapper wiki!

In this tutorial we will guide the user of Crossmapper through the basic steps of the analysis starting from the software installation up to interpretation of obtained results.

Installation of the Crossmapper can be achieved by using Anaconda environment manager. The user is only required to have Anaconda installed (see the manual for Anaconda or Miniconda installation steps), which will efficiently manage all dependencies required for Crossmapper. Our pipeline is available as a command-line tool for Linux and MacOS operating systems. Crossmapper is written in python 3.6, hence we highly recommend our users to run it in a separate environment with python 3.6 or later to avoid potential syntax conflicts with previous python versions.

Once Anaconda is set up, the user can install Crossmapped simply by:

`conda create -n crossmapper python=3.6`

`source activate crossmapper`

`conda install -c bioconda crossmapper`

The fist two steps are optional if python3.6 is already used.
To check if the installation was successful, simply type

`crossmapper -h`

which should print the help page of the package.


The workflow of Crossmapper is illustrated in the scheme below.

The Crossmapper pipeline consists of three major steps:
1. Read simulation from two or more reference genomes/transcriptomes;
2. Mapping of simulated read back to the concatenated reference sequences;
3. Cross-mapping quantification and plotting.


Read simulation in Crossmapper is performed using wgsim software, a utility of samtools package. With standard parameters it simulates 10 mln 2x100 bp reads under 3 minutes for the primary genome assembly of human genome GRCh38, and under 1 min for _Saccharomyces cerevisiae_ genome.

Crossmapper allows the user to simulate two types of data - reads from the complete genome (DNAseq) and reads from the transcriptome (RNAseq). In the latter case the user should specify the gtf/gff file for the corresponding genome and Crossmapped will automatically extract the transcirptome using gffread utility, simulating the reads from the transcriptome. In principle, using this approach a user can simulate data from any part of the genome (i.e. 16sRNA for metagenomic studies) by feeding the Crossmapper an annotation file with regions of interest.



