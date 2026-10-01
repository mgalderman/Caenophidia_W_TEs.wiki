#Kimura landscape plot generation

Using repeatmasker landscape output files to create kimura landscape distributions in R

-Exported landscape file to BBedit
-Pulled out final portion of file- distribution of ages by element type and converted into .txt file
-open that file in BBedit and replace spaces with tabs
-take tab separated landscape table and read into excel file (landscape_summary_template)
	-Template will summarize large list of specific element types into major categories for plotting repeat landscape 

-Copy the landscape summary and paste into new .txt file in BBedit 
-Convert tabs to spaces
-Save files as a new file with .summary in name (ie- v_berus_landscape.summary.txt)
-Use .summary.txt files in R script called plot_landscapes.R to create kimura landscape figures 
	-Read figures into illustrator to modify color palate and prepare for final figure format 
	
-export the figure from R in dimensions: 4x7
	
Workflow

- Created excel sheets to summarize RepeatMasker .landscape outputs for each species
- Within each excel sheet is a tab for autosome summary, Z chrom, and W chrom summaries, separately
- Summarizing by broad categories: DNA, LINEs, LTRs, SINEs, others, unknown
- Use summaries to create kimura landscape distributions in R

Single scaffold chop experiment

In this step, I will do an experiment to try and solve the issue we're running into where single scaffold chromosome lists are resulting in truncated and incorrect RepeatMasker landscape outputs. 
This is likely due to the calcDivergenceFromAligh.pl script on parsed .align outputs 

I am testing if chopping up the scaffold into pieces then running RepeatMasker on the new .fasta of the chopped chromosome will fix the issue

Species and chromosomes that have to be split:
- Thamnophis elegans chr Z
- Naja naja chr Z
- Vipera berus chr W
- Vipera berus chr Z
- Vipera ursinii chr W
- Vipera ursinii chr Z
- Cerastes gasperettii chr W
- Cerastes gasperettii chr Z
- Crotalus viridis chr Z
- Crotalus adamanteus chr W
- Crotalus adamanteus chr Z
- Crotalus horridus chr Z
-------------------------------------------------------------------------------------------
Workflow 
Testing on t_elegans Z chromosome
Navigate to RepeatMasker directory

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker

mkdir tmp_t_elegans

```

Split apart Z chromosome scaffold from the rest of the genome 

Make list with scaffold name 

```
'tmp_t_elegans_chrZ.scaf.txt'

## Use python script to extract scaffold from fasta file

python scaffold_list_extractor.py ../../../genomes/t_elegans/t_elegans.final.fasta ./tmp_t_elegans_chrZ.scaf.txt ./t_elegans_chrZ.fasta

```

Use samtools faidx to break up the Z chromosome into 5 pieces. The section bp are: 
1) 1 - 29,026,174
2) 29,026,175 - 58,052,349
3) 58,052,350 - 87,078,524
4) 87,078,525 - 116,104,699
5) 116,104,700 - 145,130,870

```
samtools faidx t_elegans_chrZ.fasta CM020113.1:1-29026174 -o t_elegans_chrZ_1.fasta 

samtools faidx t_elegans_chrZ.fasta CM020113.1:29026175-58052349 -o t_elegans_chrZ_2.fasta 

samtools faidx t_elegans_chrZ.fasta CM020113.1:58052350-87078524 -o t_elegans_chrZ_3.fasta

samtools faidx t_elegans_chrZ.fasta CM020113.1:87078525-116104699 -o t_elegans_chrZ_4.fasta

samtools faidx t_elegans_chrZ.fasta CM020113.1:116104700-145130870 -o t_elegans_chrZ_5.fasta

```

Combine fragments into one fasta
```

cat t_elegans_chrZ_1.fasta t_elegans_chrZ_2.fasta t_elegans_chrZ_3.fasta t_elegans_chrZ_4.fasta t_elegans_chrZ_5.fasta > t_elegans_scaffolded_chrZ.fasta
```

Rename new scaffold headers

```

cp t_elegans_scaffolded_chrZ.fasta t_elegans_scaffolded_chrZ.COPY.fasta

sed 's/^>.*CM020113.1:1-29026174.*/>chrZ.scaffold.1/' t_elegans_scaffolded_chrZ.COPY.fasta > t_elegans_scaffolded_chrZ.COPYv2.fasta
sed 's/^>.*CM020113.1:29026175-58052349.*/>chrZ.scaffold.2/' t_elegans_scaffolded_chrZ.COPYv2.fasta > t_elegans_scaffolded_chrZ.COPYv3.fasta
sed 's/^>.*CM020113.1:58052350-87078524.*/>chrZ.scaffold.3/' t_elegans_scaffolded_chrZ.COPYv3.fasta > t_elegans_scaffolded_chrZ.COPYv4.fasta
sed 's/^>.*CM020113.1:87078525-116104699.*/>chrZ.scaffold.4/' t_elegans_scaffolded_chrZ.COPYv4.fasta > t_elegans_scaffolded_chrZ.COPYv5.fasta
sed 's/^>.*CM020113.1:116104700-145130870.*/>chrZ.scaffold.5/' t_elegans_scaffolded_chrZ.COPYv5.fasta > t_elegans_scaffolded_chrZ.COPYv6.fasta

mv t_elegans_scaffolded_chrZ.COPYv6.fasta t_elegans_scaffolded_chrZ.FINAL.fasta
cd /media/queen/extradrive2/caenophidia_W_refugium/genomes/t_elegans
mv t_elegans_scaffolded_chrZ.FINAL.fasta t_elegans.scaffolded_chrZ.fasta

```

Scaffolded Thamnophis elegans chromosome Z fasta is now called:

't_elegans.scaffolded_chrZ.fasta'


Moving onto RepeatMasker analysis on just the Z chromosome for t_elegans

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker/tmp_t_elegans
cd ..
```

Make script for RepeatMasker shell script using nano and the code below.

'mask_repeats.t_elegans.chrZ.sh'

Make script executable  
```
chmod +x mask_repeats.t_elegans.chrZ.sh
```
Run the script
```
conda activate pixy

./mask_repeats.t_elegans.chrZ.sh
```


Code for t_elegans RepeatMasker analysis: 'mask_repeats.t_elegans.chrZ.sh'

Rename directory
```
mv tmp_t_elegans t_elegans_chrZ
```

Naja naja Z chromosome

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker

mkdir n_naja_chrZ

```

Split apart Z chromosome scaffold from the rest of the genome 

Make list with scaffold name 

```
'n_naja_chrZ.scaf.txt'

