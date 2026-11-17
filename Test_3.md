# Lab Notebook Wiki — Emily Walker

Name: - Emily Walker 

Server: - isaac.utk.edu

Repository URL: - 

## Setup

Create directory structure and copy necessary files.

(Note: I used both samples (AppSpring2 and CherBrave3) and re-ran trimming later on)

```bash
# in my class directory (/lustre/isaac24/proj/UTK0505/ewalke50), make directories for Test 3 and subdirectories for file organization
# copy reference genome and working files to main directory (Test_3)
mkdir Test_3
cd Test_3
mkdir raw_data
cd raw_data
cp /lustre/isaac24/proj/UTK0505/module3_data/AppSpring2.fq.gz .
cp /lustre/isaac24/proj/UTK0505/module3_data/CherBrave3.fq.gz .
cd ../
mkdir reference_genome
cd reference_genome
cp /lustre/isaac24/proj/UTK0505/module3_data/reference_genome/AppSpring_1.0.0_Hap1.Chr.fasta .
cd ../
mkdir 01_fastplong
mkdir 02_minimap 2
mkdir 03_cutesv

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
### Results - CherBrave 3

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

Using samtools and minimap2 to index whole-genome reference, followed by minimap2 to map trimmed long reads to the full reference genome. Samtools stats and coverage generate stats for quality checking. 