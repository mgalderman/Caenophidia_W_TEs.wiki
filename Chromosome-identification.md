# Chromosome identification - synteny and read depth

For a few species, assembly either did not include W-linked scaffolds in primary assembly, or assembly was scaffold level and required identification of chromosome assignments. 

* Thamnophis elegans - The primary Garter Snake assembly (rThaEle1.pri) is assembled into chromosomes, but includes only the haplotype with the Z chromosome and not the W chromosome. We therefore identified putative W scaffolds from the alternative haplotype assembly.
* Naja naja - The primary Indian Cobra assembly (Nana_v5) is also chromosome-level, but was sequenced from a male. However, a scaffold-level assembly for a female (NN_10x_BNG) was also generated, thus we were able to combine sequence homology searches against the male.
* Deinagkistrodon acutus - The scaffold-level female and male assemblies for Five-pace viper include scaffolds putatively assigned to the sex chromosomes, which we confirmed using comparative mapping and log2FM thresholds for Z-linked and W-linked sequences, respectively.
* Crotalus horridus - The female Timber rattlesnake assembly (ASM5182045v1) includes chromosome-length scaffolds, but chromosomes were not assigned. We performed comparative mapping to identify autosome and sex chromosome scaffolds.

## Thamnophis elegans

# Synteny analysis using mashmap

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/genomes/t_elegans

mashmap -t 4 \
-r /media/queen/extradrive2/caenophidia_W_refugium/analysis/genomes/t_elegans/GCA_009769535.1_rThaEle1.pri_genomic_t_elegans.fasta \
-q /media/queen/extradrive2/caenophidia_W_refugium/analysis/genomes/t_elegans/GCA_009769695.1_rThaEle1.alt_genomic.fasta \
--perc_identity 88 --segLength 25000 -f one-to-one \
-o /media/queen/extradrive2/caenophidia_W_refugium/analysis/genomes/t_elegans/t_elegans_pri2alt.mashmap.out
```

# prep the mapped reads and index the reference genome to prepare for read mapping

```
cd /media/queen/extradrive2/caenophidia_W_refugium
bwa index ./genomes/t_elegans/GCA_009769695.1_rThaEle1.alt_genomic.fasta
```

# map reads from paired-ed fastq files for a male and female t_elegans

# male
```
bwa mem -t 16 ./genome/t_elegans/GCA_009769695.1_rThaEle1.alt_genomic.fasta \
./fastq/thamnophis_mDNA_1.fastq.gz \
./fastq/thamnophis_mDNA_2.fastq.gz | \
./samtools sort -O bam -T male -o ./bam/thamnophis_male.t_elegans_alt.bam -
```
# female
```
bwa mem -t 16 ./genome/t_elegans/GCA_009769695.1_rThaEle1.alt_genomic.fasta \
./fastq/thamnophis_fDNA_1.fastq.gz \
./fastq/thamnophis_fDNA_2.fastq.gz | \
./samtools sort -O bam -T male -o ./bam/thamnophis_female.t_elegans_alt.bam -
```

# filter to retain high quality reads
```
samtools view -@ 16 -q 30 -b ./bam/thamnophis_male.t_elegans_alt.bam > ./bam/thamnophis_male.t_elegans_alt.q30.bam

samtools view -@ 16 -q 30 -b ./bam/thamnophis_female.t_elegans_alt.bam > ./bam/thamnophis_female.t_elegans_alt.q30.bam
```

# index resulting bam files
```
samtools index ./bam/thamnophis_male.t_elegans_alt.q30.bam

samtools index ./bam/thamnophis_female.t_elegans_alt.q30.bam
```

# calculate read depth for male and female
```
mosdepth -t 4 --fast-mode -n -b 10000 -f /media/queen/extradrive2/caenophidia_W_refugium/genomes/t_elegans/GCA_009769695.1_rThaEle1.alt_genomic.fasta \
thamnophis_male.t_elegans_alt /media/queen/extradrive2/caenophidia_W_refugium/bam/thamnophis_male.t_elegans_alt.q30.bam