Use python script to extract scaffold from fasta file

python scaffold_list_extractor.py ../../../genomes/n_naja/n_naja.final.fasta ./n_naja_chrZ.scaf.txt ./n_naja_chrZ.fasta

```

Use samtools faidx to break up the Z chromosome into 5 pieces. The section bp are: 
1) 1 - 51,535,805
2) 51,535,806 - 103,071,610
3) 103,071,611 - 154,607,413

```
samtools faidx n_naja_chrZ.fasta CM019155.1:1-51535805 -o n_naja_chrZ_1.fasta 
samtools faidx n_naja_chrZ.fasta CM019155.1:51535806-103071610 -o n_naja_chrZ_2.fasta 
samtools faidx n_naja_chrZ.fasta CM019155.1:103071611-154607413 -o n_naja_chrZ_3.fasta

```

Combine fragments into one fasta
```

cat n_naja_chrZ_1.fasta n_naja_chrZ_2.fasta n_naja_chrZ_3.fasta > n_naja_scaffolded_chrZ.fasta
```

Rename new scaffold headers

```

cp n_naja_scaffolded_chrZ.fasta n_naja_scaffolded_chrZ.COPY.fasta

sed 's/^>.*CM019155.1:1-51535805.*/>chrZ.scaffold.1/' n_naja_scaffolded_chrZ.COPY.fasta > n_naja_scaffolded_chrZ.COPYv2.fasta
sed 's/^>.*CM019155.1:51535806-103071610.*/>chrZ.scaffold.2/' n_naja_scaffolded_chrZ.COPYv2.fasta > n_naja_scaffolded_chrZ.COPYv3.fasta
sed 's/^>.*CM019155.1:103071611-154607413.*/>chrZ.scaffold.3/' n_naja_scaffolded_chrZ.COPYv3.fasta > n_naja_scaffolded_chrZ.COPYv4.fasta



mv n_naja_scaffolded_chrZ.COPYv4.fasta n_naja_scaffolded_chrZ.FINAL.fasta
mv n_naja_scaffolded_chrZ.FINAL.fasta n_naja.scaffolded_chrZ.fasta
cp n_naja.scaffolded_chrZ.fasta /media/queen/extradrive2/caenophidia_W_refugium/genomes/n_naja

```

Scaffolded Naja naja chromosome Z fasta is now called:

'n_naja.scaffolded_chrZ.fasta'


Moving onto RepeatMasker analysis on just the Z chromosome for n_naja

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker/n_naja_chrZ
cd ..
```

Make script for RepeatMasker shell script using nano and the code below.

'mask_repeats.n_naja.chrZ.sh'

Make script executable  
```
chmod +x mask_repeats.n_naja.chrZ.sh
```
Run the script
```
conda activate pixy
./mask_repeats.n_naja.chrZ.sh
```

Vipera berus W chromosome 

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker

mkdir v_berus_chrW

```

Split apart W chromosome scaffold from the rest of the genome 

Make list with scaffold name 

```
cd v_berus_chrW 

nano  

'v_berus_chrW.scaf.txt'

## Use python script to extract scaffold from fasta file

cd..

python scaffold_list_extractor.py ../../genomes/v_berus/v_berus.ncbi.fasta ./v_berus_chrW/v_berus_chrW.scaf.txt ./v_berus_chrW/v_berus_chrW.fasta

cd /v_berus_chrW

```

Use samtools faidx to break up the W chromosome into 5 pieces. The section bp are: 
1) 1 - 25,547,236
2) 25,547,237 - 51,093,472
3) 51,093,472 - 76,641,710

```
samtools faidx v_berus_chrW.fasta OZ077565.1:1-25547236 -o v_berus_chrW_1.fasta 
samtools faidx v_berus_chrW.fasta OZ077565.1:25547237-51093472 -o v_berus_chrW_2.fasta 
samtools faidx v_berus_chrW.fasta OZ077565.1:51093472-76641710 -o v_berus_chrW_3.fasta

```

Combine fragments into one fasta
```

cat v_berus_chrW_1.fasta v_berus_chrW_2.fasta v_berus_chrW_3.fasta > v_berus_scaffolded_chrW.fasta
```

Rename new scaffold headers

```

sed 's/^>.*OZ077565.1:1-25547236.*/>chrW.scaffold.1/' v_berus_scaffolded_chrW.fasta > v_berus_scaffolded_chrW.COPYv2.fasta
sed 's/^>.*OZ077565.1:25547237-51093472.*/>chrW.scaffold.2/' v_berus_scaffolded_chrW.COPYv2.fasta > v_berus_scaffolded_chrW.COPYv3.fasta
sed 's/^>.*OZ077565.1:51093472-76641710.*/>chrW.scaffold.3/' v_berus_scaffolded_chrW.COPYv3.fasta > v_berus_scaffolded_chrW.COPYv4.fasta

mv v_berus_scaffolded_chrW.COPYv4.fasta v_berus_scaffolded_chrW.FINAL.fasta
cp v_berus_scaffolded_chrW.FINAL.fasta /media/queen/extradrive2/caenophidia_W_refugium/genomes/v_berus
cd ../../../genomes/v_berus/
mv v_berus_scaffolded_chrW.FINAL.fasta v_berus.scaffolded_chrW.fasta

```

Scaffolded Vipera berus chromosome Z fasta is now called:

'v_berus.scaffolded_chrW.fasta'


## Moving onto RepeatMasker analysis on just the W chromosome for v_berus

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker/v_berus_chrW

cd ..
```

Make script for RepeatMasker shell script using nano and the code below.

'mask_repeats.v_berus.chrW.sh'

# make script executable  
```
chmod +x mask_repeats.v_berus.chrW.sh
```
# run the script
```
conda activate pixy
./mask_repeats.v_berus.chrW.sh
```

Vipera berus Z chromosome 

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker

mkdir v_berus_chrZ

```
Split apart Z chromosome scaffold from the rest of the genome 

Make list with scaffold name 

```
cd v_berus_chrZ 

nano  

'v_berus_chrZ.scaf.txt'

## Use python script to extract scaffold from fasta file

cd..

python scaffold_list_extractor.py ../../genomes/v_berus/v_berus.ncbi.fasta ./v_berus_chrZ/v_berus_chrZ.scaf.txt ./v_berus_chrZ/v_berus_chrZ.fasta

cd /v_berus_chrZ

