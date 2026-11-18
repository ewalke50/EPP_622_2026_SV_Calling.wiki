# Lab Notebook Wiki — Emily Walker

Name: - Emily Walker 

Server: - isaac.utk.edu

Repository URL: - https://github.com/ewalke50/EPP_622_2026_SV_Calling/wiki/Test_3

## Setup

Create directory structure and copy necessary files.

(Note: I used both samples (AppSpring2 and CherBrave3) and re-ran trimming later on)

```bash
# in my class directory (/lustre/isaac24/proj/UTK0505/ewalke50), make directories for Test 3 and subdirectories for file organization
mkdir Test_3
cd Test_3
mkdir raw_data
mkdir reference_genome
mkdir 01_fastplong
mkdir 02_minimap2
mkdir 03_cutesv

# copy reference genome and working files to main directory (Test_3)
cd raw_data
cp /lustre/isaac24/proj/UTK0505/module3_data/AppSpring2.fq.gz .
cp /lustre/isaac24/proj/UTK0505/module3_data/CherBrave3.fq.gz .
cd ../reference_genome
cp /lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.fasta .
cd ..

# activate conda environment (svs) from class
conda activate svs
```

## Step 1: QC and Trimming (fastplong)

### Commands

Running fastplong to trim for quality, remove adapters, and generate QC stats with a single command, using the same parameters as the in-class lab.

```
cd 01_fastplong
nano fastplong.sh
sbatch fastplong.sh

```
fastplong.sh slurm script:

```bash
#!/bin/bash
#SBATCH --job-name fastplong
#SBATCH --nodes=1
#SBATCH --cpus-per-task=10
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=ewalke50@vols.utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Set shortcut for base directory
BASE_DIR="/lustre/isaac24/proj/UTK0505/ewalke50/Test_3"

# Run fastplong on each of two sequence sets
fastplong \
  --in $BASE_DIR/raw_data/AppSpring2.fq.gz \
  --out $BASE_DIR/01_fastplong/AppSpring2.trimmed.fq.gz \
  --html $BASE_DIR/01_fastplong/AppSpring2.trimmed.html \
  --thread 10
fastplong \
  --in $BASE_DIR/raw_data/CherBrave3.fq.gz \
  --out $BASE_DIR/01_fastplong/CherBrave3.trimmed.fq.gz \
  --html $BASE_DIR/01_fastplong/CherBrave3.trimmed.html \
  --thread 10
```
## Step 2: Read Mapping (minimap2)

### Commands

Using samtools and minimap2 to index whole-genome reference, followed by minimap2 to map trimmed long reads to the full reference genome. Samtools stats and coverage generate stats for quality checking. 

```
cd 02_minimap2
nano minimap2.sh
sbatch minimap2.sh

```
minimap2.sh slurm script:

```bash
#!/bin/bash
#SBATCH --job-name minimap2
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=08:00:00
#SBATCH --mem=60G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=ewalke50@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Base directory shortcut
BASE_DIR="/lustre/isaac24/proj/UTK0505/ewalke50/Test_3"

# Index reference
samtools faidx $BASE_DIR/reference_genome/AppSpring_1.0.0_Hap1.Chr.fasta
minimap2 -d $BASE_DIR/reference_genome/AppSpring_1.0.0_Hap1.Chr.mmi $BASE_DIR/reference_genome/AppSpring_1.0.0_Hap1.Chr.fasta

# Run minimap2 on two sequence sets
for FASTQ in $BASE_DIR/01_fastplong/*trimmed.fq.gz
do

  # The */ matches any text ending with a forward slash.
  SAMPLE="${FASTQ##*/}"
  # second, remove trimmed.fq.gz from the file name
  SAMPLE="${SAMPLE%.trimmed.fq.gz}"

  # minimap2 memory is based on index size; samtools is memory per thread

  minimap2 \
  -a -x map-hifi \
  -t 7 \
  $BASE_DIR/reference_genome/AppSpring_1.0.0_Hap1.Chr.fasta \
  $FASTQ \
  | samtools sort -@ 7 -m 6G -O BAM \
  -o $SAMPLE.bam

  samtools index $SAMPLE.bam
  samtools stats $SAMPLE.bam > $SAMPLE.stats.txt
  samtools coverage $SAMPLE.bam > $SAMPLE.coverage.txt
done
```
### Results - CherBrave3

.bam stats report path:

'/lustre/isaac24/proj/UTK0505/ewalke50/Test_3/02_minimap2/CherBrave3.stats.txt'
'/lustre/isaac24/proj/UTK0505/ewalke50/Test_3/02_minimap2/CherBrave3.coverage.txt'