mosdepth -t 4 --fast-mode -n -b 10000 -f /media/queen/extradrive2/caenophidia_W_refugium/genomes/t_elegans/GCA_009769695.1_rThaEle1.alt_genomic.fasta \
thamnophis_female.t_elegans_alt /media/queen/extradrive2/caenophidia_W_refugium/bam/thamnophis_female.t_elegans_alt.q30.bam
```
# yay!

# make a combined data table with headers 
```
echo -e "scaffold\tstart\tend\tmale\tfemale" > thamnophis_results.mosdepth.txt

paste <(cat thamnophis_male.t_elegans_alt.regions.bed) <(cat thamnophis_female.t_elegans_alt.regions.bed) | \
awk 'BEGIN{OFS="\t"}{print $1,$2,$3,$4,$8}' >> thamnophis_results.mosdepth.txt
```

# Parsing code for windowed mosdepth results based on scaffold lists
```
head -n1 thamnophis_results.mosdepth.txt > thamnophis_results.mosdepth.auto.txt; for foo in `cat ../list.t_elegans.pri2alt.auto.txt`; do grep -w $foo thamnophis_results.mosdepth.txt >> thamnophis_results.mosdepth.auto.txt; done

head -n1 thamnophis_results.mosdepth.txt > thamnophis_results.mosdepth.chrZ.txt; for foo in `cat ../list.t_elegans.pri2alt.chrZ.txt`; do grep -w $foo thamnophis_results.mosdepth.txt >> thamnophis_results.mosdepth.chrZ.txt; done

head -n1 thamnophis_results.mosdepth.txt > thamnophis_results.mosdepth.none.txt; for foo in `cat ../list.t_elegans.pri2alt.none.txt`; do grep -w $foo thamnophis_results.mosdepth.txt >> thamnophis_results.mosdepth.none.txt; done
```

# Read in parsed windowed mosdepth results into R and perform read-depth analysis

# Naja naja

# Synteny analysis with mashmap code
```
cd /media/queen/extradrive2/caenophidia_W_refugium/genomes/

/usr/local/bin/mashmap -t 4 \
-r /media/queen/extradrive2/caenophidia_W_refugium/genomes/n_naja/GCA_009733165.1_Nana_v5_genomic.fasta \
-q /media/queen/extradrive2/caenophidia_W_refugium/genomes/n_naja/GCA_018093825.1_NN_10x_BNG_genomic_n_naja.fasta \
--perc_identity 99 --segLength 25000 -f one-to-one \
-o /media/queen/extradrive2/caenophidia_W_refugium/analysis/chromosome_identification/n_naja/mashmap/n_naja_pri2alt.mashmap.out
```

## results located in:
/media/queen/extradrive2/caenophidia_W_refugium/analysis/chromosome_identification/n_naja/mashmap

# extract all scaffold names in female assembly
```
grep '>' /media/queen/extradrive2/caenophidia_W_refugium/genomes/n_naja/GCA_018093825.1_NN_10x_BNG_genomic_n_naja.fasta | cut -d'>' -f2 | cut -d' ' -f1 > /media/queen/extradrive2/caenophidia_W_refugium/analysis/chromosome_identification/n_naja/mashmap/scaffold.list.naja.female.txt
```

# extract mashmap hits to the Z chromosome from male assembly (CM019155.1); get unique list of scaffolds
```
grep CM019155.1 n_naja_pri2alt.mashmap.out | cut -f1 | uniq -u > list.n_naja_.pri2alt.chrZ.txt
```

# extract mashmap results without hits to the Z chromosome (i.e., putatively autosomal) from male assembly (CM019155.1); get unique list of scaffolds
```
grep -v CM019155.1 n_naja_pri2alt.mashmap.out | cut -f1 | uniq -u > list.n_naja_.pri2alt.auto.txt
```

# generate temporary combined auto + chrZ scaffold list and reverse search the entire female scaffold list for scaffolds with NO hits in male assembly
```
cat list.n_naja_.pri2alt.auto.txt list.n_naja_.pri2alt.chrZ.txt > tmp.list.n_naja_.pri2alt.auto+chrZ.txt
```
This generated the file `list.n_naja_.pri2alt.none.txt`

Now all three list files are available for naja and can be used to parse mashmap results
```
/media/queen/extradrive2/caenophidia_W_refugium/analysis/chromosome_identification/n_naja/mashmap
scp queen@xenomorph.bio.virginia.edu:/media/queen/extradrive2/caenophidia_W_refugium/analysis/chromosome_identification/n_naja/mashmap/list.n_naja_.pri2alt.auto.txt /Users/Megan/Desktop/UVA/research/caenophidia_W_refugium/chromosome_ID/naja
scp queen@xenomorph.bio.virginia.edu:/media/queen/extradrive2/caenophidia_W_refugium/analysis/chromosome_identification/n_naja/mashmap/list.n_naja_.pri2alt.chrZ.txt /Users/Megan/Desktop/UVA/research/caenophidia_W_refugium/chromosome_ID/naja
scp queen@xenomorph.bio.virginia.edu:/media/queen/extradrive2/caenophidia_W_refugium/analysis/chromosome_identification/n_naja/mashmap/list.n_naja_.pri2alt.none.txt /Users/Megan/Desktop/UVA/research/caenophidia_W_refugium/chromosome_ID/naja
```

# navigate to working directory 
```
cd /media/queen/extradrive2/caenophidia_W_refugium
```

# index reference genome to prepare for read mapping
```
bwa index ./genomes/n_naja/GCA_018093825.1_NN_10x_BNG_genomic_n_naja.fasta 
```

# subsample fastq files to reduce file size and run time 
```
cd /media/queen/extradrive2/caenophidia_W_refugium/fastq