```

Use samtools faidx to break up the Z chromosome into 5 pieces. The section bp are: 
1) 1 - 44,667,909
2) 44,667,910 - 89,335,818
3) 89,335,820 - 134,003,782

```
samtools faidx v_berus_chrZ.fasta OZ077560.1:1-44667909 -o v_berus_chrZ_1.fasta 
samtools faidx v_berus_chrZ.fasta OZ077560.1:44667910-89335818 -o v_berus_chrZ_2.fasta 
samtools faidx v_berus_chrZ.fasta OZ077560.1:89335820-134003728 -o v_berus_chrZ_3.fasta

```

Combine fragments into one fasta
```
cat v_berus_chrZ_1.fasta v_berus_chrZ_2.fasta v_berus_chrZ_3.fasta > v_berus_scaffolded_chrZ.fasta
```

Rename new scaffold headers

```
sed 's/^>.*OZ077560.1:1-44667909.*/>chrZ.scaffold.1/' v_berus_scaffolded_chrZ.fasta > v_berus_scaffolded_chrZ.COPYv2.fasta
sed 's/^>.*OZ077560.1:44667910-89335818.*/>chrZ.scaffold.2/' v_berus_scaffolded_chrZ.COPYv2.fasta > v_berus_scaffolded_chrZ.COPYv3.fasta
sed 's/^>.*OZ077560.1:89335820-134003728.*/>chrZ.scaffold.3/' v_berus_scaffolded_chrZ.COPYv3.fasta > v_berus_scaffolded_chrZ.COPYv4.fasta

mv v_berus_scaffolded_chrZ.COPYv4.fasta v_berus_scaffolded_chrZ.FINAL.fasta
cp v_berus_scaffolded_chrZ.FINAL.fasta /media/queen/extradrive2/caenophidia_W_refugium/genomes/v_berus
cd ../../../genomes/v_berus/
mv v_berus_scaffolded_chrZ.FINAL.fasta v_berus.scaffolded_chrZ.fasta

```

Scaffolded Vipera berus chromosome Z fasta is now called:

'v_berus.scaffolded_chrZ.fasta'


## Moving onto RepeatMasker analysis on just the Z chromosome for v_berus

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker/

```

Make script for RepeatMasker shell script using nano and the code below.

'mask_repeats.v_berus.chrZ.sh'

Make script executable  
```
chmod +x mask_repeats.v_berus.chrZ.sh
```
Run the script
```
conda activate pixy
./mask_repeats.v_berus.chrZ.sh
```

Vipera ursinii W chromosome

W chromosome scaffold : OX365972.1
W chromosome assembly size: 45,961,943 # genome size acquired from NCBI assembly 

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker

mkdir v_ursinii_chrW

```

Split apart W chromosome scaffold from the rest of the genome 

Make list with scaffold name 

```
cd v_ursinii_chrW 

nano  

'v_ursinii_chrW.scaf.txt'

## Use python script to extract scaffold from fasta file

cd..

python scaffold_list_extractor.py ../../genomes/v_ursinii/v_ursinii.ncbi.fasta ./v_ursinii_chrW/v_ursinii_chrW.scaf.txt ./v_ursinii_chrW/v_ursinii_chrW.fasta

cd /v_ursinii_chrW

```

Use samtools faidx to break up the W chromosome into 5 pieces. The section bp are: 
1) 1-15320647
2) 15320648-30641294
3) 30641294-45961943

```
samtools faidx v_ursinii_chrW.fasta OX365972.1:-15320647 -o v_ursinii_chrW_1.fasta 
samtools faidx v_ursinii_chrW.fasta OX365972.1:15320648-30641294 -o v_ursinii_chrW_2.fasta 
samtools faidx v_ursinii_chrW.fasta OX365972.1:30641294-45961943 -o v_ursinii_chrW_3.fasta
```

Combine fragments into one fasta
```
cat v_ursinii_chrW_1.fasta v_ursinii_chrW_2.fasta v_ursinii_chrW_3.fasta > v_ursinii_scaffolded_chrW.fasta
```

Rename new scaffold headers

```
sed 's/^>.*OZ077565.1:1:-15320647.*/>chrW.scaffold.1/' v_ursinii_scaffolded_chrW.fasta > v_ursinii_scaffolded_chrW.COPYv2.fasta
sed 's/^>.*OZ077565.1:15320648-30641294.*/>chrW.scaffold.2/' v_ursinii_scaffolded_chrW.COPYv2.fasta > v_ursinii_scaffolded_chrW.COPYv3.fasta
sed 's/^>.*OZ077565.1:30641294-45961943.*/>chrW.scaffold.3/' v_ursinii_scaffolded_chrW.COPYv3.fasta > v_ursinii_scaffolded_chrW.COPYv4.fasta

mv v_ursinii_scaffolded_chrW.COPYv4.fasta v_ursinii_scaffolded_chrW.FINAL.fasta
cp v_ursinii_scaffolded_chrW.FINAL.fasta /media/queen/extradrive2/caenophidia_W_refugium/genomes/v_ursinii
cd ../../../genomes/v_ursinii/
mv v_ursinii_scaffolded_chrW.FINAL.fasta v_ursinii.scaffolded_chrW.fasta

```

Scaffolded Vipera ursinii chromosome Z fasta is now called:

'v_ursinii.scaffolded_chrW.fasta'


## Moving onto RepeatMasker analysis on just the W chromosome for v_ursinii

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker/
```

Make script for RepeatMasker shell script using nano and the code below.

'mask_repeats.v_ursinii.chrW.sh'

Make script executable  
```
chmod +x mask_repeats.v_ursinii.chrW.sh
```
# run the script
```
conda activate pixy
./mask_repeats.v_ursinii.chrW.sh
```


Vipera ursinii Z chromosome 

Z chromosome  scaffold : OX365967.1

Z chromosome  assembly size: 127,138,603 # genome size acquired from NCBI assembly 

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker

mkdir v_ursinii_chrZ

```
# Split apart Z chromosome  scaffold from the rest of the genome 

# Make list with scaffold name 

```
cd v_ursinii_chrZ 

nano  

OX365967.1

'v_ursinii_chrZ.scaf.txt'

## Use python script to extract scaffold from fasta file

cd..

python scaffold_list_extractor.py ../../genomes/v_ursinii/v_ursinii.ncbi.fasta ./v_ursinii_chrZ/v_ursinii_chrZ.scaf.txt ./v_ursinii_chrZ/v_ursinii_chrZ.fasta