| BAM Stats | Chrom-9 only | Full ref |
| --- | --- | --- |
| Total reads| 2172689 | 2172689 |
| Reads mapped| 1947086 (89.6%) | 2170659 (99.9%) |
| Reads unmapped | 225603 (10.4%) | 2030 (0.1%) |
| MAPQ = 0 reads | 10973 | 2101 |
| Non-primary alignments | 6204293 | 1255712 |
| Supplementary alignments | 4331364 | 734111 |
| Bases mapped (cigar) | 17.98bil | 32.05bil |
| Mismatches | 2.22bil | 1.58bil |
| Error rate | 12.354% | 4.922% |

## Step 3: Structural Variant Calling (cutesv)

### Commands

Using cutesv to call structural variants on the .bam files. Generate .vcf stats with SURVIVOR.

```
cd 03_cutesv
nano cutesv.sh
sbatch cutesv.sh

# generating whole vcf stats
SURVIVOR stats AppSpring2.vcf -1 -1 -1 AppSpring2.vcf.stats.txt
SURVIVOR stats CherBrave3.vcf -1 -1 -1 CherBrave3.vcf.stats.txt

# subset chromosome 9 for CherBrave3: 
# compress and index first
bgzip -c CherBrave3.vcf > CherBrave3.vcf.gz
bcftools index CherBrave3.vcf.gz

# subset
bcftools view -r AppSpring_1.0.0_Hap1_Chr09 CherBrave3.vcf.gz -Ov -o CherBrave3_chr09.vcf

# generate stats for subset
SURVIVOR stats CherBrave3_chr09.vcf -1 -1 -1 CherBrave3_chr09.vcf.stats.txt
```
cutesv.sh slurm script:

```bash
#!/bin/bash
#SBATCH --job-name cutesv
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=12:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=ewalke50@vols.utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Set base directory
BASE_DIR="/lustre/isaac24/proj/UTK0505/ewalke50/Test_3"

# Run cutesv on two sequence sets
for BAM in $BASE_DIR/02_minimap2/*bam
do
 # The */ matches any text ending with a forward slash.
  SAMPLE="${BAM##*/}"
  # second, remove .bam from the file name
  SAMPLE="${SAMPLE%.bam}"

  # We need a working directory, separate for each sample, for cutesv
  mkdir -p ${SAMPLE}_workdir

  cuteSV \
  $BAM \
  $BASE_DIR/reference_genome/AppSpring_1.0.0_Hap1.Chr.fasta \
  $SAMPLE.vcf \
  ${SAMPLE}_workdir \
  --max_cluster_bias_INS 1000 \
  --diff_ratio_merging_INS 0.9 \
  --max_cluster_bias_DEL 1000 \
  --diff_ratio_merging_DEL 0.5 \
  --genotype \
  --threads 8

done
```
### Results - CherBrave3

.vcf stats report path: 

'/lustre/isaac24/proj/UTK0505/ewalke50/Test_3/03_cutesv/CherBrave3.vcf.stats.txt'
'/lustre/isaac24/proj/UTK0505/ewalke50/Test_3/03_cutesv/CherBrave3_chr09.vcf.stats.txt'

.vcf stats - mapped to chromosome 9 only
| Length | Del | Dup | Inv | Ins | Tra | Unk | Total |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0-50bp | 3,892 | 0 | 3 | 3,836 | 0 | 0 | 7,731 |
| 50-100bp | 3,110 | 0 | 4 | 3,030 | 0 | 0 | 6,144 |
| 100bp-1kb | 5,529 | 104 | 57 | 4,115 | 0 | 0 | 9,805 |
| 1-10kb | 2,411 | 338 | 73 | 2,712 | 0 | 0 | 5,534 |
| 10kb+ | 666 | 87 | 67 | 61 | 0 | 0 | 881 |
| Total | 15,608 | 529 | 204 | 13,754 | 0 | 0 | 30,125 |

.vcf stats - mapped to whole referene
| Length | Del | Dup | Inv | Ins | Tra | Unk | Total |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0-50bp | 14,986 | 0 | 0 | 12,933 | 2,828 | 0 | 30,747 |
| 50-100bp | 9,232 | 0 | 0 | 8,181 | 0 | 0 | 17,413 |
| 100bp-1kb | 9,570 | 8 | 103 | 8,405 | 0 | 0 | 18,086 |
| 1-10kb | 5,589 | 79 | 97 | 3,731 | 0 | 0 | 9,496 |
| 10kb+ | 1,779 | 87 | 134 | 144 | 0 | 0 | 2,144 |
| Total | 41,156 | 174 | 334 | 33,394 | 2,828 | 0 | 77,886 | 

