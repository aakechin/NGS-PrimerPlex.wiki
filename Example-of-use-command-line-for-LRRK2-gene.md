# Extraction of _LRRK2_ gene coding regions
LRRK2 gene includes 51 coding exons (7784 bp including two intron nucleotides near exon-intron junctions). To design NGS-panel for sequencing it, first, you need to extract genome coordinates of regions studied. To do it, create text file with one word in it - LRRK2 and run script getGeneRegions.py:

```
python3 getGeneRegions.py \
-glf <path to the created file> \
-ref <path to the directory with reference genome GenBank-files> \
-wgref <path to the reference genome FASTA-file> \
-rf <path to file for output with extracted regions>
```

Open the output file in Microsoft Excel (or other similar programs) and change number of multiplexes for each region in 5th column from 1 to necessary number of multiplex reactions. This number can be estimated from the following facts: (1) total number of primer pairs (about 50-70 primer pairs can be joined together); (2) how many overlapping regions (overlapped primer pairs can not be joined); (3) size of amplicons (larger amplicons - less overlappings). Initially, we tried to sort primer pairs to 3 multiplex reactions, so change 1 in the 5th column from 1 to "1,2,3" (without quotes) and save it.

# Running primer design
Default settings are for DNA samples from formalin-fixed paraffin-embedded (FFPE) tissue specimens. To study germline mutations, like in this case, we can use amplicons of about 150 bp. So, we will use Minimal amplicon length as 130 bp, optimal and maximal - as 150 bp. Also, you can decrease number of primer pairs designed for 1 locus (-primernum1) to 5 (then the process will be faster). We can leave other values by default. So, the command will be the following:

```
python3 NGS_primerplex.py \
-regions <path to file created at the previous step> \
-ref <path to reference genome FASTA-file> \
-ad1 <adapter sequence for left primers> \
-ad2 <adapter sequence for right primers> \
-minampllen 130 \
-optampllen 150 \
-maxampllen 150 \
-blast \
-snps \
-dbsnp <path to VCF-file with SNPs> \
-th <number of threads that you computer allows using> \
-primernum1 5
```

Initial primer design will take some time (1-3 hours).