cd /v_ursinii_chrZ
```

Use samtools faidx to break up the Z chromosome  into 5 pieces. The section bp are: 
1) 1-42379534
2) 42379535-84759068
3) 84759069-127138603

```
samtools faidx v_ursinii_chrZ.fasta OX365967.1:1-42379534 -o v_ursinii_chrZ_1.fasta 
samtools faidx v_ursinii_chrZ.fasta OX365967.1:42379535-84759068 -o v_ursinii_chrZ_2.fasta 
samtools faidx v_ursinii_chrZ.fasta OX365967.1:84759069-127138603 -o v_ursinii_chrZ_3.fasta
```

Combine fragments into one fasta
```
cat v_ursinii_chrZ_1.fasta v_ursinii_chrZ_2.fasta v_ursinii_chrZ_3.fasta > v_ursinii_scaffolded_chrZ.fasta
```

Rename new scaffold headers

```
sed 's/^>.*OX365967.1:1-42379534.*/>chrZ.scaffold.1/' v_ursinii_scaffolded_chrZ.fasta > v_ursinii_scaffolded_chrZ.COPYv2.fasta
sed 's/^>.*OX365967.1:42379535-84759068.*/>chrZ.scaffold.2/' v_ursinii_scaffolded_chrZ.COPYv2.fasta > v_ursinii_scaffolded_chrZ.COPYv3.fasta
sed 's/^>.*OX365967.1:84759069-127138603.*/>chrZ.scaffold.3/' v_ursinii_scaffolded_chrZ.COPYv3.fasta > v_ursinii_scaffolded_chrZ.COPYv4.fasta

mv v_ursinii_scaffolded_chrZ.COPYv4.fasta v_ursinii_scaffolded_chrZ.FINAL.fasta
cp v_ursinii_scaffolded_chrZ.FINAL.fasta /media/queen/extradrive2/caenophidia_W_refugium/genomes/v_ursinii
cd ../../../genomes/v_ursinii/
mv v_ursinii_scaffolded_chrZ.FINAL.fasta v_ursinii.scaffolded_chrZ.fasta
```

Scaffolded Vipera ursinii chromosome Z fasta is now called:

'v_ursinii.scaffolded_chrZ.fasta'


## Moving onto RepeatMasker analysis on just the Z chromosome  for v_ursinii

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker/
```

Make script for RepeatMasker shell script using nano and the code below.

'mask_repeats.v_ursinii.chrZ.sh'

# make script executable  

```
chmod +x mask_repeats.v_ursinii.chrZ.sh
```
# run the script

```
conda activate pixy
./mask_repeats.v_ursinii.chrZ.sh
```

Cerastes gasperettii W chromosome

W chromosome scaffold : CM101943.1 ( called simply "W" in the fasta file )
W chromosome assembly size: 55,690,190 # genome size acquired from NCBI assembly 

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker

mkdir c_gasperettii_chrW

```

# Split apart W chromosome scaffold from the rest of the genome 

# Make list with scaffold name 

```
cd c_gasperettii_chrW 

nano  

W

'c_gasperettii_chrW.scaf.txt'

## Use python script to extract scaffold from fasta file

cd..

python scaffold_list_extractor.py ../../genomes/c_gasperettii/Cgasperettii_ncbi.fasta ./c_gasperettii_chrW/c_gasperettii_chrW.scaf.txt ./c_gasperettii_chrW/c_gasperettii_chrW.fasta

cd c_gasperettii_chrW

```

Use samtools faidx to break up the W chromosome into 5 pieces. The section bp are: 
1) 1-18563396
2) 18563397-37126793
3) 37126794-55690190

```
samtools faidx c_gasperettii_chrW.fasta W:1-18563396 -o c_gasperettii_chrW_1.fasta 
samtools faidx c_gasperettii_chrW.fasta W:18563397-37126793 -o c_gasperettii_chrW_2.fasta 
samtools faidx c_gasperettii_chrW.fasta W:37126794-55690190 -o c_gasperettii_chrW_3.fasta

```

Combine fragments into one fasta
```
cat c_gasperettii_chrW_1.fasta c_gasperettii_chrW_2.fasta c_gasperettii_chrW_3.fasta > c_gasperettii_scaffolded_chrW.fasta
```

Rename new scaffold headers

```
sed 's/^>.*W:1-18563396.*/>chrW.scaffold.1/' c_gasperettii_scaffolded_chrW.fasta > c_gasperettii_scaffolded_chrW.COPYv2.fasta
sed 's/^>.*W:18563397-37126793.*/>chrW.scaffold.2/' c_gasperettii_scaffolded_chrW.COPYv2.fasta > c_gasperettii_scaffolded_chrW.COPYv3.fasta
sed 's/^>.*W:37126794-55690190.*/>chrW.scaffold.3/' c_gasperettii_scaffolded_chrW.COPYv3.fasta > c_gasperettii_scaffolded_chrW.COPYv4.fasta

mv c_gasperettii_scaffolded_chrW.COPYv4.fasta c_gasperettii_scaffolded_chrW.FINAL.fasta
cp c_gasperettii_scaffolded_chrW.FINAL.fasta /media/queen/extradrive2/caenophidia_W_refugium/genomes/c_gasperettii
cd ../../../genomes/c_gasperettii/
mv c_gasperettii_scaffolded_chrW.FINAL.fasta c_gasperettii.scaffolded_chrW.fasta
```

Scaffolded Cerastes gasperettii chromosome W fasta is now called:

'c_gasperettii.scaffolded_chrW.fasta'


Moving onto RepeatMasker analysis on just the W chromosome for c_gasperettii

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker/
```

Make script for RepeatMasker shell script using nano and the code below.

'mask_repeats.c_gasperettii.chrW.sh'

Make script executable  

```
chmod +x mask_repeats.c_gasperettii.chrW.sh
```
Run the script

```
conda activate pixy
./mask_repeats.c_gasperettii.chrW.sh
```

Cerastes gasperettii Z chromosome

Z chromosome scaffold : CM101944.1 ( called simply "Z" in the fasta file )
Z chromosome assembly size: 135,322,495 # genome size acquired from NCBI assembly 

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker

mkdir c_gasperettii_chrZ
```
# Split apart Z chromosome scaffold from the rest of the genome 

# Make list with scaffold name 

```
cd c_gasperettii_chrZ 

nano  

Z

'c_gasperettii_chrZ.scaf.txt'

## Use python script to extract scaffold from fasta file

cd..

python scaffold_list_extractor.py ../../genomes/c_gasperettii/Cgasperettii_ncbi.fasta ./c_gasperettii_chrZ/c_gasperettii_chrZ.scaf.txt ./c_gasperettii_chrZ/c_gasperettii_chrZ.fasta

cd c_gasperettii_chrZ