# for female
seqtk sample -s100 naja_fDNA_1.fastq.gz 0.05 > naja_fDNA_1.subset.fastq.gz
seqtk sample -s100 naja_fDNA_2.fastq.gz 0.05 > naja_fDNA_2.subset.fastq.gz

#male
seqtk sample -s101 naja_mDNA_1.fastq.gz 0.05 > naja_mDNA_1.subset.fastq.gz
seqtk sample -s101 naja_mDNA_2.fastq.gz 0.05 > naja_mDNA_2.subset.fastq.gz
```

# map reads from paired-ed fastq files for a male and female n_naja to reference genome (male)

# female 
```
bwa mem -t 16 ./genomes/n_naja/GCA_018093825.1_NN_10x_BNG_genomic_n_naja.fasta \
./fastq/naja_fDNA_1.subset.fastq.gz  \
./fastq/naja_fDNA_2.subset.fastq.gz | \
samtools sort -O bam -T female -o ./bam/n_naja/naja_female.n_naja_alt.bam -
```

# male 
```
bwa mem -t 16 ./genomes/n_naja/GCA_018093825.1_NN_10x_BNG_genomic_n_naja.fasta \
./fastq/naja_mDNA_1.subset.fastq.gz \
./fastq/naja_mDNA_2.subset.fastq.gz | \
samtools sort -O bam -T male -o ./bam/n_naja/naja_male.n_naja_alt.bam -
```

# filter to retain high quality reads
```
samtools view -@ 16 -q 30 -b ./bam/n_naja/naja_female.n_naja_alt.bam > ./bam/naja_female.n_naja_alt.q30.bam

samtools view -@ 16 -q 30 -b ./bam/n_naja/naja_male.n_naja_alt.bam > ./bam/naja_male.n_naja_alt.q30.bam
```

# index resulting bam files
```
samtools index ./bam/n_naja/naja_female.n_naja_alt.q30.bam

samtools index ./bam/n_naja/naja_male.n_naja_alt.q30.bam
```

# calculate read depth

# female
```
mosdepth -t 4 --fast-mode -n -b 10000 -f /media/queen/extradrive2/caenophidia_W_refugium/genomes/n_naja/GCA_018093825.1_NN_10x_BNG_genomic_n_naja.fasta \
naja_female.n_naja_alt /media/queen/extradrive2/caenophidia_W_refugium/bam/n_naja/naja_female.n_naja_alt.q30.bam
```

# male
```
mosdepth -t 4 --fast-mode -n -b 10000 -f /media/queen/extradrive2/caenophidia_W_refugium/genomes/n_naja/GCA_018093825.1_NN_10x_BNG_genomic_n_naja.fasta \
naja_male.n_naja_alt /media/queen/extradrive2/caenophidia_W_refugium/bam/n_naja/naja_male.n_naja_alt.q30.bam
```

# make a combined data table with headers 
```
echo -e "scaffold\tstart\tend\tmale\tfemale" > naja_results.mosdepth.txt

