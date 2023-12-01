# Step 1: Downloading Sequence Data
We obtained the sequences of all our strains from NCBI-GenBank by utilizing the provided accession numbers. The sequences were previously assembled, and unfortunately, we were unable to locate raw data for further analysis. The data retrieval was conducted through the Ubuntu terminal.

## Setup
```
pip install ncbi-acc-download
```

## Bash script
```
#loops through each file
#links

for file in $(cat /home/sequser/Downloads/GACRPA-Project/fasta.acc.list.txt)
do
#Download fasta files 
ncbi-acc-download --format fasta $file
done

#Download fasta links using the links

for a in $(cat /home/sequser/Downloads/GACRPA-Project/links.txt)
do
wget $a

#gunzip .gz files

gunzip *.gz
done
```

## Output
```
/home/sequser/Downloads/GACRPA-Project/fasta_files AE004091.2.fa  
                                                   CP014999.1.fa  
                                                   CP015001.1.fa  
                                                   CP015003.1.fa  
                                                   CP021380.2.fa  
                                                   LVXB01.1.fsa_nt  
                                                   PHSS01.1.fsa_nt  
                                                   PHST01.1.fsa_nt

```

# Step 2: Running strain typing (MLST)
## Script
```
# do mlst

for a in *.fa
do
mlst $a | cut -f 1,2,3 >> /home/sequser/Downloads/GACRPA-Project/gacrpa_results/gacrpa_mlst.tsv
done

for b in *.fsa_nt
do
mlst $b | cut -f 1,2,3 >> /home/sequser/Downloads/GACRPA-Project/gacrpa_results/gacrpa_mlst.tsv
done
```