```

Use samtools faidx to break up the Z chromosome into 5 pieces. The section bp are: 
1) 1-45107498
2) 45107499-90214996
3) 90214997-135322495

```
samtools faidx c_gasperettii_chrZ.fasta Z:1-45107498 -o c_gasperettii_chrZ_1.fasta 
samtools faidx c_gasperettii_chrZ.fasta Z:45107499-90214996 -o c_gasperettii_chrZ_2.fasta 
samtools faidx c_gasperettii_chrZ.fasta Z:90214997-135322495 -o c_gasperettii_chrZ_3.fasta
```

Combine fragments into one fasta
```
cat c_gasperettii_chrZ_1.fasta c_gasperettii_chrZ_2.fasta c_gasperettii_chrZ_3.fasta > c_gasperettii_scaffolded_chrZ.fasta
```

Rename new scaffold headers

```
sed 's/^>.*Z:1-45107498.*/>chrZ.scaffold.1/' c_gasperettii_scaffolded_chrZ.fasta > c_gasperettii_scaffolded_chrZ.COPYv2.fasta
sed 's/^>.*Z:45107499-90214996.*/>chrZ.scaffold.2/' c_gasperettii_scaffolded_chrZ.COPYv2.fasta > c_gasperettii_scaffolded_chrZ.COPYv3.fasta
sed 's/^>.*Z:90214997-135322495.*/>chrZ.scaffold.3/' c_gasperettii_scaffolded_chrZ.COPYv3.fasta > c_gasperettii_scaffolded_chrZ.COPYv4.fasta

mv c_gasperettii_scaffolded_chrZ.COPYv4.fasta c_gasperettii_scaffolded_chrZ.FINAL.fasta
cp c_gasperettii_scaffolded_chrZ.FINAL.fasta /media/queen/extradrive2/caenophidia_W_refugium/genomes/c_gasperettii
cd ../../../genomes/c_gasperettii/
mv c_gasperettii_scaffolded_chrZ.FINAL.fasta c_gasperettii.scaffolded_chrZ.fasta
```

Scaffolded Cerastes gasperettii chromosome Z fasta is now called:

'c_gasperettii.scaffolded_chrZ.fasta'


Moving onto RepeatMasker analysis on just the Z chromosome for c_gasperettii

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker/

```

Make script for RepeatMasker shell script using nano and the code below.

'mask_repeats.c_gasperettii.chrZ.sh'

Make script executable  

```
chmod +x mask_repeats.c_gasperettii.chrZ.sh
```
Run the script

```
conda activate pixy
./mask_repeats.c_gasperettii.chrZ.sh
```

Crotalus viridis Z chromosome

Z chromosome scaffold : scaffold-Z 
Z chromosome assembly size: 113,984,505 # genome size acquired from NCBI assembly 

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker

mkdir c_viridis_chrZ
```

Split apart Z chromosome scaffold from the rest of the genome 

Make list with scaffold name 

```
cd c_viridis_chrZ 

nano  

scaffold-Z

'c_viridis_chrZ.scaf.txt'

## Use python script to extract scaffold from fasta file

cd..

python scaffold_list_extractor.py ../../genomes/c_viridis/c_viridis_final.fasta ./c_viridis_chrZ/c_viridis_chrZ.scaf.txt ./c_viridis_chrZ/c_viridis_chrZ.fasta

cd c_viridis_chrZ

```

Use samtools faidx to break up the Z chromosome into 5 pieces. The section bp are: 
1) 1-37994835
2) 37994836-75989670
3) 75989671-113984505

```
samtools faidx c_viridis_chrZ.fasta scaffold-Z:1-37994835 -o c_viridis_chrZ_1.fasta 
samtools faidx c_viridis_chrZ.fasta scaffold-Z:37994836-75989670 -o c_viridis_chrZ_2.fasta 
samtools faidx c_viridis_chrZ.fasta scaffold-Z:75989671-113984505 -o c_viridis_chrZ_3.fasta

```

Combine fragments into one fasta
```
cat c_viridis_chrZ_1.fasta c_viridis_chrZ_2.fasta c_viridis_chrZ_3.fasta > c_viridis_scaffolded_chrZ.fasta
```

Rename new scaffold headers

```
sed 's/^>.*scaffold-Z:1-37994835.*/>chrZ.scaffold.1/' c_viridis_scaffolded_chrZ.fasta > c_viridis_scaffolded_chrZ.COPYv2.fasta
sed 's/^>.*scaffold-Z:37994836-75989670.*/>chrZ.scaffold.2/' c_viridis_scaffolded_chrZ.COPYv2.fasta > c_viridis_scaffolded_chrZ.COPYv3.fasta
sed 's/^>.*scaffold-Z:75989671-113984505.*/>chrZ.scaffold.3/' c_viridis_scaffolded_chrZ.COPYv3.fasta > c_viridis_scaffolded_chrZ.COPYv4.fasta

mv c_viridis_scaffolded_chrZ.COPYv4.fasta c_viridis_scaffolded_chrZ.FINAL.fasta
cp c_viridis_scaffolded_chrZ.FINAL.fasta /media/queen/extradrive2/caenophidia_W_refugium/genomes/c_viridis
cd ../../../genomes/c_viridis/
mv c_viridis_scaffolded_chrZ.FINAL.fasta c_viridis.scaffolded_chrZ.fasta
```

Scaffolded Crotalus viridis chromosome Z fasta is now called:

'c_viridis.scaffolded_chrZ.fasta'


Moving onto RepeatMasker analysis on just the Z chromosome for c_viridis

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker/

```

Make script for RepeatMasker shell script using nano and the code below.

'mask_repeats.c_viridis.chrZ.sh'

Make script executable  

```
chmod +x mask_repeats.c_viridis.chrZ.sh
```
Run the script

```
conda activate pixy
./mask_repeats.c_viridis.chrZ.sh
```

Crotalus adamanteus W chromosome

W chromosome scaffold : CM077935.1
W chromosome assembly size: 65,758,099 # genome size acquired from NCBI assembly 

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker

mkdir c_adamanteus_chrW
```

# Split apart W chromosome scaffold from the rest of the genome 
# Make list with scaffold name 

```
cd c_adamanteus_chrW 

nano  

CM077935.1

'c_adamanteus_chrW.scaf.txt'

## Use python script to extract scaffold from fasta file

cd..

python scaffold_list_extractor.py ../../genomes/c_adamanteus/GCA_039797435.1_Cadamanteus_3dDNAHiC_1.2_genomic.fasta ./c_adamanteus_chrW/c_adamanteus_chrW.scaf.txt ./c_adamanteus_chrW/c_adamanteus_chrW.fasta

