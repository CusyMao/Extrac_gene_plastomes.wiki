# Clean and process data reading

```bash  
libs_path="path/to/libraries/directories"  
fastq_output="path/to/fastq/output"  
threads=  

trimmomatic PE -threads 4 -phred33 $reads1 $reads2 $reads1_paired $reads1_unpaired.fastq.gz $reads2_paired $reads2_unpaired SLIDINGWINDOW:50:33 MINLEN:151  
```
# Genome profiling

```bash 
libs_path="path/to/libraries/directories"  
fastq_output="path/to/fastq/output"  
threads=2
kat hist -t 2 -o Kat_hist $reads*_paired
kat plot spectra-hist -x 600 -o kat_hist.png kat_hist
kat gcp -t 2 -o kat_gcp $reads*_paired 
kat plot density -x 80 -t name kat_gcp.mx -o $reads*_paired
# Upload histogram to GenomeScope, kmer 21, ploidy 2, coverage limit 10000
```
## Summay of _Opuntia basilaris_

### K-mer frequency spectra statistics

- **K-mer size used**: `k = 27`
- **Number of peaks detected**: `4`
- **Global minimum**: Frequency = `8×` (16,849,983 k-mers)
- **Global maximum**: Frequency = `15×` (19,747,871 k-mers)
- **Mean k-mer frequency**: `29×`
---

| Index | Left Bound | Mean | Right Bound | StdDev | Max       | Volume      | Description   |
|-------|------------|------|-------------|--------|-----------|-------------|---------------|
| 1     | 3.9        | 15   | 26.1        | 5.55   | 15,736,002| 218,318,173 | 1× coverage   |
| 2     | 9.48       | 30   | 50.52       | 10.26  | 14,379,968| 369,221,563 | 2× coverage   |
| 3     | 12.99      | 44.28| 75.58       | 15.65  | 2,830,221 | 110,776,463 | 3× coverage   |
| 4     | 10.65      | 75   | 139.35      | 32.17  | 326,977   | 26,119,338  | 5× coverage   |

---
### Genome Size Estimation

- **Assumed homozygous peak**: `14×`
- **Homozygous peak index**: `1`
- **Estimated genome size**: **1,393.57 Mbp**
---

### GC distribution statistics

- **Mean GC content**: `39.80%`
---

### GC Peak Statistics Table

| Index | Left Bound | Mean | Right Bound | StdDev | Max        | Volume       | Description |
|-------|------------|------|-------------|--------|------------|--------------|-------------|
| 1     | 3.65       | 10.67| 17.69       | 3.51   | 563,859,565| 4,959,208,522| Main peak   |
---


## Summay of _Opuntia pubescens_

### K-mer frequency spectra statistics

- **K-mer size used**: `k = 27`
- **Number of peaks detected**: `6`
- **Global minimum**: Frequency = `4×` (17,081,731 k-mers)
- **Global maximum**: Frequency = `10×` (33,276,152 k-mers)
- **Mean k-mer frequency**: `27×`
---

| Index | Left Bound | Mean | Right Bound | StdDev | Max       | Volume      | Description |
|-------|------------|------|-------------|--------|-----------|-------------|-------------|
| 1     | 2.47       | 5.74 | 9.02        | 1.64   | 10,209,125| 41,874,225  | ½× coverage |
| 2     | 3.59       | 10.56| 17.53       | 3.49   | 28,225,198| 246,441,800 | 1× coverage |
| 3     | 5.79       | 18   | 30.21       | 6.10   | 7,686,113 | 117,472,261 | 2× coverage |
| 4     | 10.70      | 31.85| 53.00       | 10.57  | 1,709,576 | 45,256,738  | 3× coverage |
| 5     | 11.73      | 39.88| 68.02       | 14.07  | 10,433,299| 367,270,625 | 4× coverage |
| 6     | 14.34      | 48.22| 82.09       | 16.94  | 1,825,846 | 77,351,637  | 5× coverage |
---
### Genome Size Estimation

