# Project Overview
A bioinformatics project analyzing genetic diversity among SARS-CoV-2 Alpha, Delta, and Omicron variants using sequence alignment, mutation analysis, and Python visualization.
The goal of this project is to explore how much genetic variation differs between the 3 major SARS-Cov2 lineages.

Research Question: 
How was genetic diversity in the SARS-Cov-2 genome contributed to the evolution of the major variants?

Objectives: 
-Collect SARS-CoV-2 genome sequences from Alpha, Delta, and Omicron lineages.

-Compare variant genomes against the Wuhan-Hu-1 reference genome.

-Perform multiple sequence alignment.

-Identify nucleotide substitutions, insertions, and deletions.

-Compare genetic differences among the three lineages.

-Visualize mutation patterns across the viral genome.

Data:
The FASTA sequences acquired for the 3 variants Alpha, Delta and Omicron was obtained from a national health database known as the NCBI. The National Center for Biotechnology Information is a free, reliable,
and accessible site that proves data such as DNA sequences and their accession
numbers. The reference genome Wuhan-Hu-1, with the accession number NC_045512.2 was also obtained from the NCBI. I used 10 genomes for each variant to improve the sample size and accuracy.
The reference genome Wuhan-Hu-1 was used to compare the genetic differences among the collected sequences.

Tools:
Python - Data processing
Terminal - launching jupyter notebook and downloading mafft
BioPython - Reading Genetic Sequences
MAFFT - Aligning FASTA sequences
Jupyter Notebook - contains code and documents results
matplotlib - used for data visualization
NCBI - database for obtaining genetic data

Project Files:
SARS_Cov2_Project.ipynb - contains python code and jupyter notebook
aligned_genomes.fasta - file with all aligned genetic sequences
all_genomes.fasta - file with all variants in fasta form
alpha.fasta - alpha genome fasta form
omicron.fasta - omicron genome fasta form
delta.fasta - genome fasta form
variants.fasta - seperate variants
reference.fasta - seperate reference
images folder - saved plots

Findings:
Omicron is by far the most divergent. At about 106 differences it is more than double Alpha or Delta. It is also the only lineage with an insertion (9 nt, which would be a 3-codon in-frame insertion), and it has about 3x the deletions of Delta. This matches Omicron's reputation as a big evolutionary jump, which is thought to have arisen during prolonged infection rather than through gradual change.

Alpha and Delta look similar in total (about 49 vs 48), but they differ in composition. Alpha's differences are weighted toward deletions (19 per genome), while Delta has more substitutions and fewer deletions (about 12).

Lineages are internally very consistent.