cd c_adamanteus_chrW

```

Use samtools faidx to break up the Z chromosome into 5 pieces. The section bp are: 
1) 1-21919366
2) 21919367-43838732
3) 43838733-65758099

```
samtools faidx c_adamanteus_chrW.fasta CM077935.1:1-21919366 -o c_adamanteus_chrW_1.fasta 
samtools faidx c_adamanteus_chrW.fasta CM077935.1:21919367-43838732 -o c_adamanteus_chrW_2.fasta 
samtools faidx c_adamanteus_chrW.fasta CM077935.1:43838733-65758099 -o c_adamanteus_chrW_3.fasta
```

Combine fragments into one fasta
```

cat c_adamanteus_chrW_1.fasta c_adamanteus_chrW_2.fasta c_adamanteus_chrW_3.fasta > c_adamanteus_scaffolded_chrW.fasta
```

Rename new scaffold headers

```
sed 's/^>.*CM077935.1:1-21919366.*/>chrW.scaffold.1/' c_adamanteus_scaffolded_chrW.fasta > c_adamanteus_scaffolded_chrW.COPYv2.fasta
sed 's/^>.*CM077935.1:21919367-43838732.*/>chrW.scaffold.2/' c_adamanteus_scaffolded_chrW.COPYv2.fasta > c_adamanteus_scaffolded_chrW.COPYv3.fasta
sed 's/^>.*CM077935.1:43838733-65758099.*/>chrW.scaffold.3/' c_adamanteus_scaffolded_chrW.COPYv3.fasta > c_adamanteus_scaffolded_chrW.COPYv4.fasta

mv c_adamanteus_scaffolded_chrW.COPYv4.fasta c_adamanteus_scaffolded_chrW.FINAL.fasta
cp c_adamanteus_scaffolded_chrW.FINAL.fasta /media/queen/extradrive2/caenophidia_W_refugium/genomes/c_adamanteus
cd ../../../genomes/c_adamanteus/
mv c_adamanteus_scaffolded_chrW.FINAL.fasta c_adamanteus.scaffolded_chrW.fasta
```

Scaffolded Crotalus viridis chromosome Z fasta is now called:

'c_adamanteus.scaffolded_chrW.fasta'

Moving onto RepeatMasker analysis on just the Z chromosome for c_adamanteus

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker/
```

Make script for RepeatMasker shell script using nano and the code below.

'mask_repeats.c_adamanteus.chrW.sh'

Make script executable  

```
chmod +x mask_repeats.c_adamanteus.chrW.sh
```
Run the script

```
conda activate pixy
./mask_repeats.c_adamanteus.chrW.sh
```

Crotalus adamanteus Z chromosome

Z chromosome scaffold : CM077936.1
Z chromosome assembly size: 145,581,062 # genome size acquired from NCBI assembly 

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker

mkdir c_adamanteus_chrZ

```

# Split apart Z chromosome scaffold from the rest of the genome 

# Make list with scaffold name 

```
cd c_adamanteus_chrZ 

nano  

CM077936.1

'c_adamanteus_chrZ.scaf.txt'

## Use python script to extract scaffold from fasta file

cd..

python scaffold_list_extractor.py ../../genomes/c_adamanteus/GCA_039797435.1_Cadamanteus_3dDNAHiC_1.2_genomic.fasta ./c_adamanteus_chrZ/c_adamanteus_chrZ.scaf.txt ./c_adamanteus_chrZ/c_adamanteus_chrZ.fasta

cd c_adamanteus_chrZ

```

Use samtools faidx to break up the Z chromosome into 5 pieces. The section bp are: 
1) 1-48527020
2) 48527021-97054041
3) 97054042-145581062

```
samtools faidx c_adamanteus_chrZ.fasta CM077936.1:1-48527020 -o c_adamanteus_chrZ_1.fasta 

samtools faidx c_adamanteus_chrZ.fasta CM077936.1:48527021-97054041 -o c_adamanteus_chrZ_2.fasta 

samtools faidx c_adamanteus_chrZ.fasta CM077936.1:97054042-145581062 -o c_adamanteus_chrZ_3.fasta

```

Combine fragments into one fasta
```

cat c_adamanteus_chrZ_1.fasta c_adamanteus_chrZ_2.fasta c_adamanteus_chrZ_3.fasta > c_adamanteus_scaffolded_chrZ.fasta
```

Rename new scaffold headers

```
sed 's/^>.*CM077936.1:1-48527020.*/>chrZ.scaffold.1/' c_adamanteus_scaffolded_chrZ.fasta > c_adamanteus_scaffolded_chrZ.COPYv2.fasta
sed 's/^>.*CM077936.1:48527021-97054041.*/>chrZ.scaffold.2/' c_adamanteus_scaffolded_chrZ.COPYv2.fasta > c_adamanteus_scaffolded_chrZ.COPYv3.fasta
sed 's/^>.*CM077936.1:97054042-145581062.*/>chrZ.scaffold.3/' c_adamanteus_scaffolded_chrZ.COPYv3.fasta > c_adamanteus_scaffolded_chrZ.COPYv4.fasta

mv c_adamanteus_scaffolded_chrZ.COPYv4.fasta c_adamanteus_scaffolded_chrZ.FINAL.fasta
cp c_adamanteus_scaffolded_chrZ.FINAL.fasta /media/queen/extradrive2/caenophidia_W_refugium/genomes/c_adamanteus
cd ../../../genomes/c_adamanteus/
mv c_adamanteus_scaffolded_chrZ.FINAL.fasta c_adamanteus.scaffolded_chrZ.fasta
```

Scaffolded Crotalus viridis chromosome Z fasta is now called:

'c_adamanteus.scaffolded_chrZ.fasta'


Moving onto RepeatMasker analysis on just the Z chromosome for c_adamanteus

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker/

```

Make script for RepeatMasker shell script using nano and the code below.

'mask_repeats.c_adamanteus.chrZ.sh'

Make script executable  

```
chmod +x mask_repeats.c_adamanteus.chrZ.sh
```
Run the script

```
conda activate pixy
./mask_repeats.c_adamanteus.chrZ.sh
```

Crotalus horridus Z chromosome

Z chromosome scaffold : JBNQXW010000058.1
Z chromosome assembly size: 132,117,424 # genome size acquired from 'c_horridus.fmnorm.chrZ.txt' 

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker

mkdir c_horridus_chrZ

```

Split apart Z chromosome scaffold from the rest of the genome 

Make list with scaffold name 

```
cd c_horridus_chrZ 

nano  