- **Assumed homozygous peak**: `10×`
- **Homozygous peak index**: `2`
- **Estimated genome size**: **2,493.93 Mbp**  
- **Estimated heterozygosity rate**: **0.06%**
---

### GC distribution statistics

- **Mean GC content**: `40.53%`
---

### GC Peak Statistics Table

| Index | Left Bound | Mean | Right Bound | StdDev | Max        | Volume       | Description |
|-------|------------|------|-------------|--------|------------|--------------|-------------|
| 1     | 3.52       | 10.58| 17.65       | 3.53   | 186,613,536| 1,651,673,558| Main peak   |
---
## Summay of _Opuntia ficus-indica_

### K-mer frequency spectra statistics

- **K-mer size used**: `k = 21`
- **Number of peaks detected**: `1`
- **Global minimum**: Frequency = `255×` (21,698 k-mers)
- **Global maximum**: Frequency = `256×` (21,852 k-mers)
- **Mean k-mer frequency**: `256×`
---
### Peak Statistics Table

| Index | Left Bound | Mean | Right Bound | StdDev  | Max   | Volume   | Description |
|-------|------------|------|-------------|---------|--------|----------|-------------|
| 1     | 1.98       | 256  | 510.02      | 127.01  | 8,804  | 2,664,913| 1× coverage |
---
### Genome Size Estimation

- **Assumed homozygous peak**: `256×`
- **Homozygous peak index**: `1`
- **Estimated genome size**: **2.66 Mbp**


### GC Distribution Overview

- **Mean GC content**: `37.45%`
---

### Peak Statistics Table

| Index | Left Bound | Mean | Right Bound | StdDev | Max        | Volume       | Description |
|-------|------------|------|-------------|--------|------------|--------------|-------------|
| 1     | 4.00       | 10.17| 16.33       | 3.08   | 218,455,376| 1,687,609,852| Main peak   |
---

# chloroplast genome assembly

```bash 
get_organelle_from_reads.py -1 reads2_paired -2 reads2_paired -o output_specie -R 20 -k 21,45,65,85,105 -F embplant_pt
# Opuntia pubescens: -k 21,45,65,85,105
# Opuntia ficus-indica:-s NC_085762.fasta -k 21,45,65,85,105,115,127 -w 75 --overwrite
```
## Visualise coverage and GC levels across a sequence or set of sequences

```bash 
kat sect -t 2 -o my_coverage my_sequence.fasta reads_*_paired  
kat plot profile -o OUTPUT my_coverage-counts.cvg
```

### Per-Contig K-mer coverage and GC Composition in genoma ensanblado

| Contig Name               | Median | Mean       | GC%     | Seq Length | K-mers in Seq | Invalid K-mers | % Invalid | Non-zero K-mers | % Non-zero | % Corrected |
|---------------------------|--------|------------|---------|-------------|----------------|----------------|-----------|------------------|-------------|--------------|
| _Opuntia ficus-indica_ | 10568  | 12884.52257| 36.61%  | 152,730     | 152,704        | 0              | 0.00000%  | 152,680          | 99.98428%   | 99.98428%    |


| Contig Name         | Median | Mean       | GC%     | Seq Length | K-mers in Seq | Invalid K-mers | % Invalid | Non-zero K-mers | % Non-zero | % Corrected |
|---------------------|--------|------------|---------|-------------|----------------|----------------|-----------|------------------|-------------|--------------|
| _Opuntia pubescens_   | 13,882 | 17,276.69  | 36.64%  | 150,927     | 150,901        | 0              | 0.00000%  | 150,901          | 100.00000%  |
 100.00000%   |
---
### _O. ficus-indica_

<img width="2400" height="975" alt="kat-profile" src="https://github.com/user-attachments/assets/9430a34f-1b39-410a-8d5e-f11929f0b198" />

## _O. pubescens_

<img width="2400" height="975" alt="pubescens_kat-profile" src="https://github.com/user-attachments/assets/db943260-c513-44ac-9594-ae3f64c61fe3" />






