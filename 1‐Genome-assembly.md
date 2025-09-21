## Clean and process data reading

```bash  
libs_path="path/to/libraries/directories"  
fastq_output="path/to/fastq/output"  
threads=  

trimmomatic PE -threads 4 -phred33 $reads1 $reads2 $reads1_paired $reads1_unpaired.fastq.gz $reads2_paired $reads2_unpaired SLIDINGWINDOW:50:33 MINLEN:151  
```
## Genome profiling

```bash 
libs_path="path/to/libraries/directories"  
fastq_output="path/to/fastq/output"  
threads=2
kat hist -t 2 -o Kat_hist $reads*_paired
```
## Summay of Opuntia brasiliensis 
### K-mer Frequency Spectra

### Parameters and Overview

- **K-mer size used**: `k = 27`
- **Number of peaks detected**: `4`
- **Global minimum**: Frequency = `8×` (16,849,983 k-mers)
- **Global maximum**: Frequency = `15×` (19,747,871 k-mers)
- **Mean k-mer frequency**: `29×`
---
### Peak Statistics Table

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
## Summay of Opuntia pubescens

### K-mer Frequency Spectra

### Parameters and Overview

- **K-mer size used**: `k = 27`
- **Number of peaks detected**: `6`
- **Global minimum**: Frequency = `4×` (17,081,731 k-mers)
- **Global maximum**: Frequency = `10×` (33,276,152 k-mers)
- **Mean k-mer frequency**: `27×`
---

### Peak Statistics Table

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

### 🛠️ Notes for Documentation

- Este espectro muestra una distribución multimodal con picos bien definidos.
- El bajo índice de heterocigosidad sugiere una alta homogeneidad genómica.
- Puedes reutilizar esta plantilla para otras especies o muestras, ajustando los valores y anotaciones según el análisis.