JBNQXW010000058.1

'c_horridus_chrZ.scaf.txt'

## Use python script to extract scaffold from fasta file

cd..

python scaffold_list_extractor.py ../../genomes/c_horridus/c_horridus_refined.final.fasta ./c_horridus_chrZ/c_horridus_chrZ.scaf.txt ./c_horridus_chrZ/c_horridus_chrZ.fasta

cd c_horridus_chrZ

```

Use samtools faidx to break up the Z chromosome into 5 pieces. The section bp are: 
1) 1-44039141
2) 44039141-88078282
3) 88078282-132117424

```
samtools faidx c_horridus_chrZ.fasta JBNQXW010000058.1:1-44039141 -o c_horridus_chrZ_1.fasta 
samtools faidx c_horridus_chrZ.fasta JBNQXW010000058.1:44039141-88078282 -o c_horridus_chrZ_2.fasta 
samtools faidx c_horridus_chrZ.fasta JBNQXW010000058.1:88078282-132117424 -o c_horridus_chrZ_3.fasta
```

Combine fragments into one fasta
```

cat c_horridus_chrZ_1.fasta c_horridus_chrZ_2.fasta c_horridus_chrZ_3.fasta > c_horridus_scaffolded_chrZ.fasta
```

Rename new scaffold headers

```
sed 's/^>.*JBNQXW010000058.1:1-44039141.*/>chrZ.scaffold.1/' c_horridus_scaffolded_chrZ.fasta > c_horridus_scaffolded_chrZ.COPYv2.fasta
sed 's/^>.*JBNQXW010000058.1:44039141-88078282.*/>chrZ.scaffold.2/' c_horridus_scaffolded_chrZ.COPYv2.fasta > c_horridus_scaffolded_chrZ.COPYv3.fasta
sed 's/^>.*JBNQXW010000058.1:88078282-132117424.*/>chrZ.scaffold.3/' c_horridus_scaffolded_chrZ.COPYv3.fasta > c_horridus_scaffolded_chrZ.COPYv4.fasta

mv c_horridus_scaffolded_chrZ.COPYv4.fasta c_horridus_scaffolded_chrZ.FINAL.fasta
cp c_horridus_scaffolded_chrZ.FINAL.fasta /media/queen/extradrive2/caenophidia_W_refugium/genomes/c_horridus
cd ../../../genomes/c_horridus/
mv c_horridus_scaffolded_chrZ.FINAL.fasta c_horridus.scaffolded_chrZ.fasta
```

Scaffolded Crotalus horridus chromosome Z fasta is now called:

'c_horridus.scaffolded_chrZ.fasta'


Moving onto RepeatMasker analysis on just the Z chromosome for c_horridus

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker/

```

Make script for RepeatMasker shell script using nano and the code below.

'mask_repeats.c_horridus.chrZ.sh'

# make script executable  

```
chmod +x mask_repeats.c_horridus.chrZ.sh
```
# run the script

```
conda activate pixy
./mask_repeats.c_horridus.chrZ.sh
```

Crotalus horridus W chromosome

W chromosome scaffold : JBNQXW010000007.1.chrW
W chromosome assembly size: 66,779,427 # genome size acquired from 'horridus_chromosome_ID.md' 

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker

mkdir c_horridus_chrW

```

Split apart W chromosome scaffold from the rest of the genome 

Make list with scaffold name 

```
cd c_horridus_chrW 

nano  

JBNQXW010000007.1.chrW

'c_horridus_chrW.scaf.txt'

## Use python script to extract scaffold from fasta file

cd..

python scaffold_list_extractor.py ../../genomes/c_horridus/c_horridus_refined.final.fasta ./c_horridus_chrW/c_horridus_chrW.scaf.txt ./c_horridus_chrW/c_horridus_chrW.fasta

cd c_horridus_chrW

```

Use samtools faidx to break up the W chromosome into 5 pieces. The section bp are: 
1) 1-22259809
2) 22259810-44519618
3) 44519619-66779427

```
samtools faidx c_horridus_chrW.fasta JBNQXW010000007.1.chrW:1-22259809 -o c_horridus_chrW_1.fasta 
samtools faidx c_horridus_chrW.fasta JBNQXW010000007.1.chrW:22259810-44519618 -o c_horridus_chrW_2.fasta 
samtools faidx c_horridus_chrW.fasta JBNQXW010000007.1.chrW:44519619-66779427 -o c_horridus_chrW_3.fasta

```

Combine fragments into one fasta
```
cat c_horridus_chrW_1.fasta c_horridus_chrW_2.fasta c_horridus_chrW_3.fasta > c_horridus_scaffolded_chrW.fasta
```

Rename new scaffold headers

```
sed 's/^>.*JBNQXW010000007.1.chrW:1-22259809.*/>chrW.scaffold.1/' c_horridus_scaffolded_chrW.fasta > c_horridus_scaffolded_chrW.COPYv2.fasta
sed 's/^>.*JBNQXW010000007.1.chrW:22259810-44519618.*/>chrW.scaffold.2/' c_horridus_scaffolded_chrW.COPYv2.fasta > c_horridus_scaffolded_chrW.COPYv3.fasta
sed 's/^>.*JBNQXW010000007.1.chrW:44519619-66779427.*/>chrW.scaffold.3/' c_horridus_scaffolded_chrW.COPYv3.fasta > c_horridus_scaffolded_chrW.COPYv4.fasta

mv c_horridus_scaffolded_chrW.COPYv4.fasta c_horridus_scaffolded_chrW.FINAL.fasta
cp c_horridus_scaffolded_chrW.FINAL.fasta /media/queen/extradrive2/caenophidia_W_refugium/genomes/c_horridus
cd ../../../genomes/c_horridus/
mv c_horridus_scaffolded_chrW.FINAL.fasta c_horridus.scaffolded_chrW.fasta
```

Scaffolded Crotalus horridus chromosome Z fasta is now called:

'c_horridus.scaffolded_chrW.fasta'


Moving onto RepeatMasker analysis on just the W chromosome for c_horridus

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker/

```

Make script for RepeatMasker shell script using nano and the code below.

'mask_repeats.c_horridus.chrW.sh'

Make script executable  

```
chmod +x mask_repeats.c_horridus.chrW.sh
```
Run the script

```
conda activate pixy
./mask_repeats.c_horridus.chrW.sh
```

Crotalus viridis
The W is made of many scaffolds, however, output from the whole genome repeatmasker run was weird. I'm going to play around to see if running it by itself makes it better. 

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker

mkdir c_viridis_chrW
```

Make list with scaffold name 

```
cd c_viridis_chrW 