paste <(cat naja_male.n_naja_alt.regions.bed) <(cat naja_female.n_naja_alt.regions.bed) | \
awk 'BEGIN{OFS="\t"}{print $1,$2,$3,$4,$8}' >> naja_results.mosdepth.txt
```

# move combined data table to local directory
scp queen@xenomorph.bio.virginia.edu:/media/queen/extradrive2/caenophidia_W_refugium/analysis/chromosome_identification/n_naja/mosdepth/naja_results.mosdepth.txt /Users/Megan/Desktop/UVA/research/caenophidia_W_refugium/chromosome_ID/naja

#Parsing code for windowed mosdepth results based on scaffold lists
```
head -n1 naja_results.mosdepth.txt > naja_results.mosdepth.auto.txt; for foo in `cat /media/queen/extradrive2/caenophidia_W_refugium/analysis/chromosome_identification/n_naja/mashmap/list.n_naja_.pri2alt.auto.txt`; do grep -w $foo naja_results.mosdepth.txt >> naja_results.mosdepth.auto.txt; done

head -n1 naja_results.mosdepth.txt > naja_results.mosdepth.chrZ.txt; for foo in `cat /media/queen/extradrive2/caenophidia_W_refugium/analysis/chromosome_identification/n_naja/mashmap/list.n_naja_.pri2alt.chrZ.txt`; do grep -w $foo naja_results.mosdepth.txt >> naja_results.mosdepth.chrZ.txt; done

head -n1 naja_results.mosdepth.txt > naja_results.mosdepth.none.txt; for foo in `cat /media/queen/extradrive2/caenophidia_W_refugium/analysis/chromosome_identification/n_naja/mashmap/list.n_naja_.pri2alt.none.txt`; do grep -w $foo naja_results.mosdepth.txt >> naja_results.mosdepth.none.txt; done
```
# move to your local computer  and complete read depth analysis in R

# Deinagkistrodon acutus

------------------------------------------------------------------------------------------
# Set up environment

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/chromosome_identification
mkdir d_acutus
cd d_acutus
mkdir fastq bam mosdepth
```
# Filtering short scaffolds from reference genome 
```
cd /media/queen/extradrive2/caenophidia_W_refugium/genomes/d_acutus
```
# run python list extractor python script on reference fasta
```
python fasta_seq_length.py /media/queen/extradrive2/caenophidia_W_refugium/genomes/d_acutus/Deinagkistrodon_acutus.fasta > ./d_acutus.scaffold-lengths.txt
```

# parse sequences >1000 based on list output
```
awk '$2 >= 1000 {print $1}' d_acutus.scaffold-lengths.txt > d_acutus.scaffold.keep-list.txt
```

# Use python script to extract fasta sequences based on input list to write to file with name that's distinct from original fasta 

```
python scaffold_list_extractor.py ./Deinagkistrodon_acutus.fasta ./d_acutus.scaffold.keep-list.txt ./Deinagkistrodon_acutus.tmp.fasta
```

# Archive original genome fasta to archive folder within genome directory

# Rename new genome fasta with original fasta name 

# To verify, use 'grep' search > wc -l to get the count of the number of scaffolds in the revised genome 
```
grep ">" Deinagkistrodon_acutus.tmp.fasta | wc -l
```

# Retrieve fastq data for female and male Deinagkistrodon

We'll pull reads from their accessions on NCBI SRA using `fasterq-dump` from SRA toolkit.

The accessions for the samples are:
* female: SRR3223527
* male: SRR3223535

```
cd cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/chromosome_identification/d_acutus
cd fastq
fasterq-dump --split-files -p SRR3223527
fasterq-dump --split-files -p SRR3223535
```

Note: gzip downloaded fastq files

```
for i in *.fastq; do gzip $i; done
```

