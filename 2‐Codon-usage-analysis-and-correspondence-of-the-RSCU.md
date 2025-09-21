# Codon usage y correlation 



## Extracciones de genes codificantes 
```bash
python extract_cds_biopython.py genome.gb
```

### Codon usagr y pearson correlation between two species
R version 4.5.1 (2025-06-13)

```R
#library:

library(devtools)
library(RSCUcaller)
library(genbankr)
library(Biostrings)
library(ggplot2)
library(dplyr)
library(seqinr)
library(rstatix)
library(ggpubr)
library(patchwork)
library(forcats)
library(phylogram)
library(circlize)
library(ComplexHeatmap)
library(smplot2)
library(ggtree)
library(stats)
library(stringr)

############################    FIGURE 6 a y b

samples_table <- read.csv2("samples_table.csv", sep = ";", stringsAsFactors = FALSE)
prepare_fasta(samples_table = samples_table, file_out = "datos_RSCU_combinados_2.fasta")

# histograma OF O. ficus-indica y O. pubescens 
# ========================================================
get_RSCU_out <- get_RSCU_other(merged_sequences = "datos_RSCU_combinados_2.fasta", codon_table_id = 11)

ficus_pubescens_rscu <- get_RSCU_out %>%
  filter(Species == "PV849967" | Species == "PV849966")

histogram_RSCU(get_RSCU_out = ficus_pubescens_rscu, title = "Chloroplast")

Figura_A <- histogram_RSCU(get_RSCU_out = ficus_pubescens_rscu, title = "Chloroplast")

ggsave("/home/ycmao/Documents/Tesis_mao/Resultados_analisi/analisi_codon/resultados/Figura_6_A.png", 
       plot = Figura_A, 
       width = 10, height = 8, dpi = 700)

#Pearson correlation between two species of Opuntia ficus-indica y Opuntia pubecens 
# ========================================================
Figura_B <- correlation(
  get_RSCU_out = ficus_pubescens_rscu,
  Species_x = "PV849967",
  Species_y = "PV849966",
  xlab = expression(italic("Opuntia ficus-indica")),
  ylab = expression(italic("Opuntia pubescens"))
)

ggsave(
  "/home/ycmao/Documents/Tesis_mao/Resultados_analisi/analisi_codon/resultados/Figura_6_B.png", 
  plot = Figura_B[["plot"]], 
  width = 8, height = 6, dpi = 700
)
```
## Pearson's Product-Moment Correlation: RSCU Comparison

### Test Parameters

- **Variables tested**: `correlation_xy$RSCU.x` vs. `correlation_xy$RSCU.y`
- **Test statistic (t)**: `211.15`
- **Degrees of freedom (df)**: `62`
- **p-value**: `< 2.2e-16`
- **Alternative hypothesis**: true correlation ≠ 0

---