nano  

# Use scaffold list from ./chromosome_reapeat_identification/scaffold_lists

'c_viridis_chrW.scaf.txt'

## Use python script to extract scaffold from fasta file

cd..

python scaffold_list_extractor.py ../../genomes/c_viridis/c_viridis_final.fasta ./c_viridis_chrW/c_viridis_chrW.scaf.txt ./c_viridis_chrW/c_viridis_chrW.fasta

cd c_viridis_chrW

cp c_viridis_chrW.fasta /media/queen/extradrive2/caenophidia_W_refugium/genomes/c_viridis
```

Crotalus viridis chromosome W fasta is now called:

'c_viridis_chrW.fasta'


Moving onto RepeatMasker analysis on just the W chromosome for c_viridis

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker/

```

Make script for RepeatMasker shell script using nano and the code below.

'mask_repeats.c_viridis.chrW.sh'

Make script executable  

```
chmod +x mask_repeats.c_viridis.chrW.sh
```
Run the script

```
conda activate pixy

./mask_repeats.c_viridis.chrW.sh
```


Thamnophis elegans
The W is made of many scaffolds, however, output from the whole genome repeatmasker run was weird. I'm going to play around to see if running it by itself makes it better. 

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker
mkdir t_elegans_chrW
```

Make list with scaffold name 

```
cd t_elegans_chrW 

nano  

# Use scaffold list from ./chromosome_reapeat_identification/scaffold_lists

't_elegans_chrW.scaf.txt'

## Use python script to extract scaffold from fasta file

cd..

python scaffold_list_extractor.py ../../genomes/t_elegans/t_elegans.final.fasta ./t_elegans_chrW/t_elegans_chrW.scaf.txt ./t_elegans_chrW/t_elegans_chrW.fasta

cd t_elegans_chrW

cp t_elegans_chrW.fasta /media/queen/extradrive2/caenophidia_W_refugium/genomes/t_elegans


```

Thamnophis elegans chromosome W fasta is now called:

't_elegans_chrW.fasta'


Moving onto RepeatMasker analysis on just the W chromosome for t_elegans

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker/
```

Make script for RepeatMasker shell script using nano and the code below.

'mask_repeats.t_elegans.chrW.sh'

Make script executable  

```
chmod +x mask_repeats.t_elegans.chrW.sh
```
Run the script
```
conda activate pixy
./mask_repeats.t_elegans.chrW.sh
```


Naja naja
The W is made of many scaffolds, however, output from the whole genome repeatmasker run was weird. I'm going to play around to see if running it by itself makes it better. 

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker
mkdir n_naja_chrW
```

Make list with scaffold name 

```
cd n_naja_chrW 

nano  

# Use scaffold list from ./chromosome_reapeat_identification/scaffold_lists

'n_naja_chrW.scaf.txt'

## Use python script to extract scaffold from fasta file

cd..

python scaffold_list_extractor.py ../../genomes/n_naja/n_naja.final.fasta ./n_naja_chrW/n_naja_chrW.scaf.txt ./n_naja_chrW/n_naja_chrW.fasta

cd n_naja_chrW

cp n_naja_chrW.fasta /media/queen/extradrive2/caenophidia_W_refugium/genomes/n_naja


```

Naja naja chromosome W fasta is now called:

'n_naja_chrW.fasta'


Moving onto RepeatMasker analysis on just the W chromosome for n_naja

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker/
```

Make script for RepeatMasker shell script using nano and the code below.

'mask_repeats.n_naja.chrW.sh'

Make script executable  

```
chmod +x mask_repeats.n_naja.chrW.sh
```
Run the script

```
conda activate pixy
./mask_repeats.n_naja.chrW.sh
```

Deinagkistrodon acutus
The W is made of many scaffolds, however, output from the whole genome repeatmasker run was weird. 
I'm going to play around to see if running it by itself makes it better. 

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker

mkdir d_acutus_chrW
```
Make list with scaffold name 

```
cd d_acutus_chrW 

nano  

# Use scaffold list from ./chromosome_reapeat_identification/scaffold_lists

'd_acutus_chrW.scaf.txt'

## Use python script to extract scaffold from fasta file

cd..

python scaffold_list_extractor.py ../../genomes/d_acutus/Deinagkistrodon_acutus.fasta ./d_acutus_chrW/d_acutus_chrW.scaf.txt ./d_acutus_chrW/d_acutus_chrW.fasta

cd d_acutus_chrW

cp d_acutus_chrW.fasta /media/queen/extradrive2/caenophidia_W_refugium/genomes/d_acutus
```

Deinagkistrodon acutus chromosome W fasta is now called:

'd_acutus_chrW.fasta'


Moving onto RepeatMasker analysis on just the W chromosome for d_acutus

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker/

```

Make script for RepeatMasker shell script using nano and the code below.

'mask_repeats.d_acutus.chrW.sh'

Make script executable  

```
chmod +x mask_repeats.d_acutus.chrW.sh
```
Run the script

```
conda activate pixy
./mask_repeats.d_acutus.chrW.sh
```


Deinagkistrodon acutus
The Z is made of many scaffolds, however, output from the whole genome repeatmasker run was weird. I'm going to play around to see if running it by itself makes it better. 

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker
mkdir d_acutus_chrZ

```

Make list with scaffold name 

```
cd d_acutus_chrZ 

nano  

# Use scaffold list from ./chromosome_reapeat_identification/scaffold_lists

'd_acutus_chrZ.scaf.txt'

## Use python script to extract scaffold from fasta file

cd..

python scaffold_list_extractor.py ../../genomes/d_acutus/Deinagkistrodon_acutus.fasta ./d_acutus_chrZ/d_acutus_chrZ.scaf.txt ./d_acutus_chrZ/d_acutus_chrZ.fasta

cd d_acutus_chrZ

cp d_acutus_chrZ.fasta /media/queen/extradrive2/caenophidia_W_refugium/genomes/d_acutus


```

Deinagkistrodon acutus chromosome W fasta is now called:

'd_acutus_chrZ.fasta'


## Moving onto RepeatMasker analysis on just the W chromosome for d_acutus

```
cd /media/queen/extradrive2/caenophidia_W_refugium/analysis/repeatmasker/

```

Make script for RepeatMasker shell script using nano and the code below.

'mask_repeats.d_acutus.chrZ.sh'

Make script executable  

```
chmod +x mask_repeats.d_acutus.chrZ.sh
```
Run the script

```
conda activate pixy
./mask_repeats.d_acutus.chrZ.sh
```