Rename the read files before proceeding to mapping:
```
mv SRR3223527_1.fastq.gz d_acutus_female_1.fastq.gz
mv SRR3223527_2.fastq.gz d_acutus_female_2.fastq.gz
mv SRR3223535_1.fastq.gz d_acutus_male_1.fastq.gz
mv SRR3223535_2.fastq.gz d_acutus_male_2.fastq.gz
cd ..
```

# Map reads to the reference genome

Index the reference genome prior to mapping:

```
bwa index /media/queen/extradrive2/caenophidia_W_refugium/genomes/d_acutus/Deinagkistrodon_acutus.fasta
```

Map reads using `bwa mem`:

```
bwa mem -t 8 /media/queen/extradrive2/caenophidia_W_refugium/genomes/d_acutus/Deinagkistrodon_acutus.fasta ./fastq/d_acutus_female_1.fastq.gz ./fastq/d_acutus_female_2.fastq.gz | samtools sort -O bam -T d_acutus.female -o ./bam/d_acutus.female.bam -
bwa mem -t 8 /media/queen/extradrive2/caenophidia_W_refugium/genomes/d_acutus/Deinagkistrodon_acutus.fasta ./fastq/d_acutus_male_1.fastq.gz ./fastq/d_acutus_male_2.fastq.gz | samtools sort -O bam -T d_acutus.male -o ./bam/d_acutus.male.bam -
```

Filter for high-quality mappings using `samtools`:

```
samtools view -q 30 -b ./bam/d_acutus.female.bam > ./bam/d_acutus.female.q30.bam
samtools view -q 30 -b ./bam/d_acutus.male.bam > ./bam/d_acutus.male.q30.bam
```

Index the quality filtered bam files:

```
samtools index ./bam/d_acutus.female.q30.bam
samtools index ./bam/d_acutus.male.q30.bam
```

Remove original bam files after quality filtering:

```
rm ./bam/d_acutus.female.bam
rm ./bam/d_acutus.male.bam
```

# Formatting D. acutus genome BED file

Retrieve copy of fasta seq length script to working directory from  https://github.com/drewschield/rattlesnake_w_chromosome/blob/main/python/fasta_seq_length.py

Run on D. acutus genome
```
python fasta_seq_length.py /media/queen/extradrive2/caenophidia_W_refugium/genomes/d_acutus/Deinagkistrodon_acutus.fasta > ./d_acutus.scaffold-lengths.txt
```
Turn the output scaffold lengths into a BED file with three columns (scaffold, start [0], end [length of scaffold])
```
awk 'BEGIN{OFS="\t"}{print $1, 0, $2}' ./d_acutus.scaffold-lengths.txt > ./d_acutus.scaffold.bed
```
Use the .bed file in mosdepth analysis 

# Calculate coverage using mosdepth

We'll run `mosdepth` to obtain coverage information per scaffold.

```
mosdepth -t 4 --fast-mode -n -b d_acutus.scaffold.bed -f /media/queen/extradrive2/caenophidia_W_refugium/genomes/d_acutus/Deinagkistrodon_acutus.fasta ./mosdepth/d_acutus.female ./bam/d_acutus.female.q30.bam
mosdepth -t 4 --fast-mode -n -b d_acutus.scaffold.bed -f /media/queen/extradrive2/caenophidia_W_refugium/genomes/d_acutus/Deinagkistrodon_acutus.fasta ./mosdepth/d_acutus.male ./bam/d_acutus.male.q30.bam
```

# Combine output, make a combined data table with headers 
```
echo -e "scaffold\tstart\tend\tmale\tfemale" > deinagkistrodon_results.mosdepth.txt

paste <(cat d_acutus.male.regions.bed) <(cat d_acutus.female.regions.bed) | \
awk 'BEGIN{OFS="\t"}{print $1,$2,$3,$4,$8}' >> deinagkistrodon_results.mosdepth.txt
```

TO DO AFTER:
1. Unzip mosdepth results
2. Format R script to calculate log2FM ratio per scaffold
3. Output autosome, Z, and W scaffold lists!


# Crotalus horridus