.vcf stats - mapped to whole reference, subset chromosome 9
| Length | Del | Dup | Inv | Ins | Tra | Unk | Total |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0-50bp | 1,217 | 0 | 0 | 1,009 | 84 | 0 | 2,310 |
| 50-100bp | 715 | 0 | 0 | 630 | 0 | 0 | 1,345 |
| 100bp-1kb | 779 | 1 | 5 | 636 | 0 | 0 | 1,421 |
| 1-10kb | 489 | 6 | 7 | 283 | 0 | 0 | 785 |
| 10kb+ | 149 | 6 | 7 | 15 | 0 | 0 | 177 |
| Total | 3,349 | 13 | 19 | 2,573 | 84 | 0 | 6,038 | 

## Reflection

### Compare your minimap2 mapping stats from the lab (chromosome 9 only) against the whole-genome run. Which stats are red flags now that you have something to compare them to? Cite the actual numbers.
Looking at the minimap stats, there are several immediate red flags from the chromosome 9 only run. First, almost 90% of the reads mapped to this single chromosome. It should be much lower if these reads were aligned accurately. This seems indicative of the aligner forcing reads that do not belong, causing a lot of soft clipping where only short portions of reads actually align. The non-primary and supplementary alignments are also red flags for a similar reason. In the chrom-9 only run, there are 6,204,293 non-primary alignments compared to 1,255,712 in the whole-genome run. In the chrom-9 only run, there are 4,331,364 compared to 734,111 in the whole-genome run. This vast reduction of both non-primary and supplementary alignments reflects improved accuracy in the aligner when it has access to the full reference and does not attempt to force alignment where the reads don't belong. The supplementary alignments are especially telling because they are nearly 6X higher in the chrom-9 only run and show where many reads have been split apart to try and force alignment. The error rate also drops significantly in the whole-genome run (4.9%) vs the chrom-9 only run (12.4%), which also shows a considerable accuracy improvement. 

### How many SV calls on chromosome 9 did we get in lab, and how many do you get on chromosome 9 when you map to the whole genome? Break the comparison down by SV type. How do you interpret the change?
In the lab, we called a total of 30,125 SVs on chromosome 9. After mapping to the whole reference genome, I called only 6,038 SVs in chromosome 9 (as a subset of the whole SV call). Duplications and inversions reduced from hundreds (529 and 204 respectively) to less than 20 (13 and 19 respectively) when mapped to the whole genome. Deletions and Insertions reduced by approximately 5X in the whole-genome run. The size distribution of indels also changes considerably in the whole-genome run, becoming more skewed to short (0-50bp) fragments as we would expect. These results together indicate a large number of false SV calls from the chrom-9 only run as a result of the reads forced into incorrect positions as discussed earlier. Translocations are the only SVs to increase in number in the whole-genome run (84 vs 0), which makes sense because it is only possible to detect translocations across chromosomes when including multiple chromosomes in the alignment. It is also worth zooming out to the level of the whole genome, as another interesting result is that the total number of duplications called in the chrom-9 only run also drops considerably in the whole-genome run across all chromosomes. This may be due to genes appearing multiple times across the genome and all being piled up in one spot when aligning to the restricted chrom-9 reference.

### This result is surprising. We normally map long reads to a complete reference, but can you think of a situation where you would only have a partial reference? Would this level of mismapping lead you to an incorrect conclusion in that situation? There is no single right answer — give a well-reasoned perspective.
I was genuinely surprised to see how poorly the aligner performed with the restricted reference. I can imagine a situation where a non-model organism does not have a full reference genome available for several reasons. If the genome has a large amount of repetitive elements, it may be very difficult to fully assemble. Additionally, researchers working with budget limits may use targeted sequencing of certain genes or regions of the genome, precluding assembly of a full reference. In these cases, it is certainly possible that high levels of mismapping could lead to incorrect conclusions (perhaps less likely for targeted sequencing data, since you would presumably only be re-sequencing the same regions). It's not always fully possible to avoid issues like this, but a helpful check might be to try also aligning reads to the most closely related organism that does a complete, high-quality reference genome. Comparing those results to results from a restricted-reference alignment would illuminate issues with the aligner and maybe inform changes to aligner settings to try and achieve a more biologically accurate alignment. 
