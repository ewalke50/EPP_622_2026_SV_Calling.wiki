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