# Set up environment

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/chromosome_identification
mkdir c_horridus
cd c_horridus
mkdir fastq bam mosdepth
```

# Checking for short scaffolds in reference genome 
```
cd /media/queen/extradrive2/caenophidia_W_refugium/genomes/c_horridus
```
# run python list extractor python script on reference fasta
```
python fasta_seq_length.py /media/queen/extradrive2/caenophidia_W_refugium/genomes/c_horridus/c_horridus.ncbi.fasta > ./c_horridus.scaffold-lengths.txt
```

Reference genome has large scaffolds that don't have to be filtered 

# Retrieve fastq data for female and male horridus

We'll pull reads from their accessions on NCBI SRA using `fasterq-dump` from SRA toolkit.

The accessions for the samples are:
* female: SRR5270836
* male: SRR5270839

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/chromosome_identification/c_horridus
cd fastq
fasterq-dump --split-files -p SRR5270836
fasterq-dump --split-files -p SRR5270839
```

Note: gzip downloaded fastq files

```
for i in *.fastq; do gzip $i; done
```

Rename the read files before proceeding to mapping:
```
mv SRR5270836_1.fastq.gz c_horridus_female_1.fastq.gz
mv SRR5270836_2.fastq.gz c_horridus_female_2.fastq.gz
mv SRR5270839_1.fastq.gz c_horridus_male_1.fastq.gz
mv SRR5270839_2.fastq.gz c_horridus_male_2.fastq.gz
cd ..
```
# Map reads to the reference genome

Index the reference genome prior to mapping:

```
bwa index /media/queen/extradrive2/caenophidia_W_refugium/genomes/c_horridus/c_horridus.ncbi.fasta
```

Map reads using `bwa mem`:

```
nohup sh -c "bwa mem -t 8 /media/queen/extradrive2/caenophidia_W_refugium/genomes/c_horridus/c_horridus.ncbi.fasta ./fastq/c_horridus_female_1.fastq.gz ./fastq/c_horridus_female_2.fastq.gz | samtools sort -O bam -T c_horridus.female -o ./bam/c_horridus.female.bam -" > horridus.bwa.fDNA.log &
nohup sh -c "bwa mem -t 8 /media/queen/extradrive2/caenophidia_W_refugium/genomes/c_horridus/c_horridus.ncbi.fasta ./fastq/c_horridus_male_1.fastq.gz ./fastq/c_horridus_male_2.fastq.gz | samtools sort -O bam -T c_horridus.male -o ./bam/c_horridus.male.bam -" > horridus.bwa.mDNA.log &
```

Filter for high-quality mappings using `samtools`:

```
samtools view -q 30 -b ./bam/c_horridus.female.bam > ./bam/c_horridus.female.q30.bam
samtools view -q 30 -b ./bam/c_horridus.male.bam > ./bam/c_horridus.male.q30.bam
```

Index the quality filtered bam files:

```
samtools index ./bam/c_horridus.female.q30.bam
samtools index ./bam/c_horridus.male.q30.bam
```

Remove original bam files after quality filtering:

```
rm ./bam/c_horridus.female.bam
rm ./bam/c_horridus.male.bam
```
# Formatting C. horridus genome BED file

Retrieve copy of fasta seq length script to working directory from  https://github.com/drewschield/rattlesnake_w_chromosome/blob/main/python/fasta_seq_length.py

Run on C. horridus genome
```
python fasta_seq_length.py /media/queen/extradrive2/caenophidia_W_refugium/genomes/c_horridus/c_horridus.ncbi.fasta > ./c_horridus.scaffold-lengths.txt
```
Turn the output scaffold lengths into a BED file with three columns (scaffold, start [0], end [length of scaffold])
```
awk 'BEGIN{OFS="\t"}{print $1, 0, $2}' ./c_horridus.scaffold-lengths.txt > ./c_horridus.scaffold.bed
```
Use the .bed file in mosdepth analysis 

# Calculate coverage using mosdepth
# Did analyses for both scaffolds and for 10kb windows.

We'll run `mosdepth` to obtain coverage information per scaffold.

