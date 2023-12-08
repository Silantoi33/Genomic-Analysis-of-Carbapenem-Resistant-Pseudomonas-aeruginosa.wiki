### Whole Genome Sequencing and Genomic Analysis
1. Genomic DNA of Pa19 & Pa151 were extractedusing PureLink Quick Gel Extraction & PCR Purifcation Combo Kit 
2. Illumina paired-end libraries were constructed using a Nextera XT DNA Library Preparation Kit (Illumina Inc.), according to the manufacturer’s guidelines. 
3. Whole genome sequencing was performed using an Illumina MiSeq platform with 300-bp read lengths.
4. Reads were de novo assembled using SPAdes 3.13,1 and the resulting contigs were  automatically annotated by NCBI Prokaryotic Genome Annotation Pipeline (PGAP) version 3.2
5. Antibiotic resistance genes were predicted using ResFinder 4.13 and the Comprehensive  Antibiotic Resistance Database (CARD)
6. Multi-locus Sequence Typing prediction was performed using MLST v.2.0.
7. Heavy metal (HM) resistance genes were manually identifed using the NCBI database6 and Geneious Prime version 2020.04
8. Phage prediction was performed by Genome Detective Virus Tool software
9. rmtD gene was detected and aligned by BLASTn against the rmtD1 allele of the P. aeruginosa (PA0905 strain), recovered from a human patient (GenBank accession number. DQ914960).
10. virulence genes, effux systems, and regulators were determined through the Virulence Factor Database.8 
11. Serotype was predicted using Past 1.0 
12. SNP-based phylogenetic analysis was performed by using Prokka 1.13.4
13. Pangenome annotation, followed by Roary 3.13.0
14. RAxML-NG version 0.9.013 for phylogenetic construction and a maximum likelihood tree based on SNP alignment
15. comparative genomic analysis was performed by BRIG v.0.95