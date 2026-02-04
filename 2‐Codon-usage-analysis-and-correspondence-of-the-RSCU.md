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

############################    FIGURE 7 A y B

samples_table <- read.csv2("samples_table.csv", sep = ";", stringsAsFactors = FALSE)
prepare_fasta(samples_table = samples_table, file_out = "datos_RSCU_combinados_2.fasta")

# ========================================================
# histograma OF O. ficus-indica y O. pubescens 
# ========================================================

get_RSCU_out <- get_RSCU_other(merged_sequences = "datos_RSCU_combinados_2.fasta", codon_table_id = 11)

ficus_pubescens_rscu <- get_RSCU_out %>%
  filter(Species == "PV849967" | Species == "PV849966")

histogram_RSCU(get_RSCU_out = ficus_pubescens_rscu, title = "Chloroplast")

# histograma Figure_7A

Figure_7A <- histogram_RSCU(get_RSCU_out = ficus_pubescens_rscu, title = "Chloroplast")

ggsave("Figura_6_A.png", 
       plot = Figura_A, 
       width = 10, height = 8, dpi = 700)

# ========================================================
# Pearson correlation between two species of Opuntia ficus-indica y Opuntia pubecens 
# ========================================================

Figure_7B <- correlation(
  get_RSCU_out = ficus_pubescens_rscu,
  Species_x = "PV849967",
  Species_y = "PV849966",
  xlab = expression(italic("Opuntia ficus-indica")),
  ylab = expression(italic("Opuntia pubescens"))
)

ggsave(
  "Figura_6_B.png", 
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

### RSCU Calculation per CDS from Opuntia FASTA Files

```bash
python compute_rscu.py -i "dire/*.fasta" -o RSCU_long.csv
```
## RSCU heatmap, phylogenetic relationships and correspondence Analysis

```R
################### FIGURE 8 A and B
# ========================================================
# heatmap for codon usage
# ========================================================

get_RSCU_out$codon <- gsub("t", "u", get_RSCU_out$codon)
get_RSCU_out$codon <- toupper(get_RSCU_out$codon)
Figure_8A <- heatmap_RSCU(get_RSCU_out = get_RSCU_out, select = "heatmap", heatmap_color = "red_blue")

# 1) Install and load libraries
# ========================================================
library(readr)       
library(tidyr)       # unite, pivot_wider, extract
library(dplyr)       # pipes, rowwise, mutate      
library(tibble)      
library(FactoMineR)  # CA
library(ggrepel)     

# ========================================================
# Read RSCU CSV in “long” format
# ========================================================
df <- read_csv("RSCU_long.csv", show_col_types = FALSE)
glimpse(df)  
#> Species, Gene, Codon, RSCU

# ========================================================
# Pivot to gene × codon matrix
# ========================================================
rscu_mat <- df %>%
  unite("GeneID", Species, Gene, sep = "__") %>%
  pivot_wider(
    names_from  = Codon,
    values_from = RSCU,
    values_fill = 0
  ) %>%
  column_to_rownames("GeneID") %>%
  as.matrix()

# ========================================================
# Run CA
# ========================================================
res.ca   <- CA(rscu_mat, graph = FALSE)
var_ejes <- res.ca$eig[, 2]

# ========================================================
# Extract gene coordinates (rows)
# ========================================================
df_ca <- res.ca$row$coord %>%
  as.data.frame() %>%
  rownames_to_column("GeneID") %>%
  extract(
    GeneID,
    into  = c("Species", "Gene"),
    regex = "^(.+)__(.+)$",
    remove = FALSE
  ) %>%
  rename(Dim1 = `Dim 1`, Dim2 = `Dim 2`)

# ========================================================
# Assign functional category to each gene
# ========================================================
gene2cat <- tribble(
  ~Pattern, ~Category,
  "^rpl",   "Large ribosomal subunit",
  "^rps",   "Small ribosomal subunit",
  "^psa",   "Photosynthesis",
  "^psb",   "Photosynthesis",
  "^atp",   "Photosynthesis",
  "^rpo",   "RNA polymerase",
  "^ycf",   "Conserved ORFs",
  ".*",     "Other genes"
)

df_ca_cat <- df_ca %>%
  rowwise() %>%
  mutate(
    Category = gene2cat$Category[
      which(str_detect(Gene, gene2cat$Pattern))[1]
    ]
  ) %>%
  ungroup()

# ========================================================
# Extract codon coordinates (columns)
# ========================================================
df_cod <- res.ca$col$coord %>%
  as.data.frame() %>%
  rownames_to_column("Codon") %>%
  rename(Dim1 = `Dim 1`, Dim2 = `Dim 2`)

# ========================================================
# Map each codon to the gene family
#    (the one that maximizes average RSCU)
# ========================================================
# join long RSCU with each gene’s category
df_long_cat <- df %>%
  left_join(df_ca_cat %>% select(Species, Gene, Category),
            by = c("Species","Gene"))

# calculate average RSCU by Codon × Category
codon_cat <- df_long_cat %>%
  group_by(Codon, Category) %>%
  summarise(mean_rscu = mean(RSCU), .groups = "drop") %>%
  group_by(Codon) %>%
  slice_max(mean_rscu, n = 1, with_ties = FALSE) %>%
  select(Codon, Category)

# join category to codon coordinate df
df_cod_plot <- df_cod %>%
  left_join(codon_cat, by = "Codon")

# ========================================================
# 9) Plot codons only
# ========================================================
Figure_8B <- ggplot(df_cod_plot, aes(x = Dim1, y = Dim2, color = Category, label = Codon)) +
  geom_hline(yintercept = 0, linetype = "dashed", color = "grey70") +
  geom_vline(xintercept = 0, linetype = "dashed", color = "grey70") +
  geom_point(size = 3) +
  geom_text_repel(size = 3, max.overlaps = Inf) +
  scale_color_manual(values = c(
    "Large ribosomal subunit" = "firebrick",
    "Small ribosomal subunit" = "black",
    "Photosynthesis"          = "seagreen",
    "RNA polymerase"          = "purple",
    "Conserved ORFs"          = "darkorange",
    "Other genes"             = "grey50"
  )) +
  labs(
    x     = paste0("Dim 1 (", sprintf("%.2f%%", var_ejes[1]), ")"),
    y     = paste0("Dim 2 (", sprintf("%.2f%%", var_ejes[2]), ")"),
    color = NULL
  ) +
  theme_minimal() +
  theme(legend.position = "right")
```