```
mosdepth -t 4 --fast-mode -n -b c_horridus.scaffold.bed -f /media/queen/extradrive2/caenophidia_W_refugium/genomes/c_horridus/c_horridus.ncbi.fasta ./mosdepth/c_horridus.female ./bam/c_horridus.female.q30.bam
mosdepth -t 4 --fast-mode -n -b c_horridus.scaffold.bed -f /media/queen/extradrive2/caenophidia_W_refugium/genomes/c_horridus/c_horridus.ncbi.fasta ./mosdepth/c_horridus.male ./bam/c_horridus.male.q30.bam
```

We'll run `mosdepth` to obtain coverage information per 10kb windows.

```
mosdepth -t 4 --fast-mode -n -b 10000 -f /media/queen/extradrive2/caenophidia_W_refugium/genomes/c_horridus/c_horridus.ncbi.fasta ./mosdepth/c_horridus.female ./bam/c_horridus.female.q30.bam
mosdepth -t 4 --fast-mode -n -b 10000 -f /media/queen/extradrive2/caenophidia_W_refugium/genomes/c_horridus/c_horridus.ncbi.fasta ./mosdepth/c_horridus.male ./bam/c_horridus.male.q30.bam
```

# Combine output for the option you decide on
# make a combined data table with headers 

```
cd mosdepth

gunzip c_horridus.female.regions.bed.gz

gunzip c_horridus.male.regions.bed.gz
```

```
echo -e "scaffold\tstart\tend\tmale\tfemale" > c_horridus_results.mosdepth.txt

paste <(cat c_horridus.male.regions.bed) <(cat c_horridus.female.regions.bed) | \
awk 'BEGIN{OFS="\t"}{print $1,$2,$3,$4,$8}' >> c_horridus_results.mosdepth.txt
```

# Copy files to local computer 

TO DO AFTER:
1. Unzip mosdepth results
2. Format R script to calculate log2FM ratio per scaffold
3. Output autosome, Z, and W scaffold lists!

# Split apart W chom and autosome mashup 

Make list with scaffold name 

'c_horridus.chrW_auto.scaf.txt'

Use python script to extract scaffold from fasta file

```
python scaffold_list_extractor.py ../../../genomes/c_horridus/c_horridus.ncbi.fasta ./c_horridus.chrW_auto.scaf.txt ./c_horridus_chrW_auto.fasta
```

Use samtools faidx to seperate the auto portion of the scaffold and the W portion of the scaffold 

```
samtools faidx c_horridus_chrW_auto.fasta JBNQXW010000007.1:64550000-131329427 -o c_horridus_chrW.fasta 
samtools faidx c_horridus_chrW_auto.fasta JBNQXW010000007.1:1-67449999 -o c_horridus_auto_scaf.fasta 
mkdir W_ID
mv c_horridus_* W_ID/
```

Make list with all but the W + auto scaffold - that means all scaffolds EXCEPT JBNQXW010000007.1

'scaffolds_excluding.txt'

Use python script to extract scaffold from fasta file

```
python scaffold_list_extractor.py ../../../genomes/c_horridus/c_horridus.ncbi.fasta ./scaffolds_excluding.txt ./c_horridus_excluding.fasta
```

The auto scaffold is now named 
	>JBNQXW010000007.1:1-67449999
The chrW scaffold is now named
	>JBNQXW010000007.1:64550000-131329427


Then combine 'c_horridus_excluding.fasta' with 'c_horridus_chrW.fasta' and 'c_horridus_auto_scaf.fasta' to create a complete fasta with the auto scaffold
and the W scaffold separated.

```
cd W_ID
cat c_horridus_excluding.fasta c_horridus_auto_scaf.fasta c_horridus_chrW.fasta > c_horridus_refined.fasta

```
Rename new scaffold headers

```

cp c_horridus_refined.fasta c_horridus_refined.copy.fasta
sed 's/^>.*JBNQXW010000007.1:1-67449999.*/>JBNQXW010000007.1.auto/' c_horridus_refined.copy.fasta > c_horridus_refined.copyV2.fasta
sed 's/^>.*JBNQXW010000007.1:64550000-131329427.*/>JBNQXW010000007.1.chrW/' c_horridus_refined.copyV2.fasta > c_horridus_refined.copyV3.fasta
mv c_horridus_refined.copyV3.fasta c_horridus_refined.final.fasta
```
Use new final fasta for analysis in repeatmasker.
